# Baseline

A production-grade tool to manage multiple Git repositories as a single coordinated workspace. Supports multi-language projects with unified dependency management across Node.js, Rust, Python, and Java.

## Features

- **Multi-Repository Management**: Clone, sync, and manage multiple Git repositories as one workspace
- **Multi-Language Support**: Works with Node.js (npm/pnpm/yarn), Rust (Cargo), Python (pip), and Java (Maven/Gradle)
- **Dependency Management**: List, check, update, sync, and install dependencies across all packages
- **Workspace Linking**: Automatically configure package manager workspaces
- **Editor Integration**: Generate VS Code, Cursor, IntelliJ, and Sublime Text workspace files
- **Plugin System**: Extensible architecture for languages, package managers, providers, and editors
- **Git Operations**: Unified git commands across repositories (sync, branch, PR creation)
- **Command Execution**: Run tests, linting, and scripts across all packages
- **Docker Support**: Docker Compose integration for multi-service development
- **Progress Indicators**: Visual feedback with spinners for long-running operations

## Quick Start

### Running Baseline on This Repository

This repository uses baseline to manage itself! After installing dependencies, you can run:

```bash
# Build the CLI (done automatically on install)
pnpm prepare

# Initialize workspace (if not already done)
pnpm bl init

# Check status of all repositories
pnpm bl status

# Sync all repositories
pnpm bl git sync

# Run tests across all packages
pnpm bl run test

# Check for outdated dependencies
pnpm bl deps outdated
```

### Custom Command Name

By default, baseline uses the command `bl`. You can customize this:

1. **Environment Variable:**

    ```bash
    export BASELINE_COMMAND=baseline
    ```

2. **Configuration File:**
    ```bash
    echo "baseline" > .baseline/command
    ```

## Development

```bash
# Install dependencies
pnpm install

# Build all packages
pnpm build

# Run CLI in development mode
pnpm dev:cli -- <command>

# Run tests
pnpm test

# Lint
pnpm lint
```

## Package Structure

- `packages/core` - Core functionality library
- `packages/cli` - Command-line interface
- `packages/gui` - GUI application (future)

## Command Structure

Baseline uses grouped commands for better organization:

### Top-Level Commands

- `init` / `i` - Initialize workspace
- `add <repo>` / `a` - Add repository
- `clone` / `c` - Clone all repositories
- `status` / `s` - Show status of all repositories
- `doctor` - Health checks
- `graph` / `g` - Dependency visualization (supports text, dot, json, html formats)

### Workspace Commands (`workspace` / `ws`)

- `workspace setup` - Setup workspace (config + project-init)
- `workspace config` - Generate editor workspace files
- `workspace link` - Link packages using workspace protocols (creates workspace configs and overrides for internal dependencies)
- `workspace sync` - Regenerate workspace configurations
- `workspace update` - Update workspace (sync repos + install dependencies)

### Git Commands (`git`)

- `git sync` - Sync repositories (fetch + pull)
- `git branch <name>` - Create/checkout branch across repos
- `git pr` - Create pull requests

### Run Commands (`run`)

- `run <script>` - Run script across repositories
- `run test` / `t` - Run tests
- `run lint` / `l` - Run linting
- `run start` - Start applications
- `run watch` - Watch for changes

### Dependency Commands (`deps`)

- `deps list` - List all dependencies
- `deps outdated` - Check for outdated dependencies
- `deps update` - Update dependencies
- `deps sync` - Synchronize dependency versions
- `deps install` - Install dependencies
- `deps cache info` - Show cache information for all package managers
- `deps cache clear` - Clear dependency caches
- `deps cache list` - List cached packages

### Development Commands (`dev`)

- `dev release` - Release management (Changesets)

### Plugin Commands (`plugin`)

- `plugin install <id>` - Install plugin
- `plugin list` - List installed plugins
- `plugin remove <id>` - Remove plugin
- `plugin search <query>` - Search plugins
- `plugin install-all` - Install all plugins from config

