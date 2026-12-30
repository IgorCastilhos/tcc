<a href="README.md"><img src="docs/flags/us.svg" alt="" height="24"> English</a>
&nbsp;&nbsp;
<a href="README.pt-BR.md"><img src="docs/flags/br.svg" alt="" height="24"> Português</a>

# CVM Signals — RAG Pipeline for Financial Signal Extraction

Software artifact of a bachelor's thesis (Unisinos, Brazil, 2026): a
Retrieval-Augmented Generation pipeline that extracts **sentiment, risk and
corporate events** from regulatory filings published by the CVM, the Brazilian
Securities and Exchange Commission, and compares three LLMs (Claude Sonnet,
GPT-4o and Gemma, the last one running locally) on the same context and the
same prompts. The filings are DFP (annual financial statements), ITR
(quarterly reports) and *Fatos Relevantes* (material-fact notices). The
artifact was evaluated with users for perceived ease of use and perceived
usefulness, based on the Technology Acceptance Model (TAM).

- Study website: https://pipeline-sinais-financeiros.vercel.app
- Dataset (signals from the three models, anonymized responses and analysis
  code): https://huggingface.co/datasets/IgorCast/sinais-fatos-relevantes-cvm

The thesis and the study interface are in Portuguese. This README keeps
interface labels, API and table names and classification values as they are in
the code, with a translation where it helps.

## Thesis → code map

Section, table and chart numbers are those of the thesis. A *Quadro* is a
text table, which the thesis numbers separately from its data tables.

