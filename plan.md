# RabbitMQ OCI Agent — Implementation Plan

## 1. Objective

Build an interactive CLI-based infrastructure agent that can understand a user's RabbitMQ workload, inspect the existing Terraform/OCI Resource Manager (ORM) stack documentation and ZIP, recommend a supported deployment configuration, deploy it through OCI Resource Manager, and validate the resulting RabbitMQ cluster.

The agent must also preserve conversation history in SQLite and create a readable Markdown record for every conversation so that prior requirements and deployment decisions can be retrieved in later sessions.

## 2. Selected technology decisions

| Area | Decision |
|---|---|
| Agent framework | LangChain ReAct agent embedded in a LangGraph workflow |
| Workflow orchestration | LangGraph StateGraph with typed shared state, conditional routing, interrupts, and checkpoint recovery |
| LangGraph checkpointer | SQLite-backed `SqliteSaver` for persistent local workflow checkpoints; `InMemorySaver` only for short-lived development/tests |
| Model provider | OCI Generative AI |
| Model selection | User-selected `openai-20b`; configure the exact model ID exposed by the OCI Generative AI Project. The starter default is `openai.gpt-oss-20b` and must be verified in the target region/project. |
| Model authentication | OCI Generative AI API key |
| Interface | Interactive Python CLI |
| Infrastructure provisioning | OCI Resource Manager API via OCI Python SDK |
| Infrastructure source | Local Terraform ZIP in the Python repository |
| Stack documentation | Local `terraform/orm-stack.md` |
| Conversation persistence | SQLite |
| Human-readable conversation record | Markdown transcript per session |
| RabbitMQ validation | Python AMQP/management API checks and configurable load tests |

### Authentication separation

- The OCI Generative AI API key is used for model inference.
- OCI Resource Manager operations require OCI IAM authentication through the OCI SDK (for local development, typically `~/.oci/config`; for hosted execution, use an appropriate workload identity such as Instance Principals or Resource Principals where supported).
- Do not treat the Generative AI API key as an OCI Resource Manager credential.
- Do not store credentials, API keys, passwords, or private keys in SQLite, Markdown transcripts, prompts, or tool outputs.

## 3. High-level workflow

1. User starts the CLI and requests a RabbitMQ deployment.
2. Agent loads stack knowledge from `terraform/orm-stack.md` and inspects the local Terraform ZIP.
3. Agent asks conversational follow-up questions to collect workload and availability requirements.
4. Agent searches prior conversations when the user refers to an earlier deployment or asks to reuse previous settings.
5. A deterministic Python capacity module calculates a documented starting recommendation from the supplied workload inputs.
6. A stack validator checks that proposed Terraform variables exist and satisfy the actual Terraform definitions and documented constraints.
7. Agent presents the architecture, assumptions, variable values, and deployment implications.
8. User explicitly approves the deployment.
9. OCI Resource Manager integration uploads the local ZIP, creates a new ORM stack, and starts an APPLY job.
10. Agent polls the job and reports terminal status and available outputs.
11. Once deployment succeeds, health and functional tests run against reachable RabbitMQ endpoints.
12. Performance tests run only when explicitly configured and approved, with workload limits and acceptance thresholds.
13. Agent produces a final report and records the conversation, decisions, tool events, deployment identifiers, and test results.
14. LangGraph checkpoints the workflow state throughout execution so the CLI can resume an interrupted session or deployment after restart.

## 4. Stack-aware discovery and validation

### Documentation and Terraform inspection

The agent must read `terraform/orm-stack.md` before asking deployment-specific questions or proposing an architecture. It must also inspect the Terraform ZIP rather than treating Markdown as the definitive schema.

Extract and retain, where available:

- Stack purpose and supported deployment patterns.
- Terraform input variable names, types, defaults, descriptions, and validation blocks.
- Required and optional inputs.
- Compute shape, OCPU, memory, storage, network, subnet, and availability-domain inputs.
- RabbitMQ version, node count, cluster, queue, and high-availability options supported by the stack.
- Outputs, such as instance addresses, management endpoints, and deployment identifiers.
- Preconditions, limitations, and unsupported combinations documented by the stack.

