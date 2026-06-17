# JetBrains HTTP Client Skills

AI agent skills for writing and automating JetBrains HTTP Client (`.http`) test scripts.

## Skills

| Skill | Description |
|-------|-------------|
| [http-client-test-scripts](skills/http-client-test-scripts/) | Write HTTP/GraphQL/WebSocket requests, response assertions, pre-request/response handler scripts, variable management, data-driven loop testing, and more |

## Installation

### Using skills CLI

```bash
npx skills add justinwongcn/jetbrains-http-client-skills
```

### Manual installation

Copy the desired skill folder into your agent's skills directory:

```bash
cp -r skills/http-client-test-scripts .claude/skills/
# or
cp -r skills/http-client-test-scripts .github/skills/
```

## Repository layout

```
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── http-client-test-scripts/
        ├── SKILL.md
        └── references/
            ├── api-reference.md
            ├── syntax-and-examples.md
            └── examples/
                └── *.http
```

## License

[Apache-2.0](LICENSE)