| Thesis | Implementation |
|---|---|
| §4.2 Architecture (6 bounded contexts, Kafka topics) | modules `ingestion`, `indexing`, `retrieval`, `signal-extraction`, `market-data`, `evaluation`; `shared-kernel/Topics.java` |
| §4.3 Data model (Figure 2, vector(1024), JSONB, HNSW, Flyway) | `app/src/main/resources/db/migration/V1__schema.sql` |
| §4.4 Technologies (Spring AI, Tika, BGE-M3, pgvector, Kafka, Docker) | `AiConfig`, `TikaDocumentParser`, `docker-compose.yml` |
| §5.1 Pipeline implementation (Quadro 4, run parameters) | `application.yml`, `.env.example` |
| §5.2 Corpus and extraction run | `make coletar`; `make web-snapshot` → `web/public/data/panel.json` |
| §5.3 Study interface | `web/` (React), published on Vercel |
| §5.4 Usability evaluation (TAM, Quadros 5 and 6) | *Questionário* tab, `web/src/components/GoogleForm.tsx` (Google Forms) |
| Ch. 6 Results and Appendix B (Tables 2–7, Charts 1–4) | analysis code in the [Hugging Face dataset](https://huggingface.co/datasets/IgorCast/sinais-fatos-relevantes-cvm) |
| Ch. 8 Future work (RAGAS) | `ragas/` and `/api/evaluation/ragas-dataset`; the routine is ready but was not run in the study |

Architecture decisions are recorded in `docs/adr/` (in Portuguese).

## Prerequisites
Docker + Docker Compose, JDK 21, Maven 3.9+, Node 20+ (React interface) and
Ollama installed on the host (recommended on macOS, for Metal support).

---

# Running the application, step by step

The path below is the one that was run and validated on **macOS Apple
Silicon** (Docker 29.7, Corretto 21.0.11, Maven 3.9.11). The infrastructure
runs in containers, and the Spring application runs **on the host** to take
advantage of native Ollama with Metal. On Linux, see the variation in step 3.

## Step 0 — Check the environment

Before starting anything, confirm that the dependencies below are in place.
Each command should return without an error:

```bash
docker info --format '{{.ServerVersion}}'   # Docker daemon is running
java -version                               # must be 21
mvn -v                                      # 3.9+
node -v                                     # 20+ (React interface build)
curl -s http://localhost:11434/api/tags     # Ollama responding on the host
```

If Ollama does not respond, open the Ollama app (macOS) or run `ollama serve`.

## Step 1 — Configure `.env`

```bash
cp .env.example .env
```

Fill in the three required credentials. Without them the frontier arms of the
experiment (Claude and GPT-4o) extract no signals and the quote sync fails:

| Variable | Where to get it |
|---|---|
| `ANTHROPIC_API_KEY` | console.anthropic.com |
| `OPENAI_API_KEY` | platform.openai.com |
| `BRAPI_TOKEN` | https://brapi.dev/dashboard (the free plan requires a token) |

The `Makefile` does `-include .env` and exports these variables to the
application, so **running through `make` is what guarantees the keys reach the
process**. Starting it with `mvn spring-boot:run` directly, outside `make`,
brings up an application without keys. To check once the app is running:

```bash
ps eww $(lsof -ti tcp:8080) | tr ' ' '\n' | grep -E '^(ANTHROPIC|OPENAI|BRAPI)'
```

## Step 2 — Download the models in Ollama

```bash
make models        # ollama pull bge-m3 + Gemma
```

Check that the two models the pipeline uses appear in the list: `bge-m3`
(embeddings, 1024 dimensions) and the chat model of the local arm:

```bash
curl -s http://localhost:11434/api/tags | python3 -c \
  "import sys,json;[print(' -',m['name']) for m in json.load(sys.stdin)['models']]"
```

If `gemma4:e4b` does not exist in your registry, change `OLLAMA_CHAT_MODEL` in
`.env` (e.g. `gemma3n:e4b`).

## Step 3 — Start the infrastructure

**On macOS**, Docker does not expose the GPU, and the image of TEI (the
reranker) is CPU-bound and architecture-specific. For that reason the
infrastructure starts **without** TEI, which comes in step 4 in native mode:

```bash
make infra-no-tei      # Postgres+pgvector, Kafka, Prometheus, Grafana
```

**On Linux**, start everything together, including TEI in a container, and
skip step 4:

```bash
make infra             # same + tei-reranker (port 8081)
# or 'make infra-linux' to include the containerized Ollama as well
```

Wait for Postgres to become `healthy` before moving on:

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

Expected: `cvm-postgres` (healthy), `cvm-kafka`, `cvm-prometheus`,
`cvm-grafana`.

## Step 4 — Start the native TEI reranker (macOS only)

The BGE-reranker-v2-m3 cross-encoder is mandatory for
`/api/retrieval/search`: `TeiRerankAdapter` **has no fallback**, so the search
fails without it. Install it once and leave it running in a separate terminal:

```bash
brew install text-embeddings-inference     # only once
make tei-native                            # takes over the terminal, port 8081
```

Or in the background:

```bash
nohup text-embeddings-router --model-id BAAI/bge-reranker-v2-m3 \
  --port 8081 > /tmp/tei.log 2>&1 &
```

Loading takes a few seconds (it downloads the model the first time and warms
up on the GPU). The log should show `Starting Bert model on Metal(...)`.
Validate it with a sanity check: the relevant passage must score far above the
irrelevant one. The query below is "dividends", and the passages say "The
company approved the payment of dividends" and "The weather was nice
yesterday":

```bash
curl -s http://localhost:8081/health

curl -s -X POST http://localhost:8081/rerank -H 'Content-Type: application/json' \
  -d '{"query":"dividendos","texts":["A companhia aprovou pagamento de dividendos.","O clima estava bom ontem."]}'
# [{"index":0,"score":0.43},{"index":1,"score":0.0000163}]  ✅
```

## Step 5 — Start the application

```bash
make run       # builds the interface and the Java modules, then starts the composition root
```

The target depends on `make web`, which runs `npm install` and `npm run build`
in `web/` and installs the bundle in `app/src/main/resources/static/`, from
where Spring serves the React interface at the root. Then come
`mvn -DskipTests -pl app -am install` (build of the Java modules) and
`mvn -pl app spring-boot:run`. On boot, Flyway applies the migrations:

- `V1__schema.sql` creates the six domain tables, `empresa` (company),
  `documento` (document), `chunk`, `sinal` (signal), `serie_preco` (price
  series) and `avaliacao_usuario` (user evaluation), plus
  `flyway_schema_history`;
- `V2__mapa_ticker_b3.sql` creates the map from CNPJ (the Brazilian company
  registration number) to the ticker on B3, the Brazilian stock exchange (see
  *Study interface*);
- `V3__corrige_ticker_copel.sql` fixes an error in the seed.

Wait for the application to respond:

```bash
curl -s --retry 30 --retry-delay 2 --retry-connrefused \
  http://localhost:8080/actuator/health
# {"status":"UP"}
```

## Step 6 — Validate the stack end to end

All of them should return **200**:

```bash
B=http://localhost:8080
for u in "/" "/api/retrieval/search?q=dividendos&topK=5" "/api/evaluation/signals" \
         "/api/evaluation/report" "/api/evaluation/ragas-dataset" \
         "/actuator/health" "/actuator/prometheus"; do
  printf "%-45s -> HTTP %s\n" "$u" "$(curl -s -o /dev/null -w '%{http_code}' -m 90 "$B$u")"
done
```

Also confirm that Prometheus is scraping the application (target `cvm-signals`
with health `up`):

```bash
curl -s 'http://localhost:9090/api/v1/targets?state=active' | python3 -c \
  "import sys,json;[print(t['labels'].get('job'),t['health']) for t in json.load(sys.stdin)['data']['activeTargets']]"
```

And inspect the state of the database:

```bash
docker exec cvm-postgres psql -U cvm -d cvmsignals -tAc \
  "select 'documento='||(select count(*) from documento)
       ||' chunk='||(select count(*) from chunk)
       ||' sinal='||(select count(*) from sinal)
       ||' avaliacao='||(select count(*) from avaliacao_usuario)"
```

## Step 7 — Populate the database (first run)

On an empty database the UI shows nothing, so run the pipeline once.

The CVM's CSV comes grouped by company, so an unfiltered discovery exhausts
the limit on the first companies in the list. For the panel to have **several
stocks**, restrict the discovery to the CNPJs in the B3 catalog and limit it to
one document per company.

The short path is `make coletar` ("collect"), which does three steps at
once: broad discovery, recovery of the downloads refused by ENET (the CVM's
filing system) and quotes:

```bash
make coletar          # takes a few minutes: ENET only delivers at a slow pace
```

Step by step, if you prefer to control each stage:

```bash
# 1. discover a broad sample: one Fato Relevante per company mapped on B3
CNPJS=$(curl -s localhost:8080/api/panel/tickers \
  | python3 -c "import sys,json;print('&'.join('cnpj='+x['cnpj'] for x in json.load(sys.stdin)))")
curl -X POST "localhost:8080/api/ingestion/discover?type=FATO_RELEVANTE&year=2026&limit=40&maxPorEmpresa=1&$CNPJS"

# 1b. ENET refuses bursts and documents get marked as FAILED; retry slowly
curl -X POST "localhost:8080/api/ingestion/reparse-failed?limit=40"

# 2. confirm that the chunks were indexed
curl -s "localhost:8080/api/retrieval/search?q=dividendos&topK=3"

# 3. extract the signals of one document in the three arms (Claude, GPT-4o, Gemma)
curl -X POST "localhost:8080/api/signals/extract/{documentId}"

# 4. quotes for companies with a mapped ticker (3mo is the cap on brapi's free plan)
curl -X POST "localhost:8080/api/market-data/sync/BBAS3?range=3mo"
```

`EXTRACTION_AUTO=false` in `.env` means that **indexing does not trigger
extraction**: command 3 above is manual. To automate it, change it to `true`
and restart the application.

## Shutting everything down

```bash
docker compose down          # infrastructure (add -v to delete the volumes)
# Ctrl+C in the terminals running 'make run' and 'make tei-native'
```

---

# Study interface (React)

The interface the participants used lives in `web/` (Vite + React +
TypeScript, no UI framework) and is described in Section 5.3 of the thesis.

## What it shows

One row per company with its **B3 ticker, corporate name, CNPJ, quote and
daily change** and, when the card is opened, the reading of the **three models
side by side on the same document**: sentiment, risk, corporate events, the
confidence each model declares and the document excerpts that support each
classification.

Under *Ver trechos citados do documento* ("See excerpts cited from the
document") the chain of evidence is complete: a **Fonte** ("Source") line
identifies the document (type, reference date, filing protocol) and links to
the original file published by the CVM, and each excerpt is labeled with the
signal it supports: *Sentimento* (sentiment), *Risco* (risk) or the specific
event. Participants can go from the model's conclusion to the text it came
from, which is what lets them judge whether the classification makes sense.

**There is no recommendation column, and that is deliberate.** The pipeline
does not produce that judgment: the prompts ask for a classification of
sentiment (`POSITIVO`/`NEGATIVO`/`NEUTRO`, or positive/negative/neutral), one
of risk (`ALTO`/`MEDIO`/`BAIXO`, or high/medium/low) and the list of corporate
events, nothing more. In addition, the scope set in Section 1.3 excludes
recommending investment strategies to the participants, and Section 5.4 states
that no investment recommendation was made to them. The interface shows the
**verdict of each model** and carries the disclaimer at the top of every
screen.

## Guided tour on the first visit

Anyone opening the site for the first time gets a nine-step tour with callouts
anchored to the actual elements on the screen: the search, the company's
identity, the quote, the dots that show whether the three models agree, the
full comparison, the cited excerpts, the questionnaire and the notice that
nothing there is a recommendation. The comparison step opens the first card on
its own, so that the participant sees what is being explained.

The tour appears **only once per browser**; the marker is kept in
`localStorage`, under the key `cvm-signals:tour:v1`. After that it only
reopens through the **Como usar** ("How to use") button at the top. If you
change the script in a meaningful way, bump the key's version in
`web/src/lib/tour.ts` and everyone will see the new tour.

The steps that talk about a company are skipped automatically while the panel
is still empty, so the tour never points at nothing.

The **Questionário** ("Questionnaire") tab embeds the Google Form that
administers the TAM instrument of Quadro 5. Responses go straight to the
form's spreadsheet, which solves data collection on the published site with
frozen data, where there is no backend to receive a POST.

Switching forms means changing one constant: `FORM_ID`, at the top of
`web/src/components/GoogleForm.tsx`. The embed code Google generates comes
with a fixed `width=640`, which overflows on narrow screens and leaves empty
space on wide ones; the interface's CSS converts it to a fluid width that
follows the panel. There is also a link to open the form in a new tab, in case
the participant's browser blocks third-party iframes.

> **What this means for the backend.** `POST /api/evaluation`, the
> `avaliacao_usuario` table and `GET /api/evaluation/report` still exist, but
> the interface no longer feeds them; responses are now consolidated from the
> Google spreadsheet. The original embedded questionnaire is preserved in
> `web/legacy/Questionnaire.tsx` for anyone who wants to go back to collecting
> responses inside the application.

## Ticker and quote: how they were linked

The CVM datasets do not include the ticker (`DiscoverDocumentsService` writes
`empresa.ticker` as `NULL`), and `serie_preco` is indexed by ticker. Without a
bridge, there is no way to put the price next to the signal.

The `V2__mapa_ticker_b3.sql` migration creates the `mapa_ticker` table with a
**curated seed** of 41 liquid B3 companies (`origem = 'SEED'`) and fills in
`empresa.ticker` where the CNPJ matches.

> **Check the seed before running the study.** A wrong ticker attaches another
> company's quote to the signals on display. Each row keeps the
> `nome_referencia` (reference name) used to build it, precisely so that it
> can be checked against the name that came from the CVM.
>
> The 41 tickers were validated one by one against the quotes API: 38 return a
> price. `CPLE6` was a mapping error, corrected to `CPLE3` in migration V3:
> Copel moved to *Novo Mercado*, the B3 listing segment restricted to common
> shares, and its preferred shares were converted. `AZUL4` and `GOLL4` are
> still registered with the CVM and publish documents, but the shares have no
> quote available; the panel shows the signals of those companies without a
> price.

To correct a mapping:

```bash
curl -X PUT localhost:8080/api/panel/empresas/00000000000191/ticker \
  -H 'Content-Type: application/json' \
  -d '{"ticker":"BBAS3","referenceName":"BANCO DO BRASIL S.A."}'
```

This writes `origem = 'MANUAL'` and propagates to `empresa`. Then sync the
series with `POST /api/market-data/sync/{ticker}`.

## Developing the interface

```bash
make run                  # application + compiled interface, at localhost:8080
make web-dev              # hot reload at localhost:5173 (proxies /api → 8080)
```

`make web-dev` requires the application to be running in another terminal:
Vite forwards `/api` to `localhost:8080`, which avoids CORS without loosening
the Spring configuration.

## Publishing for the participants

The published site runs on **frozen data**: no Postgres, no API keys and no
inference cost per visit.

```bash
# 1. with the application running and the signals already extracted:
make web-snapshot         # freezes /api/panel in web/public/data/panel.json

# 2. generate the build that reads the snapshot instead of the API:
make web-publish          # output in web/dist
```

On Vercel, the project is already linked (`web/.vercel`), so publishing is:

```bash
cd web && vercel deploy --prod
```

**Live at https://pipeline-sinais-financeiros.vercel.app**, which is the link
given to the participants. `web/vercel.json` sets `VITE_SNAPSHOT=1`, the build
command, the output directory and the cache headers (hashed bundles are
immutable, `index.html` and the snapshot are always revalidated).

In the study, the site served a single snapshot, generated on September 10,
2026 and kept unchanged throughout data collection (Section 5.2). That file is
published in the Hugging Face dataset. To update the signals, repeat the
cycle:

```bash
make web-snapshot     # with the application running, freezes the current panel
make web-publish      # rebuild with the new data
cd web && vercel deploy --prod
```

> The preview URL (`vercel deploy` without `--prod`) sits behind Vercel's SSO
> protection and asks for a login; it is there for you to check, not to share.
> The one that goes to the participants is the production URL above, which is
> public.

> **Collecting responses on the published site.** Handled by Google Forms: the
> questionnaire is served by Google, so responses reach the spreadsheet
> whether or not the application is running. The frozen build only has to take
> care of the signals.

---

# Available links

## Application — `http://localhost:8080`

### Browsable (GET)

| Link | What it is |
|---|---|
| http://localhost:8080/ | **React study interface**: companies, quotes, the verdicts of the 3 models and the Quadro 5 questionnaire |
| http://localhost:8080/api/retrieval/search?q=dividendos&topK=5 | Hybrid search (pgvector + `portuguese` FTS), RRF fusion and rerank |
| http://localhost:8080/api/panel | **Interface read model**: companies, quotes, the readings of the 3 models and the Quadro 5 statements, in a single payload |
| http://localhost:8080/api/panel/tickers | CNPJ → B3 ticker catalog, flagging the companies already ingested |
| http://localhost:8080/api/evaluation/signals | All persisted signals, as JSON (flat list) |
| http://localhost:8080/api/evaluation/report | Descriptive summary of the TAM responses |
| http://localhost:8080/api/evaluation/ragas-dataset | JSONL dataset (`question`/`answer`/`contexts`) for RAGAS (future work, not run in the study) |
| `http://localhost:8080/api/signals/document/{documentId}` | Signals of a document, one per model and type |
| `http://localhost:8080/api/market-data/series/{ticker}` | Historical price series (e.g. `.../series/PETR4`) |
| http://localhost:8080/actuator/health | Application health |
| http://localhost:8080/actuator/info | Build metadata |
| http://localhost:8080/actuator/metrics | Index of Micrometer metrics |
| http://localhost:8080/actuator/prometheus | Metrics in Prometheus format (scraped by Prometheus) |

Parameters of `/api/retrieval/search`: `q` (required), `topK` (default 5),
`cnpj` and `tipo` (optional filters; `tipo` is the document type).

### Actions (POST, via `curl`, not browsable)

| Endpoint | Parameters |
|---|---|
| `POST /api/ingestion/discover` | `type=DFP\|ITR\|FATO_RELEVANTE`, `year`, `limit` (default 50), `cnpj` (repeatable) and `maxPorEmpresa` (maximum documents per company) |
| `POST /api/ingestion/reparse-failed` | `limit`; retries the download/parse of the documents marked FAILED |
| `POST /api/indexing/reindex/{documentId}` | reindexes one document |
| `POST /api/indexing/reindex-pending` | reindexes everything left pending |
| `POST /api/signals/extract/{documentId}` | RAG restricted to the document → 3 LLMs |
| `POST /api/market-data/sync/{ticker}` | `range` (default `1y`; on brapi's free plan use `1d`, `5d`, `1mo` or `3mo`); quotes from brapi.dev |
| `POST /api/evaluation` | JSON body: `participantCode`, `week`, `answers` (map `1..10` → `1..5`), `comments`; no longer used by the interface, see *Study interface* |
| `PUT /api/panel/empresas/{cnpj}/ticker` | JSON body: `ticker`, `referenceName`; corrects the CNPJ → B3 map |

Example of submitting a TAM response:

```bash
curl -X POST localhost:8080/api/evaluation -H 'Content-Type: application/json' -d '{
  "participantCode": "P01",
  "week": 1,
  "answers": {"1":4,"2":5,"3":4,"4":4,"5":3,"6":5,"7":4,"8":4,"9":5,"10":4},
  "comments": "..."
}'
```

## Infrastructure

| Link | Service | Credentials |
|---|---|---|
| http://localhost:3000 | **Grafana** | `admin` / `admin` |
| http://localhost:9090 | **Prometheus**, target `cvm-signals` | — |
| http://localhost:8081/health | **TEI reranker** BGE-reranker-v2-m3 (`POST /rerank`) | — |
| http://localhost:5173 | **Vite dev server** of the interface (`make web-dev`) | — |
| http://localhost:11434 | **Ollama**, `bge-m3` + Gemma | — |
| `localhost:5432` | **Postgres + pgvector**, db `cvmsignals` | `cvm` / `cvm` |
| `localhost:9092` | **Kafka** (external listener) | — |

Grafana comes with only the Prometheus **datasource** provisioned
(`ops/grafana/provisioning/datasources/datasource.yml`); there is no
ready-made dashboard. Use *Explore* and query the metrics with the label
`application="cvm-signals"`.

---

## Pipeline flow

```
POST /api/ingestion/discover?type=FATO_RELEVANTE&year=2026&limit=20
   └─ cvm.docs.discovered → download + Tika → cvm.docs.parsed
        └─ chunking + BGE-M3 → pgvector → cvm.chunks.embedded
             └─ (extraction.auto=true) or POST /api/signals/extract/{documentId}
                  └─ RAG restricted to the document → 3 LLMs → sinal → cvm.signals.extracted
```

## Evaluation

The thesis evaluates usability (Section 5.4). The participants visited the
published site, read the signals and responded a single time, anonymously, to
the 10 Likert statements of Quadro 5, in a Google Form embedded in the
*Questionário* tab. There were 10 responses, submitted between October 20 and
November 3, 2026.

Section 6.1 compares the signals of the three models on the snapshot that was
shown (label distribution and agreement). The labels were generated by the
models, with no expert annotation, so this comparison measures consistency,
not accuracy.

The snapshot, the anonymized responses and the code that generates the tables
and charts are in the [Hugging Face dataset](https://huggingface.co/datasets/IgorCast/sinais-fatos-relevantes-cvm).

### RAGAS (future work)

The RAGAS metrics routine is ready but was not run in the study. The thesis
leaves it as future work (Chapter 8), together with the annotation of a sample
by experts:

```bash
make ragas          # exports a dataset of the persisted signals and runs the RAGAS container
```
`context_recall` requires `ground_truth` (manual annotation) on each line of
the JSONL; without it, the script computes the other metrics and says so.

## Tests

```bash
make test
```
- Unit tests of the domain and the use cases: `ChunkingPolicyTest`,
  `ReciprocalRankFusionTest`, `PriceSeriesTest`, `UserEvaluationTest`,
  `ExtractSignalsServiceTest`, `DiscoverDocumentsServiceTest` (CNPJ filter,
  per-company cap and idempotent discovery) and
  `RetryFailedDocumentsServiceTest` (a URL that keeps refusing does not abort
  the batch), all with in-memory fakes and no infrastructure mocks.
- Real integration (Testcontainers, no mocks): `PgVectorHybridSearchIntegrationTest`
  validates the migration, HNSW, the 'portuguese' FTS, filters and RRF fusion
  against `pgvector/pgvector:pg16`.
- `ArchitectureTest` (ArchUnit): breaks the build if the domain or application
  layers import a framework.

## Honest caveats

- **The application was run and validated end to end** on macOS Apple Silicon
  (August 24, 2026): every GET in the table above returned 200 with real data,
  the reranker scored correctly and the three arms wrote signals for the same
  document. What was **not** run in that validation was the test suite
  (`mvn clean verify`): run it locally before the first use on another machine
  and treat any adjustments to the Spring AI 1.0.x API as normal code review.
- DFP/ITR: discovery uses the CVM's metadata CSVs, whose `LINK_DOC` points to
  the ENET package (ZIP); Tika extracts the text recursively. *Fatos
  Relevantes* use the IPE dataset (periodic and ad hoc filings). Validate
  samples before large collections, since the CVM's layouts change from year
  to year.
- **ENET limits download bursts.** Under many requests in a row it responds
  with HTTP 200 and the intermediate ASP.NET page instead of the file; Tika
  extracts zero characters and the document becomes FAILED. The downloader
  already sends a browser User-Agent and tries up to 4 times, but in a
  collection of a few dozen documents there is still a portion left to recover
  later with `reparse-failed`, in small, spaced-out batches. Plan for it: it
  is not a pipeline bug, it is the CVM's server defending itself.
- `gemma4:e4b` is the default of the local arm; if the tag does not exist in
  your Ollama registry, change `OLLAMA_CHAT_MODEL` (e.g. `gemma3n:e4b`).

## Troubleshooting

**`no matching manifest for linux/arm64/v8` when starting TEI.** The reranker
image has separate manifests per architecture. On Apple Silicon use
`cpu-arm64-1.9` (default); on x86_64 set in `.env`
`TEI_IMAGE=ghcr.io/huggingface/text-embeddings-inference:cpu-1.9`.
When a pull fails, compose interrupts the others. The other services are not
broken; just run `make infra` again.

**Slow reranker on macOS.** Docker does not expose the GPU on macOS. To use
Metal: `brew install text-embeddings-inference`, then `make tei-native` in a
separate terminal (port 8081, same API) and `make infra-no-tei` for the rest
of the infrastructure (steps 3 and 4 above).

**`/api/retrieval/search` returns error 500.** It is almost always the
reranker being down, since `TeiRerankAdapter` has no fallback. Check
`curl -s localhost:8081/health` and the value of `TEI_URL` in `.env`.

**The UI at `/` opens empty.** The database has no signals yet. Run step 7
(ingestion + extraction); confirm with
`curl -s localhost:8080/api/evaluation/signals`.

**Port 8080 already in use.** A previous instance was left running. Find it
and stop it with `lsof -ti tcp:8080 | xargs kill`.

**The application does not even start: `Providers em extraction.providers sem credencial`**
("providers in extraction.providers without credentials"). The frontier keys
did not reach the process, almost always because the application was started
with `mvn spring-boot:run` directly, outside `make`, which is what exports
`.env`. `AiConfig` runs a *readiness check* on boot and fails on purpose:
better not to start than to run the experiment with one arm silently missing.
Use `make run` (step 1) or export it yourself:
`set -a; source .env; set +a; mvn -pl app spring-boot:run`.

**`POST /api/market-data/sync/...` returns 500 with `INVALID_RANGE`.** The
free plan of brapi.dev only allows the ranges `1d`, `5d`, `1mo` and `3mo`; the
endpoint's `1y` default requires the paid plan. Pass `?range=3mo`.

**The company card shows "Sem código B3 associado a este CNPJ"** ("No B3
ticker associated with this CNPJ"). The CNPJ is not in `mapa_ticker`. Add it
with `PUT /api/panel/empresas/{cnpj}/ticker` and then sync the series.

**The interface opens with the old layout (plain HTML).** The React bundle was
not installed in `static/`. Run `make web` and restart the application:
`spring-boot:run` serves from `target/classes`, so the build has to happen
before boot. (`ops/web/install.sh` already copies to both places and clears
the destination first, so that old bundles do not pile up.)

**I changed the interface and the browser insists on the previous version.**
`StaticResourcesConfig` marks `index.html` and `/data/` as `no-cache` and the
hashed bundles as immutable, so this should no longer happen in a clean
browser. If it does, the cache predates that configuration: a hard reload
(⇧⌘R) fixes it.
