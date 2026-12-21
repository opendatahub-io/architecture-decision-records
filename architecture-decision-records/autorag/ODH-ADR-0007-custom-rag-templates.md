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

Provide a dedicated KFP pipeline to evaluate and optimize a deployed RAG application. Each run uses one endpoint, one request, and one protocol.

| Protocol | Use |
| --- | --- |
| `responses` | Call the OpenAI Responses API. AutoRAG supplies the question and reads the final assistant message using the standard API fields. |
| `http_json` | Call a JSON endpoint over HTTPS. The endpoint owner specifies where to insert the question and where to read the answer and optional retrieved passages. |

AutoRAG applies candidate settings, evaluates answers against a shared benchmark, ranks candidates, and records results in MLflow. The endpoint handles retrieval, tool execution, and generation.

### Optimization and replay

```mermaid
flowchart TB
    subgraph run[" "]
        direction LR
        inputs("<b>Experiment inputs</b><br/><br/><b>Endpoint</b><br/>Connection and request<br/><br/><b>Protocol</b><br/>responses or http_json<br/><br/><b>Candidate sets</b><br/>Grouped values or ranges<br/><br/><b>Benchmark</b><br/>Questions and objective")
        pipeline("<b>AutoRAG pipeline</b><br/><br/><b>1 · Apply settings</b><br/>One candidate at a time<br/><br/><b>2 · Call the endpoint</b><br/>Once per question<br/><br/><b>3 · Score answers</b><br/>Unitxt or Ragas<br/><br/><b>4 · Rank candidates</b><br/>By the selected metric")
        app("<b>Existing RAG app</b><br/><br/><b>Receive</b><br/>Question and settings<br/><br/><b>Retrieve</b><br/>Existing index and tools<br/><br/><b>Generate</b><br/>Deployed model<br/><br/><b>Return</b><br/>Answer and any passages")
        inputs --> pipeline
        pipeline <-->|HTTPS| app
    end
    subgraph results[" "]
        direction LR
        history("<b>Compare results</b><br/>MLflow and<br/>evaluation_results.json") --> pattern("<b>Save pattern.json</b><br/>Optimized request and<br/>inference settings") --> replay("<b>Replay</b><br/>Ask a new question<br/>at the same endpoint")
    end
    run --> results
    classDef paper fill:#ffffff,stroke:#bbcddd,color:#183550
    classDef blue fill:#e4efff,stroke:#87aff2,color:#164588
    classDef teal fill:#103d41,stroke:#103d41,color:#ffffff
    class inputs,history paper
    class pipeline,pattern blue
    class app,replay teal
    style run fill:#f5f8fc,stroke:#d9e3ef
    style results fill:#f5f8fc,stroke:#d9e3ef
```

## Why

Teams with an existing RAG application want to measure how changing settings such as the retrieval limit or relevance threshold affects answer quality. They can run the same questions against each configuration without moving their corpus, rebuilding an index, or sharing application code. The winning settings can be reused against the same endpoint.

## Scope

The first version supports independent benchmark questions and a single final text answer per request. Streaming, background jobs, conversation state, client-executed tools, approval or continuation loops, index construction and promotion, OpenAPI operation discovery, custom authentication flows, multi-step HTTP workflows, and customer code execution in AutoRAG are outside scope.

## Configuration