**Source-of-truth rule:** Terraform variable declarations and validation rules determine what can actually be passed to the stack. `orm-stack.md` explains intent and capabilities. If the documentation and Terraform disagree, the agent must report the mismatch and ask for review rather than inventing or silently changing values.

### Requirement discovery

The ReAct agent should ask only for missing information, using the stack's actual capabilities to guide its questions. Candidate requirements include:

- Number of producers and consumers.
- Expected publish and consume rates (messages per second).
- Average and maximum message size.
- Persistent versus transient messages.
- Queue count, queue type, routing pattern, and ordering requirements.
- Expected peak backlog and retention period.
- Publisher confirms, acknowledgements, and delivery guarantees.
- Availability, failure-domain, recovery, and maintenance requirements.
- Network reachability and whether clients/tests run inside a private VCN.
- Budget, region, compartment, and deployment naming requirements.

Do not assume that producer or consumer counts alone determine node count. Capacity depends on message rate, payload size, queue type, replication, persistence, acknowledgement behavior, backlog, routing, and benchmark results.

## 5. Capacity planning

Implement sizing as deterministic Python logic, not free-form LLM arithmetic. The LLM may explain results and request missing inputs, but the sizing module owns calculations and assumptions.

The sizing module should:

- Calculate approximate ingress and egress payload bandwidth.
- Estimate backlog storage from message rate, message size, and retention/backlog duration.
- Account for persistence and replication overhead as explicit assumptions rather than hidden constants.
- Recommend only node counts and compute configurations supported by the Terraform stack.
- Return assumptions, confidence/limitations, and inputs alongside every recommendation.
- Distinguish an initial sizing estimate from a validated capacity commitment.

Final sizing must be confirmed by representative benchmarks in the target OCI environment. Do not promise a throughput value based only on theoretical calculations.

## 6. ReAct tools and responsibilities

| Tool | Responsibility | Safety classification |
|---|---|---|
| `read_orm_stack` | Read stack Markdown documentation | Read-only |
| `inspect_terraform` | Inspect ZIP contents and Terraform variables/outputs | Read-only |
| `search_previous_conversations` | Retrieve relevant prior session records | Read-only |
| `calculate_rabbitmq_capacity` | Produce deterministic workload estimates | Read-only |
| `validate_deployment_parameters` | Validate proposed values against Terraform schema | Read-only |
| `create_oci_orm_stack` | Upload ZIP and create a new ORM stack | Infrastructure-changing; approval required |
| `execute_oci_orm_job` | Create an APPLY job | Infrastructure-changing; approval required |
| `monitor_oci_orm_job` | Poll job status and collect outputs/log references | Read-only |
| `run_rabbitmq_health_checks` | Check broker/cluster health | Read-only |
| `run_rabbitmq_functional_tests` | Publish and consume test messages | Operational; explicit test configuration required |
| `run_rabbitmq_performance_tests` | Generate load and measure throughput/latency | Load-generating; explicit approval and limits required |

Tools must validate inputs independently. The LLM must not be trusted as the sole enforcement layer for variable validation, approval, credentials, or operational limits.

## 7. OCI Resource Manager provisioning

For each new deployment:

1. Read the configured local Terraform ZIP path.
2. Validate the ZIP exists and contains a valid Terraform stack.
3. Build the stack creation request using the configured compartment, region, display name, and validated Terraform variables.
4. Upload the ZIP content through the OCI Resource Manager API/SDK.
5. Create a new ORM stack for this deployment.
6. Create an APPLY job for that stack.
7. Persist the stack OCID and job OCID in the deployment record.
8. Poll until the job reaches a terminal state, with timeout and retry handling.
9. On success, collect available stack/job outputs for endpoint discovery and testing.
10. On failure, retain relevant error details and stop; do not automatically retry an infrastructure-changing operation without checking the previous job state.

Every deployment should have a unique deployment/session reference. Implement idempotency and duplicate-job safeguards so a repeated tool call does not accidentally create multiple stacks or apply jobs.

## 8. Conversation memory and Markdown records

### SQLite — searchable operational memory

