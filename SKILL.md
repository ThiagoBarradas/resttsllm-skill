---
name: resttsllm
description: Generate reusable REST API integration tests from an OpenAPI Specification (OAS) using the RestTSLLM approach — a decomposed, few-shot prompt pipeline that first derives test scenarios in TSL (Test Specification Language) via the Category-Partition method, then converts them into executable integration tests (xUnit/.NET by default), segmented by endpoint group. Use when the user provides an OpenAPI/Swagger spec and wants integration tests generated, or explicitly asks to apply/run RestTSLLM.
---

# RestTSLLM — REST API Integration Test Generation

RestTSLLM turns an **OpenAPI Specification (OAS)** into **executable, reusable integration tests** in two reasoning steps, using only prompt engineering (no fine-tuning):

```
OAS  ──(Step A: OAS → TSL)──►  TSL scenarios  ──(Step B: TSL → tests, per group)──►  executable integration tests
```

The intermediate **TSL** layer separates *what to test* (business scenarios) from *how to test it* (code), which reduces hallucination, makes the scenarios reviewable before any code is produced, and keeps the approach language-agnostic.

> Default target stack: **.NET / xUnit (C#)**. To target another stack (Java REST Assured + JUnit, Python PyTest, etc.), see **Adapting to another stack** below — only the Step B example changes.

---

## When to use
- The user gives an OpenAPI/Swagger document (JSON or YAML) and wants integration tests.
- The user says "apply RestTSLLM", "generate TSL", or "generate integration tests from this spec".
- The user wants to bootstrap an integration-test suite for a REST API that has none.

## Inputs you need
1. The **target OAS** (paths, schemas, constraints, auth, examples).
2. The **project namespace** for the tests (e.g., `MyApi.IntegrationTests`). Ask if not provided.
3. (Optional) The **target stack** if not .NET/xUnit.

---

## Stage I — Behavior (adopt this persona for the whole task)

> You are a highly experienced systems analyst with in-depth knowledge of software development in .NET and integration testing with xUnit. You know how to extract rules to create good tests from OpenAPI specifications and convert them to TSL (Test Specification Language) using the Category-Partition method. You consider high coverage important, as well as the application of bounds and equivalence-class testing. You develop integration tests using the AAA standard (Arrange, Act, Assert). You only respond with code or files, without comments or additional prose that would hinder automating the conversion of the response into functional code.

(When targeting another stack, replace ".NET / xUnit" with the chosen language/framework.)

## Stage II — Examples (few-shot grounding)
Before acting, internalize the two conversion patterns from the reference files:
- **`references/tsl-format.md`** — the TSL schema + a worked OAS→TSL example.
- **`references/xunit-example.md`** — a worked TSL→xUnit(.NET) example.

These define the exact output shape expected in Stage III.

## Stage III — Action (produce the artifacts)

### Step A — OAS → TSL
From the target OAS, produce a **TSL document in YAML** that covers **as many scenarios as possible to maximize coverage**, derived with the Category-Partition method:
- For every endpoint, enumerate categories (parameters, body fields, auth state, preconditions) and partition each into choices (valid / boundary / invalid / missing).
- Include **happy paths, edge cases, and validation/failure cases** (e.g., 200/201, 400, 401, 404 as applicable).
- Tag every test case with a `group` (use the OAS tags / resource grouping). The `group` is what enables segmentation in Step B.
- Generate **all** cases; do not ask the user to add anything; do not omit scenarios.

TSL schema (per case): `id`, `group`, `name`, `description`, `endpoint`, `method`, optional `preconditions[]`, optional `request_body`, `expected_response` (`status_code`, optional `body` assertions). Full schema and example in `references/tsl-format.md`.

### Step B — TSL → integration tests (loop, one endpoint group at a time)
Generate executable integration tests **one `group` at a time** (this preserves completeness and avoids truncated output on long suites):
1. Pick the next `group` in the TSL.
2. Generate xUnit tests for **all** scenarios in that group, in the `<project_name>.IntegrationTests` namespace.
3. Repeat for every remaining group until the whole TSL is covered.

---

## Hard constraints (from the original RestTSLLM prompts — always enforce)
- **Code/files only.** No explanatory prose around the generated code.
- **One test per TSL case**, named `TC<id>_<Scenario_Name>` (e.g., `TC001_Create_User_When_Valid_Data_Returns_OK`), following **AAA** (Arrange / Act / Assert).
- **Never reuse elements across tests.** Each test creates its own fresh data (e.g., a new unique nickname/email per test). Prefer a helper that generates unique values.
- **Never assume an `id` exists** and never ask the user to provide one. Each test must **create the resources it needs by calling the API** (e.g., POST before DELETE/GET). This is mandatory.
- **Efficient boundary testing.** For a field accepting, say, 10–30 chars, test at least: `null`, empty `""`, and lengths `9, 10, 30, 31`. Apply the analogous boundary/equivalence logic to other constrained fields.
- **Cover all scenarios** present in the TSL — omit none.
- Handle **authentication** in the Arrange phase when the endpoint requires it (acquire token via the API).

## Output format
- **Step A:** a single YAML block with `test_cases:` (the TSL).
- **Step B:** C# files (xUnit) using `WebApplicationFactory<Program>` + `IClassFixture`, an `HttpClient`, and reusable private helper methods for resource creation/auth. One test class per endpoint group is a good default. See `references/xunit-example.md`.

---

## Adapting to another stack
The OAS→TSL step (Step A) and the persona are **language-independent** and reused unchanged. To target another stack, replace only the **Step B example** (`references/xunit-example.md`) with an equivalent worked example in the target framework:
- **Java:** REST Assured + JUnit.
- **Python:** PyTest (+ requests/httpx).
This language-independence of the TSL stage was confirmed empirically by the RestTSLLM extension work.

## Practical guidance
- If the OAS is large (≳1,000–1,300 lines), the by-`group` segmentation in Step B is essential to avoid incomplete output.
- After generation, run the suite against a live/test instance and apply **targeted re-prompting** for any structurally/logically broken test (identify the specific error and request a fix) rather than regenerating the whole suite.
- The generated TSL is a good human **review checkpoint**: inspect/adjust scenarios before producing code.

## Provenance
Encodes the RestTSLLM approach (T. Barradas, *Combining TSL and LLM to Automate REST API Testing*, UFF; core published at SBES 2025). Built from the project's original system command, conversion prompts, and worked examples.
