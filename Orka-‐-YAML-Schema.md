## Top-Level Fields
| Field         | Type   | Required | Description                      |
|---------------|--------|----------|----------------------------------|
| `meta`        | dict   | No       | Flow version, author, etc.       |
| `orchestrator`| dict   | Yes      | ID, mode                         |
| `agents`      | list   | Yes      | List of agent configs            |

## Agent Fields
| Field           | Type   | Required | Description                        |
|-----------------|--------|----------|------------------------------------|
| id              | string | yes      | Unique agent name                  |
| type            | string | yes      | One of: binary, classification...  |
| prompt          | string | yes      | LLM prompt                         |
| queue           | string | yes      | Redis stream name                  |
| options         | list   | depends  | For classification                 |
| routes          | dict   | router   | Routing targets                    |
| fallback        | list   | optional | Retry chain                        |
| timeout         | float  | optional | Maximum execution time in seconds (default: 30.0) |
| max_concurrency | int    | optional | Maximum parallel executions (default: 10) |

## Modern Agent Configuration Example

```yaml
- id: fact_checker
  type: binary
  prompt: Is the following statement factually correct?
  queue: orka:fact_check
  timeout: 45.0  # Longer timeout for complex fact checking
  max_concurrency: 5  # Limit parallel executions
```

## Legacy Agent Configuration Example

```yaml
- id: simple_classifier
  type: classification
  prompt: Classify this input
  options: [a, b, c]
  queue: orka:classify
```