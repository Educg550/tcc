# harness

Orquestrador final do TCC: recebe um requisito, escreve código até o `pytest`
passar e fecha com a avaliação do comportamento sobre o app rodando.

A avaliação tem dois instrumentos. Uma suíte Cypress, escrita a partir dos critérios
determinísticos, julga o que se verifica sem julgamento - texto na tela, valor de campo,
mensagem - e dá veredito repetível em segundos. O CUA julga o que sobra: identidade
visual, proporção, o que só se decide olhando. Os dois rodam depois do código e são
idênticos nos dois grupos, então a régua não muda entre baseline e experimental.

## Preparar

```bash
uv sync
uv run playwright install chromium     # o CUA usa Playwright
npm install                            # o Cypress da avaliação, um install para todas as runs
cp .env.example .env                   # OPENROUTER_API_KEY e as duas ANTHROPIC_*
```

Todos os comandos rodam a partir de `demos/`.

## Um caso de uso

Um requisito é uma pasta em `requisitos/` com três arquivos:

| arquivo | o que é |
|--|--|
| `requisito.md` | o requisito em linguagem natural, entrada dos agentes |
| `criterios.toml` | critérios de aceitação, cada um com `tipo`: `deterministico` vira spec de Cypress, `subjetivo` vai para o CUA (uma sessão por critério) |
| `alvo.toml` | `[comandos]` (app, teste e `teste_frontend`), `[dependencias]` (versão do Python e pacotes), `[modelos]` por etapa e `[orcamento]` |

Sem `teste_frontend` no `alvo.toml` não há suíte Cypress, e só o CUA avalia - é assim que
um caso de uso sem interface declara que não tem o que medir no navegador.

`requisitos/00-exemplo-caso-de-uso/` é o modelo. Para criar um caso novo a
partir dele, rode `run` sem o segundo argumento. O harness copia o modelo e
abre cada arquivo no `$EDITOR`.

## Rodar

```bash
uv run python -m harness.cli run <destino> <requisito>
```

`<destino>` é só a pasta-mãe. Quem nomeia o projeto é o harness, como
`<requisito>-<grupo>-<data>`: toda run parte de um diretório novo, porque reaproveitar o
de uma run anterior mediria manutenção de código que já existe, e não a geração que o
experimento compara.

```bash
uv run python -m harness.cli run runs requisitos/01-formulario-docentes
# → runs/01-formulario-docentes-tdd-20260911-112234/
```

### Flags

- `--yes` - modo batch, sem gate humano. É o modo do experimento: os dois grupos recebem a mesma ajuda humana, nenhuma. Sem a flag a execução é interativa e pausa em cada etapa pedindo `y/n`, exigindo feedback textual no `n`.
- `--direto` - grupo baseline: uma etapa só, requisito → código, sem testes gerados nem CI. A ausência das etapas é a variável independente do experimento.

## Escrita dos arquivos

O agente usa ferramentas nativas do Agno para listar e ler o projeto, criar um
arquivo e substituir um trecho exato. A resposta final é um resumo livre; não há
schema de saída para transportar o projeto inteiro em JSON. `Arquivo` e `Mudanca`
são apenas o registro interno das alterações que as ferramentas acumularam.

As ferramentas mostram as edições pendentes na própria sessão. Ao terminar, a etapa
aplica os arquivos. Entre propostas, o agente mantém o histórico em memória e pode
ler o código atual em disco. Criar um arquivo existente é recusado; a substituição
exige um trecho não vazio que apareça exatamente uma vez. Python com sintaxe inválida
é recusado antes de substituir a versão anterior, sem importar nem executar o código.
Os escopos continuam valendo: test-writer escreve em `tests/`; coder pode ler os
testes, mas não alterá-los nem acessar a medição em `_harness/`.

Limitação conhecida do pipeline TDD original: depois de aprovada a etapa de testes, as
etapas seguintes não podem revisá-la. Se um teste exigir um comportamento errado
ou contraditório com o requisito, o coder pode adaptar o código ao erro ou gastar
o orçamento tentando satisfazer uma exigência impossível. As checagens de sintaxe
e nomes indefinidos não validam o significado dos testes. O resultado mede esse
pipeline com testes congelados; essa restrição limita a generalização para outras
formas de aplicar TDD. A nota independente vem do gabarito de testes.

No PreJanus-back, a variante exploratória `tdd-revisao` permite ao coder corrigir
os testes autorais, mantendo o grupo `tdd` original. De `demos/`:

```bash
uv run python -m caronte.piloto_v3 tdd-revisao
```

Ela usa os mesmos agentes, entrada e tetos do v3, com um prompt próprio para o
coder. A configuração do pytest continua protegida. O agente deve justificar suas
correções em `tests/REVISOES.md`; essa justificativa não é validada automaticamente.
O harness preserva a suíte inicial em `_harness/revisoes-testes/000.json` e cada
versão posterior em JSON e diff, inclusive se o orçamento interromper a sessão
antes do gate. `RUN.log` identifica o grupo, marca `testes_revisaveis` na etapa de
código e registra as versões e seus hashes. `integridade.intacto=false` continua
indicando mudança dos testes; nessa variante ela é permitida e precisa ser
examinada. O gabarito independente só roda depois da geração. O rework mantém os
testes fornecidos congelados.

