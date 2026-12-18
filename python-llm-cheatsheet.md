# Reusable Python + LLM design cheatsheet

This is a portable reference for starting API and LLM-backed applications. Adapt it to the codebase instead of copying project-specific file names or adding layers mechanically. See [CLAUDE.md](../CLAUDE.md) for the broader design preferences.

## Start with the data flow

For a typical API-backed AI feature, trace:

```text
request -> validate -> application workflow -> provider / domain logic / storage -> response
```

Decide where each responsibility belongs before creating files:

| Responsibility | Common home (adapt to project scale) |
|---|---|
| HTTP paths, request parsing, response/status mapping | API routes or controllers |
| Workflow coordination | Service, use case, or a focused application function |
| Persistence queries and transactions | Repository or storage module |
| External SDK calls and response conversion | Provider/client adapter |
| Deterministic business rules | Domain or policy functions |
| Data contracts | Pydantic schemas/models |
| Multi-step processing | Ordered pipeline, only when it improves readability |

These are useful boundaries, not a required directory tree. Small applications can combine adjacent responsibilities when separation would add ceremony without clarity.

## Pydantic v2 essentials

### Typed schema with constraints

```python
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field


class AnalysisResult(BaseModel):
    category: Literal["one", "two", "unknown"]
    confidence: float = Field(ge=0, le=1)
    summary: str = Field(min_length=1, max_length=500)


class RequestData(BaseModel):
    model_config = ConfigDict(extra="forbid")

    text: str = Field(min_length=1)
    tags: list[str] = Field(default_factory=list)
```

Use the strict-input setting when silently ignoring unknown request fields could hide a client bug. Do not apply it indiscriminately to every model.

### Validate and serialize at boundaries

```python
result = AnalysisResult.model_validate(provider_payload)
json_data = result.model_dump(mode="json")
updated = result.model_copy(update={"category": "unknown"})
```

Validate provider and client data as it enters. Serialize to JSON-compatible values only at a JSON/database boundary. `model_copy(update=...)` is useful for trusted updates; validate again if the update contains untrusted values.

### Preserve useful evidence

For extraction or decision support, model the normalized value together with context that matters downstream:

```python
from decimal import Decimal

from pydantic import BaseModel, Field


class ExtractedAmount(BaseModel):
    value: Decimal | None = None
    currency: str | None = None
    source_text: str | None = None
    confidence: float | None = Field(default=None, ge=0, le=1)
```

Do not carry evidence fields without a use case, but do not discard provenance or uncertainty if users or later rules need them.

## Classes: when and how

Use a class when it owns meaningful state/dependencies or represents a clear boundary. Keep construction explicit and methods cohesive:

```python
class AnalysisService:
    def __init__(self, repository: AnalysisRepository, analyzer: Analyzer) -> None:
        self._repository = repository
        self._analyzer = analyzer

    def analyze_and_save(self, text: str) -> Analysis:
        result = self._analyzer.analyze(text)
        return self._repository.save(result)
```

The service coordinates; the repository persists; the analyzer adapter calls the provider. Prefer:

- A **function** for stateless mapping, formatting, or deterministic policy.
- A **dataclass** for a simple data/value object or fixed configuration.
- A **Pydantic model** for data that needs validation, parsing, or serialization.
- A **class** for a dependency-owning service, provider adapter, or repository with cohesive behavior.
- A **Protocol** when substituting implementations is useful, not just to formalize every class.

Avoid one-method wrapper classes, global service locators, giant `Manager` objects, and adding classes purely for future flexibility.

## Minimal Pydantic Settings

Centralize environment-backed configuration in one module. Required secrets have no default; ordinary options can have safe defaults. Cache one settings instance and pass it to the application wiring or components that need it.

