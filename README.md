# RestTSLLM Skill

A portable **LLM skill** that runs the RestTSLLM approach: from an OpenAPI Specification (OAS) it generates **TSL** test scenarios and then **executable integration tests** (xUnit/.NET by default), segmented by endpoint group.

This realizes one of the dissertation's future-work directions: packaging RestTSLLM as a reusable *skill* so practitioners can apply the prompt-engineering pipeline without re-authoring the prompts.

## Files
```
resttsllm-skill/
├── SKILL.md                      # the skill (frontmatter + workflow) — entry point
└── references/
    ├── tsl-format.md             # TSL schema + worked OAS→TSL example
    ├── xunit-example.md          # worked TSL→tests example (.NET/xUnit); swap for other stacks
    └── original-prompts.md       # verbatim original prompt sequence (provenance)
```

## How to use

**Claude Code / Agent Skills:** drop the `resttsllm-skill/` folder into your skills directory (e.g., `.claude/skills/resttsllm/`). The `SKILL.md` frontmatter (`name`, `description`) makes it discoverable; invoke it when you provide an OAS and ask for integration tests.

**Any LLM platform / chat:** paste `SKILL.md` as a system/instruction prompt, attach the two `references/*.md` examples as few-shot context, then provide your OAS and the target namespace. Follow the two steps (OAS→TSL, then TSL→tests per group).

**Inputs the skill will ask for:** the target OAS, the test project namespace (e.g., `MyApi.IntegrationTests`), and the target stack if not .NET/xUnit.

## Targeting another language
Replace only `references/xunit-example.md` with an equivalent example in your stack (Java REST Assured + JUnit, Python PyTest, …). Stage I (persona) and Step A (OAS→TSL) are reused unchanged — the TSL layer is language-independent.

## Provenance
RestTSLLM — T. Barradas, *Combining TSL and LLM to Automate REST API Testing* (UFF); core published at SBES 2025. Built from the project's original system command, conversion prompts, and worked examples in `content/git-repository/general-files/`.
