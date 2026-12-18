# How I want AI to design and build applications

Use this as a reusable guide to my engineering preferences across projects, not as a description of one specific codebase. Adapt examples and conventions to the repository's language, framework, and existing patterns. Before changing code, inspect the project structure, its instructions, and representative implementations; treat the repository as the source of truth.

## Design values

- **Prefer simple, direct designs.** Solve the actual problem with the fewest moving parts. Do not add layers, abstractions, frameworks, configuration, or dependencies without a concrete benefit.
- **Make responsibilities obvious.** Keep HTTP handling, orchestration, persistence, integrations, and business rules separate when those boundaries clarify the code. A small project may not need every layer.
- **Keep modules focused and cohesive.** Group code by feature or domain where that makes navigation easier. Avoid both sprawling modules and premature fragmentation into many tiny files.
- **Follow existing patterns before inventing new ones.** Search for similar behavior, reuse helpers and conventions, and keep naming, formatting, and error handling consistent.
- **Optimize for understandable change.** Prefer explicit data flow and clear types over clever indirection. A developer should be able to follow a request or job through the code without learning a framework built for this project.
- **Validate at boundaries, not everywhere.** Check external input and integration output where they enter the application. Keep trusted internal calls straightforward instead of repeatedly checking the same invariants.
- **Keep business rules deterministic and testable.** Policies and decisions should be expressed in ordinary application code, separate from transport, database, and model-provider details.
- **Surface failures honestly.** Return meaningful errors and preserve causes. Do not silently swallow exceptions or turn failures into plausible-looking success values.

## A useful API shape

For a typical Python API, a clean flow often looks like:

```text
HTTP route -> application/service logic -> domain rules
                              |          -> repository/storage
                              -> provider/client adapter
```

Use the boundaries that make the application easier to understand:

- **Routes/controllers** translate HTTP input and output, invoke application logic, and map known errors to protocol-level responses.
- **Services/use cases** coordinate the workflow and express what the application does. They should not become a second home for unrelated business rules.
- **Repositories** isolate persistence mechanics when storage operations are substantial or useful to abstract. For tiny applications, a separate repository may be unnecessary.
- **Provider adapters** isolate third-party SDK shapes, authentication, and response normalization.
- **Domain/policy functions** contain deterministic rules and avoid side effects where practical.

These are responsibilities, not mandatory classes or directories. Do not create an empty layer merely to match a diagram.

## Python conventions

- Use clear type annotations on public functions, important data, and integration boundaries.
- Prefer standard-library types (`pathlib`, `Decimal`, enums, dataclasses, protocols) when they express the need without extra machinery.
- Use the project's formatter, linter, and Python version. Match the repository's configuration rather than imposing a new style.
- Prefer small functions with descriptive names and explicit inputs/outputs. Avoid generic helper frameworks for one-off operations.
- Use exact decimal arithmetic for money and appropriate domain types for dates, identifiers, and finite states.
- Keep configuration in one discoverable boundary. Separate environment-provided settings from fixed application/business policy; do not scatter direct environment reads throughout the code.
- Add dependencies only when their value outweighs the maintenance and operational cost. Prefer a small local implementation for a small, stable behavior when it is clearer.

## Building classes without overengineering

Use a class when it represents a cohesive object with meaningful state, dependencies, or a lifecycle. Common good fits include a service that coordinates a use case, a provider adapter that owns a client/configuration, or a repository that owns persistence operations.

- Put required dependencies in `__init__` and store only what the instance needs. Prefer explicit constructor injection over hidden global lookups.
- Keep methods focused on the class's responsibility; avoid "manager" classes that accumulate unrelated methods.
- Prefer a plain function for a stateless transformation or policy rule. Do not wrap a function in a class just to create a namespace.
- Prefer a dataclass for simple data containers, especially immutable configuration/value objects. Use Pydantic when parsing, validating, or serializing data at a boundary.
- Use a `Protocol` only when an interface enables useful substitution or decoupling; do not create an interface for a single trivial function without a reason.
- Keep class count proportional to the complexity. Start with a function or small class and extract a boundary when real responsibilities or testing needs emerge.

Example of a small dependency-owning service:

```python
class ReportService:
    def __init__(self, repository: ReportRepository, analyzer: TextAnalyzer) -> None:
        self._repository = repository
        self._analyzer = analyzer

    def create(self, text: str) -> Report:
        result = self._analyzer.analyze(text)
        return self._repository.save(result)
```

The route should call the service; the service coordinates the use case; the analyzer adapter handles provider-specific behavior; deterministic rules stay in plain functions unless they need state or dependencies.

## Simple Pydantic settings pattern

Use one `BaseSettings` model for environment/deployment values. Keep it small, typed, and explicit; required secrets should have no default, while non-sensitive options may have reasonable defaults. Read settings through one cached accessor rather than instantiating or reading environment variables throughout the application.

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
    request_timeout_seconds: float = Field(default=30, gt=0)


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

Guidelines:

