# TSL Format (Test Specification Language) — schema + worked example

TSL is a declarative, technology-agnostic description of test cases, written in YAML. It captures *what* to test (scenario, inputs, expected outcome) independently of *how* it is implemented. It is derived from the OAS using the **Category-Partition method**.

## Schema

```yaml
test_cases:
  - id: TC001                     # unique id; used to name the generated test
    group: User                   # endpoint group (from OAS tags) — drives Step B segmentation
    name: Create User When Valid Data Returns OK   # human-readable scenario name
    description: ...              # short rationale (optional)
    endpoint: /users              # path
    method: POST                  # HTTP method
    preconditions:                # optional list of states that must hold first
      - "A user with nickname 'existingNick' already exists in the system."
    request_body:                 # optional request payload
      nickname: "validNickname1"
      password: "ValidPass1"
    expected_response:
      status_code: 200            # required
      body:                       # optional assertions on the response body
        token: is string not empty
```

### Field conventions
- **id**: `TC` + zero-padded number (`TC001`, `TC002`, …).
- **group**: resource/tag grouping; every case must belong to one group.
- **name**: drives the test method name → `TC<id>_<Name in Snake_Case>`.
- **expected_response.status_code**: the oracle for the scenario.
- **expected_response.body**: optional semantic assertions (e.g., `is string not empty`, exact value, presence of a field).

## Coverage expectations (Category-Partition)
For each endpoint, systematically derive cases across categories/choices, e.g. for a constrained field:
- valid representative value (happy path),
- boundary values (e.g., for length 10–30: `null`, `""`, `9`, `10`, `30`, `31`),
- invalid format,
- missing/required violations,
- auth states (authenticated / unauthenticated / wrong token) when applicable,
- dependency preconditions (e.g., duplicate, not-found).

## Worked example (excerpt — User group)

```yaml
test_cases:
  - id: TC001
    group: User
    name: Create User When Valid Data Returns OK
    description: Creating a user with valid data.
    endpoint: /users
    method: POST
    request_body:
      nickname: "validNickname1"
      password: "ValidPass1"
    expected_response:
      status_code: 200
  - id: TC002
    group: User
    name: Create User When Nickname Already Exists Returns BadRequest
    description: Attempt to create a user with a nickname that already exists.
    endpoint: /users
    method: POST
    preconditions:
      - "A user with nickname 'existingNick' already exists in the system."
    request_body:
      nickname: "existingNick"
      password: "ValidPass1"
    expected_response:
      status_code: 400
  - id: TC004
    group: User
    name: Create User When Nickname Is Null Returns BadRequest
    endpoint: /users
    method: POST
    request_body:
      nickname: null
      password: "ValidPass1"
    expected_response:
      status_code: 400
  - id: TC005
    group: User
    name: Create User When Nickname Is Empty String Returns BadRequest
    endpoint: /users
    method: POST
    request_body:
      nickname: ""
      password: "ValidPass1"
    expected_response:
      status_code: 400
  # ... continue with boundary lengths (9/10/30/31), invalid format, token scenarios, etc.
```