```python
from functools import lru_cache

from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        extra="ignore",
    )

    database_url: str = "sqlite:///./data/app.db"
    llm_api_key: str = Field(min_length=1)
    llm_model: str = "example-model"
    timeout_seconds: float = Field(default=30, gt=0)


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

Pydantic Settings reads matching environment variables (for example `LLM_API_KEY`) and can read a local `.env` file. Validate required configuration at startup; never commit `.env` or use fake credentials as fallbacks. Keep fixed business policy in code or an immutable dataclass, not in environment variables unless operators genuinely need to change it. Pass settings/dependencies into components instead of having every class fetch global settings itself.

## LLM integration checklist

- Define the output contract before writing the prompt; use structured output and validate it.
- Put provider SDK and authentication details behind a small adapter.
- Normalize provider responses into application-owned Pydantic types immediately.
- Keep prompts/instructions focused; send only relevant context and data.
- Treat output as a suggestion or observation. Enforce eligibility, permissions, policy, and allowed options in application code.
- Decide what happens when the output is missing, invalid, uncertain, or conflicts with another source.
- Record provenance/confidence where it changes user decisions or system behavior.
- Handle timeouts, rate limits, provider errors, and malformed responses explicitly.
- Consider request cost and data sensitivity before adding calls or evaluations.

## Composing a multi-step workflow

For a genuinely multi-stage task, use a small sequence of focused steps with typed shared state:

```python
from collections.abc import Sequence
from typing import Protocol

from pydantic import BaseModel


class WorkflowContext(BaseModel):
    input_text: str
    normalized_text: str | None = None
    result: AnalysisResult | None = None


class Step(Protocol):
    def run(self, context: WorkflowContext) -> WorkflowContext: ...


def run_steps(context: WorkflowContext, steps: Sequence[Step]) -> WorkflowContext:
    for step in steps:
        context = step.run(context)
    return context
```

Keep assembly in one discoverable place and each step responsible for one transformation. For a short linear operation, a normal function is simpler than a pipeline abstraction.

## API habits

- Keep handlers focused on transport: parse validated input, invoke application logic, shape the response.
- Map known application errors to meaningful HTTP status codes at the API boundary.
- Use dependency injection for resources that need lifecycle or substitution (for example a database session or provider client), not as ceremony for every function.
- Keep synchronous handlers for synchronous blocking dependencies, or use async consistently with truly asynchronous clients.
- Validate file size/type and other resource limits before expensive provider calls.
- Keep API contracts distinct from database table models when their lifecycles or fields differ.

## Python habits

- Type public functions and important boundaries.
- Prefer standard-library types and simple functions before adding packages or abstractions.
- Use `Decimal` for financial amounts; use `date`/`datetime` for parsed dates and times.
- Centralize environment-backed settings; keep fixed application policy separate from deployment configuration.
- Keep deterministic rules side-effect free where practical.
- Let exceptions retain useful context. Catch errors where the application can add context, recover intentionally, or translate to a public response.
- Match the repository's formatter, linter, and test policy.

## Before calling it done

1. Follow existing instructions and nearby patterns.
2. Verify invalid input and provider failure do not produce success-shaped results.
3. Check that deterministic rules still own hard decisions.
4. Run the smallest relevant lint, type-check, tests, or build.
5. Confirm the result is concise and no extra layer, dependency, or configuration was added without need.

## Playground for integration experiments

When a feature depends on a provider or another external system, a focused script under `playground/` (or the repository's existing `scripts/` convention) can make development much faster:

```text
playground/
  check_provider_connection.py
  try_structured_output.py
  run_sample_workflow.py
```

- Keep each script narrow: one question, known sample input, clear output.
- Call the same application service/adapter and use the same Pydantic output schema as production.
- Make credentials and network usage explicit; use safe fictional data, avoid printing secrets, and make paid calls opt-in.
- Document the exact command and expected result near the script or in the project guide.
- Use playground scripts for quick manual exploration and debugging, not as a substitute for automated tests or the full application flow.
- Skip this scaffolding when a direct function call or an existing test is already simpler.
