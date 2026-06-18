# EdgeWorkers Generator

AI-powered code generator for [Akamai EdgeWorkers](https://techdocs.akamai.com/edgeworkers/docs/welcome-to-edgeworkers). Describe what you want the EdgeWorker to do in plain English — the AI agent writes the code, creates the bundle, and packages it for deployment.

Works with **GitHub Copilot** (VS Code) and **Claude Code**.

---

## How It Works

The repository ships with:

- **`.github/copilot-instructions.md`** — instructs GitHub Copilot on EdgeWorkers API constraints, output structure, and packaging steps
- **`CLAUDE.md`** — equivalent instructions for Claude Code
- **`docs/_compiled/edgeworkers-reference.md`** — compiled Akamai EdgeWorkers API reference that the AI reads before generating code

When you ask the agent to create an EdgeWorker, it:
1. Reads the reference doc to understand the runtime constraints and available APIs
2. Writes `main.js` with the correct event handler exports
3. Creates `bundle.json` with version and description
4. Packages both files into a `.tgz` ready for upload to Akamai

---

## Prerequisites

- [VS Code](https://code.visualstudio.com/) with **GitHub Copilot** extension, **or** [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- An [Akamai account](https://www.akamai.com/) with EdgeWorkers enabled for deployment

---

## Quick Start

Clone the repository first:
```bash
git clone https://github.com/<your-org>/edgeworkers-generator.git
cd edgeworkers-generator
```

### With GitHub Copilot (VS Code)

1. Open the folder in VS Code: `code .`
2. Open **Copilot Chat** (`Ctrl+Shift+I` / `Cmd+Shift+I`) in **Agent** mode.
3. Describe the EdgeWorker you want, for example:
   ```
   Create an EdgeWorker that redirects users from the /old-path URL to /new-path with a 301 status code.
   ```
4. Copilot generates the function under `functions/<function-name>/` and packages it.

### With Claude Code

1. Run `claude` in the cloned directory.
2. Describe the function, for example:
   ```
   Create an EdgeWorker that adds a Cache-Control header to all origin responses.
   ```
3. Claude reads `CLAUDE.md` and the reference doc automatically and generates the bundle.

---

## Output Structure

Every generated function is placed in:

```
functions/
└── <function-name>/
    ├── main.js          # EdgeWorker source code
    ├── bundle.json      # Metadata (version + description)
    └── <function-name>.tgz  # Deployment bundle
```

`functions/` is excluded from version control — your generated functions stay local.

---

## Deploying to Akamai

1. Log in to [Akamai Control Center](https://control.akamai.com) and navigate to **EdgeWorkers**.
2. Create a new EdgeWorker ID (or select an existing one).
3. Upload the `.tgz` file from `functions/<function-name>/`.
4. Activate the version on Staging, test, then promote to Production.

For CLI-based deployment using the Akamai EdgeWorkers CLI plugin:

```bash
akamai edgeworkers upload --bundle functions/<function-name>/<function-name>.tgz <edgeworker-id>
akamai edgeworkers activate <edgeworker-id> <version-id> STAGING
```

---

## Supported Event Handlers

The AI is aware of all standard EdgeWorkers event handlers:

| Handler | Trigger |
|---|---|
| `onClientRequest` | Incoming client request |
| `onOriginRequest` | Request forwarded to origin |
| `onOriginResponse` | Response received from origin |
| `onClientResponse` | Response sent to client |
| `responseProvider` | Construct a full synthetic response |

---

## Repository Structure

```
.github/
  copilot-instructions.md   # Copilot agent instructions
CLAUDE.md                   # Claude Code instructions
docs/
  _compiled/
    edgeworkers-reference.md  # AI-readable API reference
functions/                  # Generated functions (git-ignored)
```
