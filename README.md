# AgentCode Docs

```
  ██╗     ██╗   ██╗███╗   ███╗██╗███╗   ██╗ █████╗
  ██║     ██║   ██║████╗ ████║██║████╗  ██║██╔══██╗
  ██║     ██║   ██║██╔████╔██║██║██╔██╗ ██║███████║
  ██║     ██║   ██║██║╚██╔╝██║██║██║╚██╗██║██╔══██║
  ███████╗╚██████╔╝██║ ╚═╝ ██║██║██║ ╚████║██║  ██║
  ╚══════╝ ╚═════╝ ╚═╝     ╚═╝╚═╝╚═╝  ╚═══╝╚═╝  ╚═╝
```

Documentation for **AgentCode** — automatic REST API for Laravel. Built for the AI era: register a model, get full CRUD, auth, validation, and querying with zero boilerplate.

---

[**📖 Read the documentation**](https://startsoft-dev.github.io/agentcode-docs/)

---

## Repositories

| Package | Description |
|--------|-------------|
| [**agentcode-server**](https://github.com/startsoft-dev/agentcode-server) | Laravel package — automatic REST API generation |
| [**agentcode-client**](https://github.com/startsoft-dev/agentcode-client) | React / React Native client for AgentCode APIs |

---

This site is built with [Docusaurus](https://docusaurus.io/).

### Installation

```bash
yarn
```

### Local Development

```bash
yarn start
```

### Build

```bash
yarn build
```

### Deployment (GitHub Pages)

1. **Settings → Pages** → set **Source** to **GitHub Actions**
2. Push to `main` — the workflow in `.github/workflows/deploy.yml` builds and deploys.
3. Live at `https://<owner>.github.io/agentcode-docs/`

Manual deploy: `GIT_USER=<username> yarn deploy` or `USE_SSH=true yarn deploy`.