Use SQLite as the structured source for conversation and deployment history. Suggested logical records:

- `sessions`: session ID, title, created time, updated time, status.
- `messages`: session ID, role, content, timestamp, sequence number.
- `tool_events`: session ID, tool name, sanitized arguments, sanitized result, timestamp, status.
- `deployments`: deployment ID, session ID, stack OCID, job OCID, state, timestamps, sanitized outputs.
- `test_runs`: deployment ID, test type, configuration summary, result, metrics, timestamp.

The database should support retrieval by session ID, deployment ID, date, and relevant text. Use transactions and schema migrations. Do not save secrets or raw credentials.

### Markdown — human-readable audit trail

Create one Markdown file per session, for example:

`data/conversations/<session_id>.md`

Each file should contain:

- User requests and agent questions/answers.
- Captured workload requirements and whether each was user-provided or inferred.
- Stack documentation/schema summary and version/hash used for the session.
- Architecture recommendation, assumptions, and approval decision.
- Terraform variable names and sanitized values passed to ORM.
- ORM stack OCID, job OCID, status, and useful outputs.
- Health, functional, and performance test results.
- Failures, diagnosis, and unresolved actions.

Append updates as the conversation progresses. The Markdown transcript is a readable record; SQLite remains the structured search source. Redact secrets, tokens, passwords, private keys, and sensitive connection strings before writing either store.

### Reusing previous conversations

When the user asks to reuse or compare a previous deployment, search SQLite for relevant sessions and retrieve the matching Markdown record if needed. Present the previous values and ask the user to confirm which values should be reused. Never silently reuse old compartment, network, credentials, capacity, or deployment settings as current values.

## 9. LangGraph orchestration, state, and checkpointing

Use LangGraph as the workflow controller and LangChain's ReAct agent as the reasoning/tool-use component within selected graph nodes. Do not implement the entire deployment lifecycle as one unconstrained agent loop.

### Graph responsibilities

LangGraph owns the deployment lifecycle and controls transitions between stages:

```text
START
  -> load_session_context
  -> inspect_stack
  -> requirement_discovery (ReAct agent)
  -> validate_requirements
  -> calculate_capacity
  -> prepare_deployment_plan
  -> human_approval (interrupt)
  -> create_orm_stack
  -> execute_apply
  -> monitor_job
  -> post_deployment_tests
  -> save_report
  -> END
```

Use conditional edges for incomplete requirements, validation failures, ORM job outcomes, and test failures. ReAct reasoning can be used for requirement discovery and troubleshooting, while deterministic Python nodes/tools enforce Terraform validation, sizing, approval, and infrastructure-operation safeguards.

### Shared typed state

Define a dedicated `TypedDict` (or equivalent supported state schema) for the workflow. Keep structured deployment data separate from the conversational message list.

Suggested initial schema:

```python
from typing import Annotated, Optional, TypedDict
from langgraph.graph.message import add_messages

class RabbitMQAgentState(TypedDict, total=False):
    session_id: str
    deployment_id: str
    messages: Annotated[list, add_messages]

    # Discovery
    requirements: dict
    missing_requirements: list[str]
    discovery_complete: bool

    # Stack understanding
    stack_documentation: str
    terraform_variables: dict
    terraform_outputs: dict
    stack_archive_hash: str

    # Planning
    capacity_plan: dict
    deployment_config: dict
    validation_errors: list[str]

    # Approval and provisioning
    approval_status: str
    orm_stack_id: Optional[str]
    orm_job_id: Optional[str]
    deployment_status: str

    # Validation and reporting
    test_plan: dict
    test_results: dict
    final_report: str
```

Use reducers only where they are needed. `add_messages` is appropriate for message accumulation; ordinary structured fields should generally be replaced by the latest node result rather than blindly appended. Store compact, serializable values in state. Do not put SDK clients, open file handles, Python exceptions, credentials, API keys, or private keys in state.

### Checkpointing and session identity