| Pipeline input | Role |
| --- | --- |
| `endpoint_secret_name` | Name of the Secret backing the authorized [HTTP Endpoint Connection](#http-endpoint-connection) for the RAG application or customer proxy. |
| `endpoint_config` | Required. See [Endpoint configuration](#endpoint-configuration) for the fields each protocol requires. |
| `search_space_config` | Required. Define one or more [candidate sets](#candidate-sets) for either protocol. |
| `test_data_secret_name`, `test_data_bucket_name`, `test_data_key` | Benchmark access and location. See [Custom RAG benchmark data](#custom-rag-benchmark-data). |
| `eval_embedding_secret_name` | Optional Secret for the evaluation embedding model served through an OpenAI-compatible MaaS gateway or a directly hosted OpenAI-compatible endpoint. Omit it to skip metrics that require embeddings, such as Ragas answer relevancy. |
| `eval_llm_secret_name` | Secret for the evaluation LLM served through an OpenAI-compatible MaaS gateway or a directly hosted OpenAI-compatible endpoint. Required for Ragas metrics. |
| `optimization_metric` | Required evaluator-qualified objective ID. Select an eligible metric explicitly, including for fixed runs. |
| `optimization_max_rag_patterns` | Positive integer limiting how many candidates start benchmark evaluation. Defaults to 5 as in [ADR 0002](./ODH-ADR-0002-experiment-settings.md#pipeline-parameters). |

### HTTP Endpoint Connection

Both protocols use the same RHOAI **HTTP Endpoint** Connection type. The Dashboard uses Connection type metadata to identify compatible Connections and labels the destination **Endpoint URL**. AutoRAG reads two keys from the referenced Secret in the run's namespace.

| Secret key | Requirement |
| --- | --- |
| `ENDPOINT_URL` | Required. For `responses`, supply the HTTPS base URL, optionally ending in `/v1`. For `http_json`, supply the full HTTPS operation URL, including the path. |
| `API_KEY` | Optional. Supply the raw token. AutoRAG sends `Authorization: Bearer <API_KEY>` when the key is present. Omit the key for unauthenticated requests. |

AutoRAG uses these rules for benchmark evaluation and replay. A customer proxy can handle other authentication schemes required by downstream services.

### Evaluator model Secrets

Use authorized model Secrets from the run's namespace. MaaS and directly hosted evaluator models use `OPENAI_BASE_URL` for the API base URL and `OPENAI_MODEL` for the model ID. Authenticated endpoints also require `OPENAI_API_KEY`. The LLM and embedding Secrets can point to the same MaaS gateway and each specify the model ID for its role. [ADR 0002 model Secrets](./ODH-ADR-0002-experiment-settings.md#model-secrets)

For Unitxt metrics alone, omit both `eval_llm_secret_name` and `eval_embedding_secret_name`. To include Ragas metrics, supply `eval_llm_secret_name`. Without `eval_embedding_secret_name`, AutoRAG skips metrics that require embeddings, such as `ragas:answer_relevancy`.

AutoRAG uses the same evaluator models for every candidate in the experiment. `endpoint_config.request.model` belongs to the RAG endpoint's request, and `endpoint_secret_name` supplies that endpoint's Connection.

### Custom RAG benchmark data

Use the [ADR 0002 benchmark format](./ODH-ADR-0002-experiment-settings.md#benchmark-json). Each row requires `question`. Include `correct_answers` on every row when a metric uses reference answers. For Custom RAG, `correct_answer_document_keys` is optional. The pipeline skips corpus validation and excludes document-hit metrics even when keys are supplied.

### Endpoint configuration

For `responses`, the only required fields in `endpoint_config` are `protocol` and `request`. AutoRAG uses the [Responses API](#responses-api) to insert the question and extract the answer. For `http_json`, supply a `mapping` object that identifies the question, answer, and optional retrieved passages.

| Field in `endpoint_config` | `responses`                                                 | `http_json` |
| --- |-------------------------------------------------------------| --- |
| `protocol` | Required. Set to `responses`.                               | Required. Set to `http_json`. |
| `request` | Required. JSON object with standard Responses API settings. | Required. JSON object with a string placeholder for the question. |
| `name` | Optional display name.                                      | Optional display name. |
| `mapping` | Rejected.                                                   | Required. See [HTTP JSON](#http-json). |

`endpoint_config.name` is an optional human-readable name for the configuriation. It helps users distinguish configurations that share an endpoint, such as `hybrid_search` and `semantic_search`, when tracking and comparing experiments.

For passage-based metrics with `responses`, configure `file_search` and include `file_search_call.results` in `request.include`. AutoRAG extracts the passages automatically.

All paths use [JSON Pointer](https://www.rfc-editor.org/rfc/rfc6901) syntax. AutoRAG builds the HTTP body from `request` after applying candidate settings and inserting the question. It records the selected protocol in `inference.runtime_spec.protocol`.

### Candidate sets

`search_space_config.candidate_sets` is a list of groups. Each group maps JSON Pointers to fields in `endpoint_config.request`. AutoRAG combines values **within each group** and evaluates the resulting requests. Values from separate groups are never combined. Fields omitted from a group retain their original request values.

| Value | Example | Effect |
| --- | --- | --- |
| Scalar | `500` | Fix the field at this value for the group. |
| List | `[3, 5]` | Try each listed value. |
| Numeric range | `{min: 10, max: 20, step: 5}` | Try 10, 15, and 20. |

Use `candidate_sets: [{}]` to evaluate the original request alone. To include it as a baseline in a sweep, add `{}` as the first group. A group containing only scalar overrides specifies one exact combination.

For example, the following groups limit retrieval to three or five results when the output budget is 500 tokens.

```yaml
search_space_config:
  candidate_sets:
    - /max_output_tokens: 500
      /tools/0/max_num_results: [3, 5]
    - /max_output_tokens: [1000, 2000]
      /tools/0/max_num_results: {min: 10, max: 20, step: 5}
```

The first group produces two requests and the second produces six. To evaluate all eight, set `optimization_max_rag_patterns` to at least 8.

#### Expansion and validation

* Process groups in list order. Within a group, sort pointers lexicographically and vary the last pointer fastest. Preserve the order of choices in each list.
* Lists must contain at least one choice. Numeric ranges require `min <= max` and a positive `step`. Start at `min` and add `step` until the next value would exceed `max`.
* Evaluate distinct requests in first-seen order up to `optimization_max_rag_patterns`. The baseline counts toward this limit. Overlapping groups consume only one evaluation per distinct request.
* Each pointer must target an existing string, number, or boolean. Every expanded value must preserve the target's JSON type. Only the selected scalar values appear in the HTTP body and `settings.request`.
* Keep the question, tool identities and destinations, permissions, data sources, filters, `tool_choice`, and `include` fixed. For `http_json`, the endpoint owner must enforce access restrictions on application-specific fields.

## Endpoint protocols

`RemoteRAGTemplate` in ai4rag sends one synchronous HTTPS POST per question and candidate. Both protocols require HTTP 200 and a text answer.

### Responses API

Use the [OpenAI Responses API](https://developers.openai.com/api/reference/resources/responses/methods/create). Append `/responses` to a base URL ending in `/v1`, otherwise append `/v1/responses`. Trim trailing slashes first and preserve gateway prefixes. The URL identifies the major API version. OpenAI allows [backwards-compatible additions](https://developers.openai.com/api/reference/overview#backwards-compatibility) within a major version. AutoRAG does not require a separate schema version or a user-supplied schema.

AutoRAG sets `input` to the benchmark question and sends `stream: false` and `store: false`. The endpoint completes all tool calls within the request. For a completed response (`object: "response"`, `status: "completed"`), concatenate the `output_text` blocks of the final assistant message in `output[]` in order.

When file search results are included, read `results[].text` from completed file search calls in output order. Citations alone do not supply passages. [File search results](https://developers.openai.com/api/docs/guides/tools-file-search#include-search-results-in-the-response)

### HTTP JSON

AutoRAG sends the JSON request to the exact Connection URL. The `mapping` object stays out of the HTTP body.

| Field in `mapping` | Requirement | Pointer starts at |
| --- | --- | --- |
| `question` | Required. Selects the string placeholder AutoRAG replaces with each benchmark question. | Request root |
| `answer` | Required. Selects the final answer string. | Response root |
| `contexts.path` | Required when `contexts` is present. Selects the array of retrieved passages. | Response root |
| `contexts.text` | Required when `contexts` is present. Selects the passage text. | Each item in the selected array |

Include `mapping.contexts` for passage-based metrics. Otherwise it is optional. The question and answer mappings must resolve to strings.

## Evaluation

Use the [ADR 0005 metrics](./ODH-ADR-0005-rag-pattern-evaluation.md#metric-catalog) supported by the benchmark, protocol, and evaluator Secrets. At submission, select the same metrics for all candidates and reject an ineligible `optimization_metric`. Answer correctness requires reference answers. Faithfulness requires passage text. Ragas context recall and precision require both passages and a reference answer.

If a response contains no retrieved passages, skip only the metrics that require them for that benchmark row. `custom:overall_score` averages the other available scores with equal weight and requires at least one score.

Each entry in `answer_contexts` contains `text` and may include `document_key` when available. For both protocols, AutoRAG records retrieved passages in `answer_contexts` in the order returned by the endpoint and uses that order for `ragas:context_precision`. Omit the field when passages are unavailable, including when the model skips file search. An empty array means retrieval completed with no matches.

## Artifacts and inference

Both protocols use `template_id: "custom_rag"` in [`pattern.json`](./ODH-ADR-0004-rag-pattern-inference.md#patternjson). The shared `inference.runtime_spec` references an existing endpoint. Omit `indexing` and the deployment fields `framework`, `image`, and `config_map`.

Candidate overrides change the request. The protocol, Connection reference, and any mapping stay fixed across the run. To replay a selected pattern, the client combines both parts of the artifact with a new question.

```mermaid
flowchart TD
    C("Request and<br/>candidate overrides") --> Q("<b>settings.request</b>")
    E("Protocol, Connection<br/>and any mapping") --> T("<b>inference.runtime_spec</b>")
    Q --> P("<b>Selected pattern.json</b><br/>Replay with a new question")
    T --> P
    P -->|responses| B("Use standard<br/>Responses fields")
    P -->|http_json| M("Use the saved<br/>runtime_spec.mapping")
    B --> H("<b>Existing RAG app</b><br/>Answer and any passages")
    M --> H
    classDef paper fill:#ffffff,stroke:#bbcddd,color:#183550
    classDef blue fill:#e4efff,stroke:#87aff2,color:#164588
    class C,E,B,M paper
    class Q,T,P blue
    style H fill:#103d41,stroke:#103d41,color:#ffffff
```

| Field | Value |
| --- | --- |
| `settings.request` | Request after applying the candidate overrides. For `responses`, save it before injecting `input`, `stream`, and `store`. For `http_json`, retain the question placeholder. |
| `inference.runtime_spec.protocol` | Protocol from `endpoint_config.protocol`. |
| `inference.runtime_spec.name` | Optional display name from `endpoint_config.name`. |
| `inference.runtime_spec.connections.endpoint_secret_name` | Reference to the HTTP Endpoint Connection supplied through `endpoint_secret_name`. |
| `inference.runtime_spec.mapping` | Required for `http_json`. Copy `endpoint_config.mapping` unchanged. Omit for `responses`. |

Replay resolves the Connection and applies the [protocol rules](#endpoint-protocols) to the saved request with a new question. The endpoint and its data can change independently. See the [pattern examples](#pattern-examples).

Retain the search space, row-level results, and candidate status with the run. Follow [ADR 0006](./ODH-ADR-0006-mlflow-integration.md) for MLflow parent and per-pattern child runs.

## Security and privacy

Benchmark questions and instructions go to the selected endpoint. Both protocols require HTTPS and certificate verification for authorized Connections. Reject non-HTTPS URLs and redirects. Credentials are resolved from the Connection for the selected destination. Credentials stay out of request settings, logs, and artifacts. The endpoint owns downstream tool authorization. Users select a configuration whose data sources and tools are appropriate for the benchmark. Retrieved content follows evaluation-artifact access and retention rules. Model-based evaluators receive the answers and contexts they require.

The `responses` protocol rejects credential-bearing fields, including MCP `authorization` and `headers`, even when their values are empty or null. It also rejects tool URLs with embedded credentials, including user info and signed query strings. Apply the same credential policy to the request and candidate overrides in `http_json`. The endpoint or proxy supplies downstream credentials at runtime. [Responses API MCP fields](https://developers.openai.com/api/reference/resources/responses/methods/create)

Validate the request, mappings, and candidate overrides before persisting KFP parameters and again before execution. Diagnostics identify the rejected field and reason without echoing the supplied value or raw configuration.

## Alternatives

| Alternative | Decision |
| --- | --- |
| Hard-code a single `file_search` configuration | A small first implementation, but creates an AutoRAG change for each new tool or provider request shape. Use it as a reference configuration. |
| Extend the document-indexing pipeline | A dedicated remote pipeline has fewer inputs because the remote endpoint already owns its data and tools. |
| Execute customer code or tool calls in AutoRAG | Keep tool execution and any protocol translation with the endpoint or its proxy. |

## Examples

The examples omit the shared benchmark location inputs. File search and MCP use the `responses` protocol. The final example uses `http_json` with the full operation URL in its Connection.

### File search with retrieval evidence

The standard `include` field requests the passages needed for faithfulness scoring. The first group evaluates the original request. The next two groups pair each output token limit and relevance threshold with two retrieval limits, yielding five candidates in total. [Responses API reference](https://developers.openai.com/api/reference/resources/responses/methods/create)

```yaml
endpoint_secret_name: search-endpoint
optimization_metric: ragas:faithfulness
eval_llm_secret_name: evaluation-llm
endpoint_config:
  protocol: responses
  name: warranty_search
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
search_space_config:
  candidate_sets:
    - {}
    - /tools/0/max_num_results: [5, 3]
      /tools/0/ranking_options/score_threshold: 0.45
      /max_output_tokens: 500
    - /tools/0/max_num_results: [10, 20]
      /tools/0/ranking_options/score_threshold: 0.1
      /max_output_tokens: 1200
```

### MCP with a fixed tool allowlist

The endpoint resolves MCP calls within the request. The allowlist exposes only the read-only `lookup_catalog` tool. The sweep evaluates output token limits of 500, 750, and 1000. The benchmark supplies reference answers for Unitxt answer correctness. [MCP tool filtering](https://developers.openai.com/api/docs/guides/tools-connectors-mcp#filtering-tools)

```yaml
endpoint_secret_name: search-endpoint
optimization_metric: unitxt:answer_correctness
endpoint_config:
  protocol: responses
  name: catalog_search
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
    - /max_output_tokens: {min: 500, max: 1000, step: 250}
```

### HTTP JSON endpoint with retrieved passages

The Connection points to an operation such as `https://rag.example.com/api/search`. The endpoint accepts a JSON question and returns a final answer and passages in its own format. AutoRAG replaces the `query` placeholder for each benchmark question and varies `top_k` and `alpha` together under `hybrid_search_params` while keeping the collection fixed.

```yaml
endpoint_secret_name: support-endpoint
optimization_metric: unitxt:faithfulness
endpoint_config:
  protocol: http_json
  name: support_search
  request:
    query: ""
    collection: support-docs
    hybrid_search_params:
      top_k: 5
      alpha: 0.5
  mapping:
    question: /query
    answer: /result/answer
    contexts:
      path: /result/passages
      text: /text
search_space_config:
  candidate_sets:
    - {}
    - /hybrid_search_params/top_k: 10
      /hybrid_search_params/alpha: 0.3
    - /hybrid_search_params/top_k: 20
      /hybrid_search_params/alpha: 0.7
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

## Pattern examples

Each `pattern.json` below represents the second candidate in its respective sweep. Both benchmarks include reference answers and omit document keys. The file search run supplies an evaluation LLM without an embedding model. The HTTP JSON run uses Unitxt alone. Each example lists every eligible metric and marks the selected objective. Durations and scores are illustrative.

### Responses file search

```json
{
  "name": "Pattern1",
  "template_id": "custom_rag",
  "iteration": 1,
  "max_combinations": 5,
  "duration_seconds": 48,
  "settings": {
    "request": {
      "model": "customer-rag",
      "max_output_tokens": 500,
      "tools": [
        {
          "type": "file_search",
          "vector_store_ids": [
            "warranty-documents"
          ],
          "max_num_results": 5,
          "ranking_options": {
            "score_threshold": 0.45
          }
        }
      ],
      "tool_choice": {
        "type": "file_search"
      },
      "include": [
        "file_search_call.results"
      ]
    }
  },
  "inference": {
    "runtime_spec": {
      "protocol": "responses",
      "name": "warranty_search",
      "connections": {
        "endpoint_secret_name": "search-endpoint"
      }
    }
  },
  "evaluation": {
    "metrics": [
      {
        "name": "faithfulness",
        "evaluator": "unitxt",
        "scores": { "mean": 0.8937, "ci_low": 0.8661, "ci_high": 0.9173 }
      },
      {
        "name": "answer_correctness",
        "evaluator": "unitxt",
        "scores": { "mean": 0.86, "ci_low": 0.829, "ci_high": 0.887 }
      },
      {
        "name": "faithfulness",
        "evaluator": "ragas",
        "scores": { "mean": 0.9063, "ci_low": 0.8806, "ci_high": 0.9292 },
        "optimization_metric": true
      },
      {
        "name": "context_precision",
        "evaluator": "ragas",
        "scores": { "mean": 0.84, "ci_low": 0.812, "ci_high": 0.867 }
      },
      {
        "name": "context_recall",
        "evaluator": "ragas",
        "scores": { "mean": 0.9, "ci_low": 0.873, "ci_high": 0.922 }
      },
      {
        "name": "overall_score",
        "evaluator": "custom",
        "scores": { "mean": 0.88, "ci_low": 0.859, "ci_high": 0.901 }
      }
    ]
  }
}
```

### HTTP JSON with mapped passages

```json
{
  "name": "Pattern2",
  "template_id": "custom_rag",
  "iteration": 1,
  "max_combinations": 3,
  "duration_seconds": 32,
  "settings": {
    "request": {
      "query": "",
      "collection": "support-docs",
      "hybrid_search_params": {
        "top_k": 10,
        "alpha": 0.3
      }
    }
  },
  "inference": {
    "runtime_spec": {
      "protocol": "http_json",
      "name": "support_search",
      "connections": {
        "endpoint_secret_name": "support-endpoint"
      },
      "mapping": {
        "question": "/query",
        "answer": "/result/answer",
        "contexts": {
          "path": "/result/passages",
          "text": "/text"
        }
      }
    }
  },
  "evaluation": {
    "metrics": [
      {
        "name": "faithfulness",
        "evaluator": "unitxt",
        "scores": { "mean": 0.8842, "ci_low": 0.8521, "ci_high": 0.9123 },
        "optimization_metric": true
      },
      {
        "name": "answer_correctness",
        "evaluator": "unitxt",
        "scores": { "mean": 0.8558, "ci_low": 0.825, "ci_high": 0.883 }
      },
      {
        "name": "overall_score",
        "evaluator": "custom",
        "scores": { "mean": 0.87, "ci_low": 0.844, "ci_high": 0.895 }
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
