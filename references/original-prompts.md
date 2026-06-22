# Original RestTSLLM prompt sequence (verbatim, English)

The skill encodes this exact conversational sequence. Reproduced here for fidelity/auditability. Placeholders: `<open_api_here>`, `<project_name>`, `<group_name>`.

## 0 — System command (Stage I — Behavior)
> You are a highly experienced systems analyst with in-depth knowledge of software development in DotNet and integration testing with xUnit.
>
> You know how to extract rules to create good tests from OpenAPI specifications and convert them to TSL (Test Specification Language) using the Category-Partition method.
>
> You consider high coverage important, as well as the application of bounds and equivalence class testing.
>
> You develop integration tests using the AAA standard (act, arrange, assert).
>
> You only respond to code or files, without responding to comments or any other additional text that would hinder the automation of converting the response into functional code.

## 1 & 2 — Few-shot examples (Stage II)
Two teaching turns provide a complete worked example: an example OpenAPI spec → its TSL (yaml), then that TSL → its integration tests (.NET xUnit). The model replies "OK". See `tsl-format.md` and `xunit-example.md` for the example shapes.

## 3 — Action: convert real OpenAPI → TSL (Stage III, Step A)
> Given the example I gave you of how to convert an OpenAPI specification to TSL, I need you to provide me with the TSL in yml format for the following OpenAPI specification.
>
> It is important to emphasize the importance and necessity of generating as many test scenarios as possible to maximize coverage.
>
> You should generate all cases without returning a response asking me to add anything.
>
> ```json
> <open_api_here>
> ```

## 4 — Action: convert TSL → integration tests, first group (Stage III, Step B, first iteration)
> Very good! Given the generated TSL, now following the example I gave earlier, I would like you to generate the integration tests with dotnet (xUnit) for the TSL returned, considering the `<project_name>.IntegrationTests` namespace.
>
> It is important to emphasize that you should not reuse elements created in one test in another; for example, you should always create a new user with a different username for each test. Limit validations must be efficient. If a property accepts 10 to 30 characters, for example, the limit test should at least test with null, empty (""), and lengths of 9, 10, 30, and 31.
>
> You should never assume an "id" exists or ask me to provide it. The test must create all the resources it needs by calling the API. This is mandatory.
>
> You must generate all tests for all scenarios generated in the TSL, without omitting any, without returning a response asking me to add anything.
>
> Generate integration tests for all possible scenarios. First, generate integration tests for all scenarios in `group: <group_name>`.

## 5, 6, … — Action: next groups (Stage III, Step B, loop)
> Thank you!
>
> It is important to emphasize again that you should not reuse elements created in one test in another. For example, you should always create a new user with a different username for each test.
>
> You should generate all tests for all scenarios generated in TSL, without omitting any, and without returning a response asking me to add anything.
>
> Now, generate integration tests for all scenarios in `group: <group_name>`.

(Repeat prompt 5/6 once per remaining endpoint group until the whole TSL is covered. This per-group loop is what mitigates output-token limits on long suites.)

---

Full original files and complete examples: are in https://github.com/uffsoftwaretesting/RestTSLLM/tree/main/general-files/default-english-prompts