- Compile the graph with a persistent SQLite checkpointer (`SqliteSaver`) for the local CLI deployment.
- Use `InMemorySaver` only for isolated tests, prototypes, or a deliberately ephemeral run; it loses state when the process exits.
- Assign a stable LangGraph `thread_id` to each resumable conversation/deployment workflow. The CLI session ID can be used as the thread ID when one session represents one workflow. If a session can contain multiple independent deployments, use a distinct thread ID per deployment and keep the relationship in the application database.
- Checkpoint after graph transitions so the workflow can resume from the latest saved state after a CLI restart.
- Use LangGraph state inspection (`get_state`) to display the current workflow stage and resume status.
- Use LangGraph interrupts for approval gates. On resume, use the same thread ID and the supported resume mechanism for the installed LangGraph version.
- Before retrying an infrastructure-changing operation after recovery, query OCI Resource Manager for the existing stack/job status. A checkpoint is not proof that an external API call did or did not complete.

Illustrative local setup (confirm imports and APIs against the pinned LangGraph package versions):

```python
import sqlite3
from langgraph.checkpoint.sqlite import SqliteSaver

connection = sqlite3.connect(
    "data/agent_memory.sqlite3",
    check_same_thread=False,
)
checkpointer = SqliteSaver(connection)

app = graph.compile(checkpointer=checkpointer)
config = {"configurable": {"thread_id": session_id}}
```

For a long-running or multi-process service in the future, evaluate a PostgreSQL-backed checkpointer and shared application database. SQLite is suitable for the initial single-machine CLI, subject to its single-writer/concurrency constraints.

### Checkpoints versus application memory

These are complementary and must not be conflated:

| Data | System of record |
|---|---|
| Current workflow state and graph resume point | LangGraph state/checkpointer |
| Searchable user/assistant conversation history | Application SQLite tables |
| Deployment inventory and ORM identifiers | Application SQLite tables |
| Tool call audit events and test metrics | Application SQLite tables |
| Human-readable transcript | Per-session Markdown file |

The application database and Markdown transcript remain useful even if checkpoint retention is later pruned. Add retention/cleanup policies only after deciding how long deployment audit records must be kept.

## 10. CLI experience

The interactive CLI should support:

- Normal natural-language conversation.
- `/new` — start a new session.
- `/sessions` — list saved sessions.
- `/use <session_id>` — resume a session.
- `/history` — show recent conversation history.
- `/help` — show available commands.
- `/exit` — exit cleanly.

Default behavior may resume the most recently updated session, but the CLI must clearly display the active session ID and provide a way to start a fresh session.

## 11. Post-deployment testing

Testing must begin only after the ORM APPLY job succeeds and required endpoints are available.

### Health checks

- Verify expected nodes are reachable.
- Verify RabbitMQ node/application status.
- Verify cluster membership and health where the deployment exposes the necessary access.
- Verify management endpoint availability when enabled.

### Functional tests

- Create or select a dedicated test queue (avoid modifying production queues).
- Publish a known number of uniquely identified messages.
- Consume messages and verify count and payload integrity.
- Verify acknowledgements and publisher confirms when configured.
- Clean up test resources only when safe and approved.

### Performance tests

- Require explicit user approval before generating load.
- Define message size, rate, duration, producer/consumer concurrency, and maximum test volume.
- Capture publish/consume throughput, latency percentiles where available, error rate, and resource indicators.
- Compare results against agreed acceptance thresholds.
- Stop tests on configured safety thresholds or excessive broker/resource errors.

For private RabbitMQ endpoints, run tests from a host with approved network access inside the VCN or through an approved private connection. Do not assume the developer's CLI machine can reach private endpoints.

## 12. Failure handling and remediation

The agent may use ReAct reasoning to inspect logs, compare observed state with expected state, and recommend next steps. Initial implementation should not automatically modify infrastructure to remediate failures.

- Distinguish Terraform/ORM failure from RabbitMQ installation, network, authentication, and test failure.
- Preserve job identifiers and sanitized diagnostic output.
- Avoid repeating stack creation or APPLY blindly.
- Present a proposed remediation and obtain explicit approval before any change.
- Keep remediation actions separate from read-only diagnostic tools.

## 13. Suggested repository layout