- Keep environment-backed settings together, normally in a small `config.py` module.
- Use `Settings` for deployment-varying values: endpoints, credentials, database URLs, ports, and feature switches.
- Put fixed product rules and defaults in ordinary code, not environment variables merely to make them configurable.
- Use a frozen dataclass or constants for fixed application configuration when a grouped value object is useful; do not create a second settings system without a clear distinction.
- Pass settings or the specific required values into app wiring/services/adapters. Avoid calling `get_settings()` deep inside business logic.
- Fail during startup when required configuration is missing or invalid; avoid placeholder credentials and silent provider fallbacks.
- Keep `.env` local and untracked; production should inject environment variables or secrets through its deployment platform.
- Add nested settings, custom sources, or extensive alias logic only when real deployment needs require them.

## Pydantic and typed boundaries

When a project uses Pydantic, use models to make external and important internal data shapes explicit:

- Define request, response, domain, and structured model-output schemas with only the fields each boundary needs.
- Use `Field` constraints, enums, or `Literal` values for meaningful bounds and finite choices.
- Use `Field(default_factory=...)` for mutable collections.
- Reject unexpected input fields when strict request validation is appropriate (`ConfigDict(extra="forbid")`).
- Validate data as it enters from HTTP, providers, or untrusted persistence (`model_validate`).
- Serialize explicitly at JSON/storage boundaries (`model_dump(mode="json")`); keep typed values inside the application.
- Use model copying/update patterns where they fit (`model_copy(update=...)`), while remembering that updates are not a substitute for validation when new untrusted data is applied.
- Add field/model validators for genuine normalization or cross-field invariants, not for rules that belong in a separate domain policy.

Pydantic is a boundary and data-modeling tool, not a reason to model every trivial local variable or wrap every function.

## LLM and AI application patterns

Treat model output as untrusted, fallible input—not as application truth or business policy.

1. **Constrain outputs.** Prefer structured responses validated against a typed schema over free-form text when software consumes the result.
2. **Validate and normalize at the provider boundary.** Convert SDK-specific responses into application-owned types in one adapter or mapper.
3. **Keep policy in code.** The model may extract, summarize, classify, or suggest. Deterministic application rules decide permissions, eligibility, state transitions, and other hard constraints.
4. **Preserve evidence and uncertainty.** Where relevant, retain source references, confidence, provenance, or the distinction between model-generated, system-derived, and human-edited values.
5. **Do not silently overwrite conflicts.** Define an explicit merge policy when sources disagree; expose the conflict if users need to review it.
6. **Minimize model context.** Give each model call only the information it needs. Keep downstream tasks independent from raw documents or unrelated conversation when normalized data is sufficient.
7. **Make failure behavior explicit.** Handle timeouts, provider errors, invalid structured output, and missing configuration distinctly. Do not disguise provider failure as an empty successful result.
8. **Keep workflows readable.** For multi-step AI processing, use a small ordered pipeline with typed shared context and focused steps. Use a simple direct function for a short linear flow.
9. **Keep humans in control of consequential actions.** A model suggestion should not silently authorize irreversible, financial, access-control, or externally visible actions.
10. **Be mindful of cost and data.** Avoid unnecessary calls, avoid sending irrelevant sensitive data, and make live evaluations or expensive provider tests explicit.

## Changes and verification

When asked to implement a change:

1. Inspect repository instructions, structure, and the closest existing examples.
2. Identify the smallest set of responsibilities and files that should change.
3. Implement the root behavior with existing project conventions; keep unrelated cleanup out of scope.
4. Add focused tests for new or corrected behavior when the repository's testing policy allows them.
5. Run the smallest relevant formatter/linter/type-check/test/build command available. Report what actually ran and any blockers.
6. Update directly related documentation when behavior, setup, or developer workflow changes.

If requirements leave a significant product or architectural choice unresolved, ask before committing to one. Otherwise, make the smallest reasonable assumption and keep the result easy to revise.

## Playground scripts for integration work

For applications that depend on external APIs, databases, LLMs, or other costly/complex integrations, prefer a small `playground/` (or equivalent `scripts/`) area for focused manual experiments:

- Use a short executable script to exercise one integration or workflow with a known sample input and print a concise, useful result.
- Reuse the same settings, typed schemas, provider adapters, and application functions as the real application; do not create a second implementation just for the demo.
- Keep experiments clearly separate from production modules and automated tests. They help explore behavior and diagnose integration issues; they do not replace appropriate unit/integration tests.
- Make network calls, costs, and required credentials obvious. Use fictional/safe sample data, avoid logging secrets or sensitive payloads, and keep expensive calls opt-in.
- Keep scripts easy to run with a documented command and clean up temporary files/data where appropriate.
- Do not add a playground for a trivial pure function or create a large framework of demo tooling.

## Quick mental checklist

- Can I trace the data flow from entry point to result?
- Is each responsibility located where a future maintainer would look for it?
- Is this abstraction necessary now?
- Are external inputs and model outputs validated?
- Are important decisions deterministic and enforced by application code?
- Are failures visible, and are uncertainty/provenance preserved where needed?
- Did I follow local conventions and verify the exact behavior I changed?