Os prompts orientam a trabalhar em blocos funcionais pequenos até cobrir todo o
requisito. Não há divisão automática do requisito em novas etapas. O baseline faz
uma sessão de implementação com várias chamadas de ferramentas, sem feedback de
testes; TDD e rework recebem o resultado do gate entre propostas.

`passos` e `retries` continuam contando propostas e retornos ao gate. O campo
`chamadas_modelo` conta as chamadas ao provedor, incluindo as do ciclo de ferramentas.
`contexto_max_tokens` é o maior input de uma chamada, incluindo tokens de cache.
`chamadas_modelo.jsonl` registra as métricas individuais, tamanho das requisições,
sessão, ferramentas solicitadas e erros; o total acumulado de tokens não é o contexto.
Tokens e custo somam todas essas chamadas, inclusive antes de uma falha. O harness
confere custo e tempo antes de cada chamada; uma chamada já em andamento pode
ultrapassar o teto. Quando há `provider.max_price`, reserva também um limite
conservador do custo da próxima entrada e da saída máxima antes de enviá-la.
Se o teto interrompe a sessão, os arquivos completos já propostos
são gravados, e a etapa termina sem sucesso.

## Batch por provider

```bash
uv run python -m harness.batch
```

Executa 50 pares TDD/baseline para cada requisito
`01-formulario-docentes-{deepseek,glm}`, sem gate humano e sem
avaliação (CUA ou Cypress). São 200 execuções em 100 pastas-mãe:
`runs/batch/<deepseek|glm>/run<1..50>/<tdd|baseline>/`, com as métricas em `_harness/RUN.log`.
Usa DeepSeek V4.1 Flash e GLM-5.3, com os orçamentos dos respectivos `alvo.toml`.
Roda em lotes de até 25 execuções simultâneas, cada uma em sua própria thread;
espera o lote inteiro terminar antes de iniciar o próximo.

Ao executar novamente, pula projetos com `RUN.log`, inclusive os encerrados por
orçamento ou com testes falhando. Uma exceção encerra o batch depois das execuções
do lote atual terminarem. Pastas incompletas são movidas para
`<grupo>-interrompida-<sufixo>/` na mesma pasta-mãe antes de reiniciar do zero,
preservando a tentativa anterior.

## Sintaxe e Radon

```bash
uv run --locked python analisar_batch.py
```

Grava `runs/batch/radon.csv` (duas linhas por run: implementação e testes) e
`runs/batch/radon.json` (métricas por arquivo, hashes e versões de Python/Radon).
Um caminho de batch diferente pode ser passado como argumento.
Analisa as pastas `baseline` e `tdd` de cada `runN`, incluindo runs sem sucesso;
tentativas arquivadas e `_harness`, dependências e pastas ocultas ficam fora.

São testes os arquivos em `tests/` ou `test/`, `conftest.py`, `test_*.py` e
`*_test.py`, inclusive no baseline. Os demais arquivos Python são implementação.
Cada arquivo é compilado em memória antes do Radon, sem executar ou importar o
aplicativo. Sintaxe válida não garante imports, inicialização ou comportamento corretos.
Python ausente e erro de sintaxe ficam explícitos; nesses casos, as métricas
agregadas da parte ficam vazias, e os detalhes dos arquivos válidos permanecem no JSON.

O CSV traz SLOC/LLOC somados, quantidade de funções/métodos (incluindo funções
internas), CC médio/máximo, percentual com CC > 10 e menor MI entre os arquivos.
Classes não são contadas novamente na agregação de CC. O JSON inclui métricas raw,
CC, MI e Halstead; strings multilinha não contam como comentários no MI.
`status=ok` significa apenas sintaxe válida e análise concluída, não correção funcional.
JavaScript, HTML e CSS não são avaliados. Com os mesmos arquivos, Python e lockfile,
as saídas são reproduzíveis: ordem fixa, sem timestamps e sem chamadas a LLMs.

## Reavaliar

Re-roda só a avaliação sobre um projeto já gerado e regrava o `AVALIACAO.log` dele - não
abre projeto novo, porque o veredito pertence à execução que gerou o código. A suíte
Cypress anterior é descartada e reescrita, para que specs velhos não rodem junto.

```bash
uv run python -m harness.cli avaliar runs/01-formulario-docentes-tdd-20260911-112234 requisitos/01-formulario-docentes
```

## Saída

Uma pasta por projeto gerado, em `<destino>/<requisito>-<grupo>-<data>/_harness/`, onde
`<grupo>` é `tdd` ou `baseline`:

- `RUN.log` - a medida do pipeline: duração, tokens, custo USD e retries por etapa, `pytest_final` e `integridade` dos testes.
- `AVALIACAO.log` - a medida do comportamento: veredito por critério, dos dois instrumentos, com o custo de cada um. Fica fora do `RUN.log` porque mede o app rodando, não o pipeline que o escreveu.
- `trace.jsonl` - um evento por ação proposta pelo modelo.
- `cypress/e2e/*.cy.js` - a suíte gerada, e `cypress.config.js`. Ficam aqui, e não na raiz do projeto, porque são medição: o coder não pode escrever em `_harness/`.
- `<criterio>.png` e `app-<criterio>.log` - tela final e log do app em cada sessão do CUA.