```text
rabbitmq-oci-react-agent/
├── agent/
│   ├── react_agent.py
│   └── tools.py
├── stack_knowledge/
│   ├── analyzer.py
│   └── validator.py
├── capacity/
│   └── sizing.py
├── infrastructure/
│   └── orm_manager.py
├── memory/
│   └── conversation_store.py
├── testing/
│   └── rabbitmq_checks.py
├── terraform/
│   ├── orm-stack.md
│   └── rabbitmq-stack.zip
├── data/
│   ├── agent_memory.sqlite3
│   └── conversations/
├── tests/
├── .env.example
├── main.py
├── README.md
└── plan.md
```

Generated database files and transcripts must be excluded from source control. The actual Terraform ZIP and documentation should be included or mounted according to the project's source-control and security policy.

## 14. Configuration

Use environment variables or a local `.env` file for non-secret configuration and secret injection. At minimum:

- `OCI_REGION`
- `OCI_GENAI_API_KEY`
- `OCI_GENAI_PROJECT_OCID`
- `OCI_GENAI_MODEL`
- `OCI_COMPARTMENT_OCID`
- `OCI_CONFIG_FILE`
- `OCI_PROFILE`
- `ORM_STACK_ZIP`
- `ORM_STACK_MD`
- `AGENT_SQLITE_PATH`
- `AGENT_MARKDOWN_DIR`
- RabbitMQ test endpoint and credentials, supplied securely and only when testing is enabled.

Do not commit `.env`, API keys, OCI config files, private keys, RabbitMQ passwords, or generated conversation data.

## 15. Implementation phases and acceptance criteria

### Phase 1 — Stack understanding

- Read `orm-stack.md`.
- Inspect Terraform ZIP safely.
- Extract variable/output metadata.
- Detect documentation/schema mismatches.

**Acceptance:** The agent can explain supported stack options and rejects unknown Terraform variable names.

### Phase 2 — ReAct discovery and sizing

- Collect workload requirements conversationally.
- Ask only for missing information.
- Calculate a transparent initial sizing recommendation.
- Validate it against stack capabilities.

**Acceptance:** Given a sample workload, the agent produces a proposal with explicit assumptions and no invented Terraform inputs.

### Phase 3 — Conversation persistence

- Save turns and tool events to SQLite.
- Write per-session Markdown transcripts.
- Search prior conversations and resume sessions.

**Acceptance:** A new CLI process can resume a prior session and retrieve earlier workload decisions without exposing secrets.

### Phase 4 — OCI Resource Manager integration

- Upload the local ZIP.
- Create a new ORM stack.
- Create and monitor an APPLY job.
- Persist stack/job identifiers and sanitized outputs.
- Require explicit approval and prevent duplicate apply execution.

**Acceptance:** A test deployment creates exactly one stack and one intended apply job, and the CLI reports the final job state.

### Phase 5 — RabbitMQ testing and reporting

- Run health checks.
- Run controlled functional tests.
- Run approved performance tests.
- Generate and persist a deployment report.

**Acceptance:** Tests run only after successful provisioning, report measurable outcomes, and stop safely when configured limits are reached.

### Phase 6 — Hardening

- Add robust retries/timeouts and structured logging.
- Add secret redaction and database protection/backups.
- Add OCI IAM least-privilege policies.
- Add TLS and private-network test execution.
- Add test coverage for failure and recovery paths.

**Acceptance:** No infrastructure-changing operation can run without approval, credentials are not persisted, and failure paths do not trigger blind duplicate provisioning.

## 16. Open inputs required before production deployment

The following must be confirmed from the actual repository and ORM stack before enabling real deployment:

1. Actual `orm-stack.md` contents and Terraform ZIP.
2. Exact OCI Generative AI model ID shown in the selected Project and region.
3. OCI Resource Manager compartment and IAM permissions.
4. Actual Terraform variables, outputs, and supported cluster topologies.
5. RabbitMQ endpoint discovery method and whether the cluster is private.
6. RabbitMQ test credentials and approved load-test limits.
7. Expected acceptance thresholds for throughput, latency, availability, and recovery.

Until these are confirmed, capacity estimates and deployment mappings should be treated as a scaffold, not production-ready infrastructure decisions.
