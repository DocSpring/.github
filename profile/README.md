<p>
  <a href="https://docspring.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://docspring.com/brand/docspring-logo-on-dark.svg">
      <img src="https://docspring.com/brand/docspring-logo.svg" alt="DocSpring" height="44">
    </picture>
  </a>
</p>

**Fill PDF forms, generate PDFs and Word documents, and collect e-signatures with one API.**

Upload a PDF form or a Word document, design a page, or write HTML. Send JSON from your app and get back a finished
PDF or Word file, ready to sign. [Start free](https://docspring.com/sign_up): 200 credits every month and unlimited test
PDFs, no credit card needed.

[Website](https://docspring.com) · [Docs](https://docspring.com/docs/) · [API reference](https://docspring.com/docs/api/) ·
[Pricing](https://docspring.com/pricing) · [Changelog](https://docspring.com/updates) · [Security](https://docspring.com/security)

### SDKs

| Language | Package | Repository |
| --- | --- | --- |
| C# | `DocSpring.Client` (NuGet) | [docspring-csharp](https://github.com/DocSpring/docspring-csharp) |
| Elixir | `docspring` (Hex) | [docspring-elixir](https://github.com/DocSpring/docspring-elixir) |
| Go | `github.com/docspring/docspring-go/v4` | [docspring-go](https://github.com/DocSpring/docspring-go) |
| Java | `com.docspring:DocSpring` (Maven) | [docspring-java](https://github.com/DocSpring/docspring-java) |
| JavaScript | `docspring` (npm) | [docspring-javascript](https://github.com/DocSpring/docspring-javascript) |
| PHP | `docspring/docspring` (Composer) | [docspring-php](https://github.com/DocSpring/docspring-php) |
| Python | `docspring` (PyPI) | [docspring-python](https://github.com/DocSpring/docspring-python) |
| Ruby | `docspring` (RubyGems) | [docspring-ruby](https://github.com/DocSpring/docspring-ruby) |
| Rust | `docspring` (crates.io) | [docspring-rust](https://github.com/DocSpring/docspring-rust) |
| TypeScript | `docspring-ts` (npm) | [docspring-typescript](https://github.com/DocSpring/docspring-typescript) |

**CLI:** [docspring-cli](https://github.com/DocSpring/docspring-cli) has a command for every API operation, for your
terminal, scripts, CI, and AI agents. `brew install docspring/tap/docspring`

### AI assistants

- **MCP server:** `https://mcp.docspring.com/mcp` (US) or `https://mcp-eu.docspring.com/mcp` (EU). Connect Claude,
  ChatGPT, Cursor, VS Code, or Codex and sign in: [setup guide](https://docspring.com/docs/mcp/).
- **Agent Skills:** [DocSpring/skills](https://github.com/DocSpring/skills) teaches coding agents the API.
  `npx skills add DocSpring/skills`

### Open source

- [LogStruct](https://github.com/DocSpring/logstruct): zero-config, type-safe JSON logging for Rails.
- [VisualCI](https://github.com/DocSpring/visualci): visual and snapshot tests for PDFs, screenshots, JSON, HTML, and
  text, approved in the pull request. Hosted at [visualci.com](https://visualci.com).
- [Rack Gateway](https://github.com/DocSpring/rack-gateway): single sign-on, roles, and an audit log for the Convox API.
- [shiplist](https://github.com/DocSpring/shiplist): puts every file in a repository in one list, to keep dev files and
  secrets out of Docker images.
- [Sorbet for Rails](https://github.com/DocSpring/sorbet-plugins): a Sorbet build for Rails apps that type-checks
  specs, factories, and ERB views.
- [db-cutover](https://github.com/DocSpring/db-cutover): upgrades PostgreSQL on RDS with logical replication, switching
  traffic over through PgBouncer.
- [Renamify](https://github.com/DocSpring/renamify): search and replace that keeps each name's case, across code and
  file names, with undo.
- [oauth-provider](https://github.com/DocSpring/oauth-provider-rs): an OAuth 2.1 authorization server for Rust, built
  for MCP servers, with PostgreSQL and SQLite storage.
- [Standard Support](https://standardsupport.dev): a draft convention for how AI agents ask a product for help, send
  feedback, and open support tickets.
- [Agent Playbook](https://github.com/DocSpring/docspring-agent-playbook): the engineering principles, AGENTS.md
  templates, and workflow skills behind our own coding agents.
- [Quietdeck](https://quietdeck.ai): clears your inbox, unblocks your AI agents, and shows what each one is doing.
  Still early.
- [Fleetlayer](https://fleetlayer.ai): connects the Claude Code and Codex sessions on all your machines into one fleet
  you manage.

What we maintain, the projects we sponsor, and where we send fixes upstream:
[docspring.com/open-source](https://docspring.com/open-source).