O diretório `_harness/` fica fora do contexto enviado ao modelo: é a medição, e
não pode vazar para dentro do que ela mede.

## Como ler o RUN.log?

JSON com a configuração da run, os totais e uma entrada por etapa.

- `grupo`, `requisito_id`, `alvo`, `orcamento` - o que foi executado: pipeline, caso de uso, comandos, modelos e tetos por etapa.
- `total_duration_s`, `total_cost_usd`, `total_tokens`, `total_retries` - somas das etapas.
- `stages[]` - uma por etapa (`tests` e `code` no TDD, só `code` no baseline):
  - `ok` e `motivo` - `verde` quando a etapa foi aceita; `passos`, `custo` ou `tempo` quando um teto a encerrou; `erro_modelo` quando o provedor falhou.
  - `passos` (propostas) e `retries` (propostas devolvidas ao agente).
  - `chamadas_modelo` e `contexto_max_tokens` - chamadas ao provedor e o maior input de uma delas.
  - `input_tokens`, `output_tokens`, `total_tokens`, `cost_usd`, `duration_s`.
  - `arquivos` - o que a etapa escreveu; `historico` - a contagem do pytest após cada proposta.
  - na etapa de código: `impressao` (hash dos testes ao começar) e `tests_vermelhos` (se a suíte falhava antes da implementação, como o TDD espera).
  - `interrompida` - presente quando um teto cortou a sessão: `mantida` ou `descartada`, conforme a última proposta piorou ou não o pytest.
- `pytest_final` - passed/failed/errors/total da suíte do projeto no fim.
- `integridade.intacto` - se os testes medidos no fim são os mesmos que a etapa de testes entregou.

O `RUN.log` mede o pipeline; o veredito sobre o app rodando fica no `AVALIACAO.log`.

## Usar em outro projeto

1. Rode `run` sem requisito para copiar `requisitos/00-exemplo-caso-de-uso/` e editar os três arquivos:
   - `requisito.md` - o que construir, com os textos exatos da interface;
   - `criterios.toml` - os critérios de aceitação, `deterministico` ou `subjetivo`;
   - `alvo.toml` - como subir o app (`{porta}` é preenchida pelo harness) e rodar os testes, versão do Python e pacotes, modelo por etapa e orçamento.
2. Gere o TDD e o baseline a partir do mesmo requisito:
   ```bash
   uv run python -m harness.cli run runs requisitos/<caso> --yes
   uv run python -m harness.cli run runs requisitos/<caso> --yes --direto
   ```
   Com `--sem-cua` a run para no pytest; a avaliação roda depois com `avaliar`.
3. Compare os `RUN.log` (custo, tokens, `pytest_final`) e os `AVALIACAO.log` das duas pastas.

Limitações:

- O projeto gerado é Python, e o pytest é o portão do TDD.
- Os critérios determinísticos viram specs Cypress, então pressupõem interface web. Sem `teste_frontend` no `alvo.toml`, só o CUA avalia.
- A CLI cobre a geração direta e o TDD com testes congelados. Outras variantes, como a revisão dos testes, o rework ou um gabarito externo, precisam de um script que reaproveite as classes do pacote, como `caronte/piloto_v3.py`.
- Os modelos são acessados pelo OpenRouter.

## Pacote

| | |
|--|--|
| `cli.py` | os dois comandos, `run` e `avaliar` |
| `models/dominio.py` | tudo que o modelo vê e interage com: `Requisito` (o caso de uso em disco), `Alvo` (como rodar o gerado), `Projeto` |
| `models/harness.py` | o loop: `HarnessTDD` (experimental) e `HarnessDireto` (baseline) |
| `models/etapas.py` | o laço de uma etapa: propor → validar → escrever → observar → autorizar. `Escopo` (onde cada etapa pode escrever), `EtapaTestes`, `EtapaCodigo` (baseline) e `EtapaTDD` (com gate de pytest) |
| `models/propostas.py` | o que sobra da proposta depois de aplicada: `PropostaAceita` ou `PropostaRejeitada` |
| `models/observacoes.py` | o que volta ao modelo entre propostas: `PytestFalhou`, e as rejeições |
| `models/agentes.py` | sessão Agno, histórico e consumo do provedor, com orçamento entre chamadas |
| `models/arquivos.py` | ferramentas de leitura, criação e substituição de trecho; acumulam a `Mudanca` interna |
| `models/avaliacao.py` | o `Avaliador`: a suíte Cypress sobre os critérios determinísticos e o CUA (browser-use) sobre os subjetivos |
| `models/politicas.py` | `Orcamento` (passos, custo, tempo) e `Permissao` (`Batch`/`Interativa`), que decide por `Aprovado` ou `FeedbackHumano` |
| `models/tracing.py` | classes `Trace`, `Resultado` que viram `RUN.log` |
| `prompts/*.md` | todos os textos de prompt |