## Configuration

### `baseline.json`

The main workspace configuration file. Packages can be:

- **Strings**: Simple paths like `"packages/core"` (local packages)
- **Objects**: External repos with `id`, `location`, and `branch` (git repositories)
- **Objects**: Package manager packages with `source`, `package`, and `version` (npm, cargo, pip, etc.)
- **Objects**: Both git repository AND package manager data simultaneously

Example:

```json
{
	"packages": [
		"packages/core",
		{
			"id": "external-lib",
			"location": "https://github.com/user/repo.git",
			"branch": "main"
		},
		{
			"id": "lodash",
			"source": "npm",
			"package": "lodash",
			"version": "^4.17.21"
		},
		{
			"id": "my-service",
			"location": "https://github.com/user/my-service.git",
			"branch": "main",
			"source": "npm",
			"package": "my-service",
			"version": "^1.0.0"
		}
	],
	"languages": {
		"node": ">=20.0.0",
		"typescript": ">=5.0.0"
	},
	"packageManager": "pnpm",
	"github": {
		"provider": "github",
		"useGhCli": true,
		"defaultBaseBranch": "main"
	},
	"editor": ["vscode", "cursor"]
}
```

**Package Types:**

1. **Git Repository Only:**

    - `location`: Git URL (e.g., `"https://github.com/user/repo.git"`)
    - `branch`: Git branch/tag (e.g., `"main"`, `"develop"`, `"v1.0.0"`)

2. **Package Manager Package Only:**

    - `source`: Package manager plugin ID (e.g., `"npm"`, `"cargo"`, `"pip"`, `"maven"`, `"gradle"`)
    - `package`: Package identifier (e.g., `"lodash"`, `"serde"`, `"requests"`)
    - `version`: Semantic version range (e.g., `"^4.17.0"`, `"1.2.3"`, `">=2.31.0"`)

3. **Both Git Repository AND Package Manager:**
    - Can specify both sets of fields simultaneously
    - System handles git operations (clone, sync) and package installation independently

**Version Policies (Optional):**

You can enforce version constraints for dependencies using `dependencyPolicies`:

```json
{
  "packages": [...],
  "dependencyPolicies": {
    "lodash": {
      "min": "4.17.0",
      "max": "5.0.0",
      "source": "npm"
    },
    "serde": {
      "min": "1.0",
      "source": "cargo"
    },
    "requests": {
      "min": "2.31.0",
      "source": "pip"
    }
  }
}
```

Policies are validated automatically during `deps install`, `deps update`, and `deps sync`. Violations are reported with suggestions for fixing them.

**Notes:**

- Use `branch` (not `version`) for git repositories (e.g., `branch: "main"`)
- `version` is reserved for semantic versions in package manager packages (e.g., `version: "^4.17.0"` for npm packages)
- Package manager fields (`source`, `package`, `version`) must all be present together if any are specified
- The following root-level fields have been removed: `name`, `version`, `private`, `repos`
- Language keys in `languages` should match plugin IDs (e.g., "node", "typescript", "rust"). Version strings follow semver ranges (e.g., ">=20.0.0", "^5.0.0").
- `dependencyPolicies` is optional - specify `source` to disambiguate when a dependency exists in multiple package managers

### `baseline.project.json`

Per-project configuration (optional). Can override commands, mark as library, configure Docker, etc.

## Supported Languages & Package Managers

- **Node.js**: npm, pnpm, yarn
- **Rust**: Cargo
- **Python**: pip
- **Java**: Maven, Gradle

All package managers support full dependency management (list, outdated, update, sync, install).

## Examples

See [EXAMPLES.md](./EXAMPLES.md) for comprehensive usage examples, including:

- Basic workflows
- Multi-language examples
- Dependency management
- Common development workflows
- Tips and best practices

## Development & TODOs

See [TODO.md](./TODO.md) for a comprehensive guide to remaining work, architecture recommendations, and implementation priorities.
