# Open Data Hub - AutoRAG Custom RAG Template

|                |            |
| -------------- | ---------- |
| Date           | 2026-11-23 |
| Scope          | AutoRAG Component |
| Status         | Proposed |
| Authors        | Lukasz Cmielowski |
| Supersedes     | N/A |
| Superseded by: | N/A |
| Tickets        | [RHAIRFE-3647](https://redhat.atlassian.net/browse/RHAIRFE-3647) · [RHAISTRAT-2946](https://redhat.atlassian.net/browse/RHAISTRAT-2946) |
| Other docs:    | [ODH-ADR-0001](./ODH-ADR-0001-autorag.md) · [ODH-ADR-0003](./ODH-ADR-0003-rag-templates.md) · [ODH-ADR-0004](./ODH-ADR-0004-rag-pattern-inference.md) · [ODH-ADR-0005](./ODH-ADR-0005-rag-pattern-evaluation.md) · [ODH-ADR-0006](./ODH-ADR-0006-mlflow-integration.md) |

## Decision

Provide a dedicated KFP pipeline to evaluate and optimize deployed RAG applications. Each run selects one wire profile and supplies one endpoint configuration.

| Profile | Use |
| --- | --- |
| `responses.v1` (default) | Use the standard OpenAI Responses API with the built-in request schema and final-answer parser. Supported tools include file search, web search, and MCP. |
| `https_json.v1` | Call an existing JSON endpoint with one synchronous POST over HTTPS. The endpoint owner supplies the request schema and explicit mappings for the benchmark question, final answer, and optional retrieval evidence. |

Both profiles return one completed text answer per benchmark question and use the same experiment and evaluation workflow.

AutoRAG owns request validation, experiment orchestration, evaluation, ranking, artifacts, and MLflow tracking. The endpoint owns tool execution, retrieval and generation, any existing index, and the semantics of every advertised control. A customer-managed proxy can implement the same contract for an existing service.

## Why

Customers can tune services they already run without importing their code or preparing a second corpus. The same contract drives the Dashboard, validation, and replay of the winning request. Separating request compatibility from evaluation evidence lets the same pipeline evaluate endpoints with different tools and makes it clear which metrics each configuration can support.

## Scope

The first version supports independent benchmark questions and a single final text answer per request. Streaming, background jobs, conversation state, client-executed tools, approval or continuation loops, index construction and promotion, OpenAPI operation discovery, custom authentication flows, multi-step HTTP workflows, and customer code execution in AutoRAG are outside scope.

## Configuration

| Pipeline input | Role |
| --- | --- |
| `custom_rag_secret_name` | Authorized RHOAI Connection to the endpoint or customer proxy. Supplies the endpoint URL and any credentials. For `responses.v1` the endpoint URL is the HTTPS base URL. For `https_json.v1` it is the full HTTPS operation URL, including the path. |
| `custom_rag_config` | Endpoint configuration with a wire profile, base request, profile-specific settings, and optional evidence rules. |
| `search_space_config` | Optional finite candidate choices for that base request. |
| `test_data_secret_name`, `test_data_bucket_name`, `test_data_key` | Benchmark access and location. See [Custom RAG benchmark data](#custom-rag-benchmark-data). |
| `eval_embedding_secret_name` | Optional Secret for the evaluation embedding model served through an OpenAI-compatible MaaS gateway or a directly hosted OpenAI-compatible endpoint. Omit it to skip metrics that require embeddings, such as Ragas answer relevancy. |
| `eval_llm_secret_name` | Secret for the evaluation LLM served through an OpenAI-compatible MaaS gateway or a directly hosted OpenAI-compatible endpoint. Required for Ragas metrics. |
| `optimization_metric` | Required evaluator-qualified objective ID. Select an eligible metric explicitly, including for fixed runs. |
| `optimization_max_rag_patterns` | Positive integer limiting how many candidates start benchmark evaluation. Defaults to 5 as in [ADR 0002](./ODH-ADR-0002-experiment-settings.md#pipeline-parameters). |

Use authorized model Secrets from the run's namespace. Both endpoint types use `OPENAI_BASE_URL` for the API base URL and `OPENAI_MODEL` for the model ID. Authenticated endpoints also require `OPENAI_API_KEY`. The LLM and embedding Secrets can point to the same MaaS gateway and each specify the model ID for its role. [ADR 0002 model Secrets](./ODH-ADR-0002-experiment-settings.md#model-secrets)

Runs using only evaluators that make no model calls can omit both model Secret inputs. AutoRAG uses the same evaluator models for every candidate in the experiment. `custom_rag_config.request.model` belongs to the RAG endpoint's request, and `custom_rag_secret_name` supplies that endpoint's Connection.

### Custom RAG benchmark data

The benchmark is a non-empty JSON array using the field names from [ADR 0002](./ODH-ADR-0002-experiment-settings.md#benchmark-json). The Dashboard and ai4rag apply the following rules for remote endpoints.

| Field | Requirement |
| --- | --- |
| `question` | Required non-empty string on every row. |
| `correct_answers` | Required on every row for metrics that use reference answers. |
| `correct_answer_document_keys` | Required on every row for document-hit metrics. Use the remote endpoint's canonical document keys. |

Validate each supplied reference field as a non-empty array of non-empty strings. An omitted field makes metrics that depend on it ineligible for the whole run. Reject the run if the selected objective is ineligible. A question-only benchmark can use `unitxt:faithfulness` when the endpoint exposes passage evidence. The remote endpoint owns the corpus, so validation requires no local document inventory or ingestion step.

### Required endpoint contract

`custom_rag_config` directly describes one mode. An endpoint owner can publish multiple templates for the same endpoint as separate ConfigMaps, GitOps files, or KFP presets. Each run supplies one template and can reuse the same Connection. The base request defines the mode, data sources, and access scope for the experiment.

| Field | Requirement |
| --- | --- |
| `api_version`, `name` | Wire profile and optional display name. Omitting the profile selects `responses.v1`. AutoRAG derives the contract digest. |
| `request` | Required base JSON object. For `https_json.v1` it includes a string placeholder at `input_path`. |
| `request_schema` | Required for `https_json.v1` only. Supply a closed schema for the JSON request. The `responses.v1` profile uses the built-in schema exclusively. |
| `input_path`, `answer_path` | Required for `https_json.v1` only. JSON Pointers relative to the request and response roots, respectively. |
| `response_schema` | Optional for `https_json.v1` only. When supplied, validate the response against it before extracting the answer or evidence. |
| `tunable_paths` | Optional for both profiles. Lists the JSON Pointers to existing scalar request fields that candidates may vary. An omitted or empty list fixes all fields. |
| `evidence` | Optional extraction rules for retrieved passages and, when needed, canonical benchmark document keys. The rule shape depends on the profile. |

The Dashboard and pipeline use the same effective schema, including for fixed runs. Endpoint-supplied schemas use a bounded JSON Schema Draft 2020-12 vocabulary with `type`, `properties`, `required`, `additionalProperties: false`, one `items` schema per array, `enum`, `const`, and numeric, string-length, and array-length bounds. Reject unknown keywords and external references. Schemas, mappings, and other configuration metadata stay out of the HTTP body. The endpoint remains responsible for applying settings, enforcing authorization, and rejecting unsupported combinations.

The Dashboard labels the destination supplied by the Connection **Endpoint URL**. The Connection controls the HTTPS destination and authentication. Template settings apply to the JSON body. Endpoint owners supply downstream credentials and protocol translation through the endpoint or their proxy.

### Fixed settings and candidate selection

`search_space_config.candidate_sets` is an ordered list of override maps. Each map defines one candidate by assigning one scalar value per JSON Pointer. To sweep multiple values for one field, supply one map per value. To vary fields together, put their values in the same map.

For both profiles, each override must appear in `custom_rag_config.tunable_paths`. Paths are relative to `custom_rag_config.request`. The Dashboard offers only the listed controls. The Dashboard and pipeline reject invalid paths, protected fields and their descendants, object or array targets, and fields fixed by `const` or a single-value `enum`. Validate these restrictions on the allowlist itself and check each override against the effective schema.

Apply each map independently to the base request, retain omitted values, and deduplicate identical requests in first-seen order. Evaluate eligible candidates in that order until the budget is exhausted. GAM ranks the completed candidates by the selected objective.

For the custom RAG pipeline, omitted or empty `candidate_sets` evaluates the base request once. To include the base request in a sweep, add an empty map (`{}`) or supply overrides that reproduce it. Both cases use the same preflight and artifacts.

In `responses.v1`, the built-in profile defines protected paths for each standard tool type. For example, it protects `type`, `server_url`, `allowed_tools`, `require_approval`, `vector_store_ids`, and `filters` wherever they apply under `/tools/<index>/`, as well as top-level `tool_choice` and `include`. Tool count and order, identities, destinations, tool allowlists, approval settings, data-source bindings, and access filters stay fixed. For `https_json.v1`, the endpoint owner excludes fields that control these boundaries from `tunable_paths`. AutoRAG rejects `input_path` in either the allowlist or an override. Both profiles validate the base request and search declarations before preflight and each composed request before transmission.

## Wire contract and evaluation

`RemoteRAGTemplate` in ai4rag uses the selected profile to build the HTTPS request and extract a final answer and any declared evidence. Both profiles pass those results to the same evaluators. The endpoint resolves retrieval, tools, and generation within the call.

### Responses API (`responses.v1`)

Build the HTTPS POST URL from the Connection's base URL. Trim trailing slashes from the path and preserve gateway prefixes. Append `/responses` if the final path segment is `v1`, otherwise append `/v1/responses`. For example, both `https://example.com/gateway` and `https://example.com/gateway/v1/` resolve to `https://example.com/gateway/v1/responses`. Apply this rule to preflight, evaluation, and replay.

The built-in, versioned schema defines the supported synchronous subset of the [OpenAI Responses API](https://developers.openai.com/api/reference/resources/responses/methods/create). Accept only standard request fields, tool types, and output item types defined by that schema. Reject endpoint-supplied schemas and custom wire fields for this profile. Use `https_json.v1` for an endpoint that requires proprietary request fields, tool types, or response mappings.

AutoRAG validates the base request and injects `input`, `stream: false`, and `store: false`. The profile reserves those fields and the conversation, previous-response, and background controls. The configuration can supply fixed `tool_choice` and `include` values. The endpoint must complete tool execution within the call.

A successful call returns HTTP 200, `object: "response"`, and `status: "completed"`. Find the final assistant `message` in `output[]` and concatenate its `content[]` blocks of type `output_text` in order. Require an unambiguous, non-empty answer. Evidence rules can select standard tool results such as `file_search_call.results`.

#### Deployed AutoRAG agents

For an [AutoRAG one-click deployment](./ODH-ADR-0004-rag-pattern-inference.md#responses-compatible-request) that supplies its own model, use `request: {}` to evaluate the mounted defaults. List only standard controls the deployment accepts and applies in `tunable_paths`, and include each control in the base request. The store, embedding model, and retrieval settings stay fixed.

An agent that returns only a final message supports answer-based evaluation. If the agent exposes passages in a proprietary response field, use `https_json.v1` with explicit answer and evidence mappings for that endpoint.

### Custom JSON endpoint (`https_json.v1`)

AutoRAG sends one `POST` with an `application/json` body to the exact HTTPS URL supplied by the Connection. A successful call returns HTTP 200 with an `application/json` response containing a JSON object with a final answer. The endpoint owner supplies a base request and a closed schema that declares the payload shape, plus literal JSON Pointers describing where the question goes and where the answer comes back. The schema validates shape and values. The pointers define how AutoRAG uses the fields.

1. At submission, check that `input_path` resolves to an existing string placeholder and that the schema declares that field as a string. Validate the rest of the base request and candidate overrides, deferring value constraints such as `minLength` on the placeholder. Before each preflight or benchmark call, apply the overrides, replace the placeholder with the question, and validate the complete payload against the schema.
2. Parse the JSON response, validate it against `response_schema` when supplied, then read a non-empty string at `answer_path`. A missing path or a value of the wrong type is a contract failure.
3. When evidence is configured, resolve the declared result array and passage text. Extract document keys when `document_id_path` is declared. The request body and reply use the endpoint owner's field names.

### Evidence and metric eligibility

* For `responses.v1`, each evidence rule selects items in `output[]` whose `type` matches the rule's `output_type`. Declare at most one rule per standard tool output type. When evidence is configured, at least one item must match. For every matching item, `results_path` must resolve to an array relative to that item.
* For `https_json.v1`, the configuration can declare one evidence mapping. Its `results_path` resolves from the response root to an array.

In both profiles, `text_path` is required and must resolve relative to each result to a non-empty passage string. `document_id_path` is optional for passage-based metrics. When declared, it resolves relative to each result and must yield a non-empty document key. Use literal JSON Pointers to address existing values. The endpoint or proxy exposes results as a JSON array.

Document-hit metrics require `document_id_path` in every declared evidence rule and a non-empty `correct_answer_document_keys` list on every benchmark row. AutoRAG populates `answer_contexts[].document_key` only for evidence rules that declare `document_id_path`. It copies returned keys unchanged and scores hits by exact string equality against the benchmark keys. A non-empty string with no match counts as a miss, even if it comes from a different namespace. If all returned keys miss, the row records zero document hits. Preserve every passage in `answer_contexts` even when its rule omits `document_id_path`.

Emit passages in source order, using output-item and result order for Responses. Preserve duplicates, step boundaries, and source metadata such as scores or queries when provided. Record `context_source: "retrieval_results"` for this evidence. Concatenated results do not establish a global rank or prove which passages generation used.

Custom RAG uses the metric IDs from [ADR 0005](./ODH-ADR-0005-rag-pattern-evaluation.md#metric-catalog). It determines the active metrics from the run inputs without a preset. The table lists requirements beyond the benchmark question and captured answer. Reference answers and benchmark document keys must be available on every row for metrics that require them.

| Metric | Additional requirements |
| --- | --- |
| `unitxt:answer_correctness` | At least one reference answer. |
| `unitxt:faithfulness` | Passage evidence. |
| `unitxt:context_correctness` | Ranked passages with document keys and benchmark document keys. |
| `ragas:faithfulness` | Passage evidence and an evaluation LLM. |
| `ragas:answer_relevancy` | An evaluation LLM and an evaluation embedding model. |
| `ragas:context_precision` | Ranked passages, a reference answer, and an evaluation LLM. |
| `ragas:context_recall` | Passage evidence, a reference answer, and an evaluation LLM. |

For ranked metrics, the endpoint owner sets `ranked: true` on a single evidence rule to declare that each response supplies one result array in rank order. The default is `false`. Validate that exactly one matching array is present when ranking is declared. When the configuration omits evidence rules, omit `answer_contexts` from evaluation rows.

An empty array represents a completed retrieval with no matches. Missing declared evidence, malformed results, and invalid values at a declared `document_id_path` are contract errors.

Hosted web search commonly returns URL citations and source lists. Metrics such as faithfulness and context precision require the endpoint or proxy to expose the actual retrieved passages. Document-hit metrics also require the benchmark document keys. [Web search citations and sources](https://developers.openai.com/api/docs/guides/tools-web-search)

Before preflight, select every metric whose requirements are met and freeze the list for the run. AutoRAG computes these metrics locally and records their IDs. Omitting an evaluator Secret excludes the metrics that need it. A supplied but invalid Secret fails validation. `custom:overall_score` is the equal-weight mean of all active metrics in the table and requires at least one active metric. If a constituent score is missing, the composite is unavailable for that row. Unavailable usage is recorded as unavailable.

### Preflight and failures

The Dashboard shows eligible objectives based on the benchmark inputs, declared evidence, and selected evaluator Secrets. Require the user to select an `optimization_metric` explicitly at submission. Validate the contract, search space, and objective eligibility locally. Reject a missing, unqualified, or ineligible objective. Validate the Secrets for the models used by the metrics scheduled for scoring. Before probing the RAG endpoint, verify that each model supports its required role at the endpoint configured in its Secret.

Preflight sends the same representative benchmark question for the first 10 requests in the normalized candidate sequence, or every request if the sequence is shorter. A fixed run probes its base request. Preflight checks endpoint access, final-answer conformance, and declared evidence. The pipeline records which candidates were probed and their results.

Request timeouts, concurrency, and retries are pipeline execution settings. Retry transient failures within the execution budget. A candidate that fails preflight is recorded and excluded. Unprobed candidates remain eligible for evaluation. Preflight consumes no candidate budget. Each candidate consumes one slot when benchmark evaluation starts, even if it later fails. Retries use the same slot.

### Benchmark completeness and ranking

Each candidate must return a valid response and produce all scores required by `optimization_metric` for every benchmark row. An exhausted timeout, a refusal that leaves no valid answer, invalid evidence, or a missing required evaluator score makes the candidate incomplete. Retain the row failures and completed row scores for diagnosis. Compute the ranking objective over the full benchmark only. Incomplete candidates receive no ranking score and cannot win, even if 95% of their rows succeeded.

Stop immediately on endpoint authentication or authorization errors or a confirmed contract failure shared by all candidates. A failure attributed to particular request values or benchmark inputs affects that candidate. Continue within budget while eligible candidates remain. If none produces a complete evaluation, surface an unsuccessful run with diagnostics and no winner. A run with at least one complete candidate may rank the complete candidates and reports incomplete candidates separately.

## Artifacts and inference

* `responses.v1` uses `template_id: "custom:remote_responses"` and `inference.kind: "remote_responses"`. `https_json.v1` uses `template_id: "custom:remote_https_json"` and `inference.kind: "remote_https_json"`. Neither profile generates an indexing recipe, indexing notebook, deployment `runtime_spec`, or starter kit.
* `settings.request` records the effective non-secret winning HTTP body with the per-question value excluded. For `responses.v1`, save the request after candidate overrides and before injecting `input`, `stream`, and `store`. On replay, validate the saved request and inject the new question as `input`, `stream: false`, and `store: false`. For `https_json.v1`, retain the placeholder at `input_path` and replace it with the new question on replay.
* `inference.remote_spec` records the Connection reference, optional display name, and a contract snapshot of the resolved profile, effective request schema, base request, any supplied response schema, and the profile's input, output, tuning, and evidence mappings as applicable. Compute `contract_digest` as SHA-256 over the snapshot serialized as canonical JSON. The run also retains the effective search space, evaluation rows, and candidate completeness. [JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785.html)
* Optimization, generated inference notebooks, and Dashboard testing use the same remote client. Inference supplies a new question, resolves the authorized Connection, and reuses the saved request. The saved configuration supports replay. Endpoint implementation and data may change independently.
* MLflow uses the parent run and per-pattern child runs from [ADR 0006](./ODH-ADR-0006-mlflow-integration.md). Record the contract digest, optional display name, non-secret settings, metrics, and artifact references.

### Optional RAGAS-compatible export

For optional external scoring in EvalHub, consumers can derive a JSONL file on demand from a candidate's recorded evaluation rows. The format uses one object per benchmark row with a valid response and the field names expected by the RAGAS adapter. [EvalHub RAGAS dataset format](https://github.com/eval-hub/eval-hub-contrib/tree/main/adapters/ragas#dataset-format)

| Export field | Source |
| --- | --- |
| `user_input` | Benchmark `question`. |
| `response` | Captured `answer`. |
| `reference` | First entry in `correct_answers`, following AutoRAG's Ragas evaluator. Omit if no reference answer is available. |
| `retrieved_contexts` | Ordered list of passage strings from `answer_contexts[].text`. Omit when evidence is unavailable. Use an empty array when retrieval returned no results. |

`evaluation_results.json` remains the source for row-level scores, retrieval evidence, and document keys. The JSONL export follows the same access and retention rules. [ADR 0005 evaluation results](./ODH-ADR-0005-rag-pattern-evaluation.md#evaluation_resultsjson)

## Security and privacy

Benchmark questions and instructions go to the selected endpoint. Both profiles require HTTPS and certificate verification for authorized Connections. Reject non-HTTPS URLs and redirects. Credentials are resolved from the Connection for the selected destination. Credentials stay out of request settings, schemas, logs, and artifacts. The endpoint owns downstream tool authorization. Users select a configuration whose data sources and tools are appropriate for the benchmark. Retrieved content follows evaluation-artifact access and retention rules. Model-based evaluators receive the answers and contexts they require.

The `responses.v1` profile rejects credential-bearing fields, including MCP `authorization` and `headers`, even when their values are empty or null. It also rejects tool URLs with embedded credentials, including user info and signed query strings. Apply the same credential policy to all schemas and payloads in `https_json.v1`. Endpoint-supplied schemas cannot declare credential fields or embed secrets in schema values such as `const` and `enum`. The endpoint or proxy supplies downstream credentials at runtime. [Responses API MCP fields](https://developers.openai.com/api/reference/resources/responses/methods/create)

Validate the base request, any supplied schemas, and candidate overrides at submission, before persisting KFP run parameters or recording input values in logs or artifacts. The pipeline repeats these checks before preflight and saves the contract snapshot, effective search space, and winning request only from validated configuration. Validation diagnostics identify the rejected field and reason without echoing the supplied value or raw configuration.

## Alternatives

| Alternative | Decision |
| --- | --- |
| Hard-code a single `file_search` profile | A small first implementation, but creates an AutoRAG change for each new tool or provider request shape. Use it as a reference configuration. |
| Extend the document-indexing pipeline | A dedicated remote pipeline has fewer inputs because the remote endpoint already owns its data and tools. |
| Execute customer code or tool calls in AutoRAG | Keep tool execution and any protocol translation with the endpoint or its proxy. |

## Examples

The examples omit the shared benchmark location inputs. The file-search and MCP examples use the default `responses.v1` profile and can share a Connection. The final example uses `https_json.v1` with a Connection pointing to a custom operation.

### Deployed AutoRAG agent with a final answer

This fixed run uses the mounted model and compares the final answer with the benchmark's reference answers.

```yaml
custom_rag_secret_name: deployed-autorag
optimization_metric: unitxt:answer_correctness
custom_rag_config:
  request: {}
```

### File search with retrieval evidence

This template uses the built-in schema alone. The endpoint returns the full benchmark key, such as `product-manuals/xr-200-manual.pdf`, in each result's `attributes.doc_id`. `/filename` also works if the endpoint returns the full canonical key in that field. The sweep evaluates the base request (`{}`) and two alternatives that vary the result count, relevance threshold, and output token limit together. [Responses API reference](https://developers.openai.com/api/reference/resources/responses/methods/create)

```yaml
custom_rag_secret_name: search-endpoint
optimization_metric: ragas:faithfulness
eval_llm_secret_name: evaluation-llm
custom_rag_config:
  name: warranty_search
  tunable_paths:
    - /tools/0/max_num_results
    - /tools/0/ranking_options/score_threshold
    - /max_output_tokens
  request:
    model: customer-rag
    max_output_tokens: 800
    tools:
      - type: file_search
        vector_store_ids: [warranty-documents]
        max_num_results: 10
        ranking_options:
          score_threshold: 0.25
    tool_choice: {type: file_search}
    include: [file_search_call.results]
  evidence:
    - output_type: file_search_call
      results_path: /results
      text_path: /text
      document_id_path: /attributes/doc_id
search_space_config:
  candidate_sets:
    - {}
    - /tools/0/max_num_results: 5
      /tools/0/ranking_options/score_threshold: 0.45
      /max_output_tokens: 500
    - /tools/0/max_num_results: 20
      /tools/0/ranking_options/score_threshold: 0.1
      /max_output_tokens: 1200
```

### MCP with a fixed tool allowlist

The endpoint resolves MCP calls within the request. The allowlist exposes only the read-only `lookup_catalog` tool. The sweep varies the output token limit. The benchmark supplies reference answers for Unitxt answer correctness. [MCP tool filtering](https://developers.openai.com/api/docs/guides/tools-connectors-mcp#filtering-tools)

```yaml
custom_rag_secret_name: search-endpoint
optimization_metric: unitxt:answer_correctness
custom_rag_config:
  name: catalog_search
  tunable_paths: [/max_output_tokens]
  request:
    model: customer-catalog
    max_output_tokens: 500
    tools:
      - type: mcp
        server_label: catalog
        server_url: https://retrieval.example.com/mcp
        allowed_tools: [lookup_catalog]
        require_approval: never
search_space_config:
  candidate_sets:
    - {}
    - /max_output_tokens: 1000
```

### Custom HTTPS JSON endpoint with passage-only evidence

The Connection points to an operation such as `https://rag.example.com/api/search`. The endpoint accepts a JSON question and returns a final answer and passages in its own format. AutoRAG replaces the `query` placeholder for each benchmark question and sweeps `top_k` with a fixed collection.

```yaml
custom_rag_secret_name: support-endpoint
optimization_metric: unitxt:faithfulness
custom_rag_config:
  api_version: https_json.v1
  name: support_search
  request:
    query: ""
    collection: support-docs
    top_k: 5
  request_schema:
    type: object
    additionalProperties: false
    required: [query, collection, top_k]
    properties:
      query: {type: string, minLength: 1}
      collection: {type: string, const: support-docs}
      top_k: {type: integer, minimum: 1, maximum: 20}
  input_path: /query
  answer_path: /result/answer
  tunable_paths: [/top_k]
  evidence:
    results_path: /result/passages
    text_path: /text
search_space_config:
  candidate_sets:
    - {}
    - /top_k: 10
```

A response for that configuration has this shape.

```json
{
  "result": {
    "answer": "The controller has a three-year warranty.",
    "passages": [
      {
        "text": "The controller includes a three-year warranty."
      }
    ]
  }
}
```

## Related

* [Responses API reference](https://developers.openai.com/api/reference/resources/responses/methods/create) · [File search](https://developers.openai.com/api/docs/guides/tools-file-search) · [Web search](https://developers.openai.com/api/docs/guides/tools-web-search) · [MCP tools](https://developers.openai.com/api/docs/guides/tools-connectors-mcp)
* [EvalHub SDK live endpoint response collector](https://github.com/eval-hub/eval-hub-sdk#live-endpoint-response-collection-experimental)
* [Optimization settings and benchmark identity](./ODH-ADR-0002-experiment-settings.md)
* [RAG pattern inference](./ODH-ADR-0004-rag-pattern-inference.md) · [RAG pattern evaluation](./ODH-ADR-0005-rag-pattern-evaluation.md) · [MLflow integration](./ODH-ADR-0006-mlflow-integration.md)
