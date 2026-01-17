# Baseline Usage Examples

This document provides practical examples of using baseline in various scenarios.

## Basic Workflow

### 1. Initialize a Workspace

```bash
# Initialize a new baseline workspace
baseline init

# This will prompt you for:
# - Workspace name
# - Package manager (npm, pnpm, yarn)
# - Languages used
# - Editor preferences
# - GitHub integration
```

### 2. Add Repositories and Packages

```bash
# Add a local package
baseline add packages/my-lib

# Add an external git repository
baseline add https://github.com/user/repo.git --name my-repo

# Add with specific branch
baseline add https://github.com/user/repo.git --name my-repo --branch develop

# Add an npm package
baseline add lodash --source npm --version "^4.17.0"

# Add a cargo crate
baseline add serde --source cargo --version "1.0"

# Add a pip package
baseline add requests --source pip --version ">=2.31.0"

# Add both git repository AND package manager package
baseline add https://github.com/user/my-service.git --name my-service --branch main --source npm --version "^1.0.0"
```

### 3. Clone and Setup

```bash
# Clone all repositories
baseline clone

# Link packages using workspace protocols
baseline workspace link

# Generate editor workspace files
baseline workspace config

# Or do all setup at once
baseline workspace setup
```

## Git Operations

### Sync All Repositories

```bash
# Fetch and pull all repositories
baseline git sync

# Check status of all repositories
baseline status

# Create a branch across all repos
baseline git branch feature/new-feature

# Create pull requests
baseline git pr
```

## Dependency Management

### List Dependencies

```bash
# List all dependencies across all packages
baseline deps list

# Filter by package
baseline deps list --package core

# Filter by dependency name
baseline deps list --filter lodash
```

### Check for Outdated Dependencies

```bash
# Check all packages
baseline deps outdated

# Check specific package
baseline deps outdated --package cli
```

### Update Dependencies

```bash
# Update all dependencies (latest versions)
baseline deps update

# Update with strategy
baseline deps update --strategy minor

# Update specific packages
baseline deps update --dependencies lodash,react
```

### Synchronize Versions

```bash
# Sync dependency versions across packages
baseline deps sync

# Use different strategies
baseline deps sync --strategy highest  # Use highest version
baseline deps sync --strategy lowest   # Use lowest version
baseline deps sync --strategy exact    # Use first found version
```

### Install Dependencies

```bash
# Install for all packages
baseline deps install

# Install for specific package
baseline deps install --package core

# Install in parallel
baseline deps install --parallel
```

### Cache Management

Baseline provides unified cache management across all package managers.

#### View Cache Information

```bash
# Show cache information for all package managers
baseline deps cache info

# Show cache for specific package manager
baseline deps cache info --package-manager npm

# Output example:
# Cache information for 3 package manager(s)
# npm: 150.25 MB (unknown packages) at /home/user/.npm
# pnpm: 320.50 MB (unknown packages) at /home/user/.pnpm-store
# cargo: 1.20 GB (unknown packages) at /home/user/.cargo/registry/cache
# Total cache size: 1.67 GB
```

#### Clear Caches

```bash
# Clear all caches
baseline deps cache clear

# Dry run (see what would be cleared)
baseline deps cache clear --dry-run

# Clear cache for specific package manager
baseline deps cache clear --package-manager npm

# Output example:
# Clearing caches for 3 package manager(s)...
# npm: Cleared 50.00 MB (Cache cleared successfully)
# pnpm: Cleared 100.00 MB (Cache cleared successfully)
# cargo: Failed to clear cache - cargo-cache not installed
# Total cleared: 150.00 MB
```

#### List Cached Packages

```bash
# List cached packages for all package managers
baseline deps cache list

# List cached packages for specific package manager
baseline deps cache list --package-manager pip

# Output example (pip supports listing):
# Cached packages across 1 package manager(s)
# pip: 15 package(s)
#   requests==2.31.0
#   numpy==1.24.3
#   pandas==2.0.3
#   ... and 12 more
```

**Note:** Not all package managers support listing cached packages. Currently, only `pip` provides full support for `deps cache list`. Other package managers will show empty results.

### Version Policies

Baseline can enforce version constraints for dependencies to ensure consistency and security across your workspace.

#### Configure Version Policies

Add `dependencyPolicies` to your `baseline.json`:

```json
{
  "packages": [
    {
      "id": "api",
      "location": "https://github.com/myorg/api.git",
      "branch": "main"
    },
    {
      "id": "web",
      "location": "https://github.com/myorg/web.git",
      "branch": "main"
    }
  ],
  "dependencyPolicies": {
    "lodash": {
      "min": "4.17.21",
      "max": "5.0.0",
      "source": "npm"
    },
    "react": {
      "min": "18.0.0",
      "source": "npm"
    },
    "typescript": {
      "exact": "5.0.0",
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

#### Policy Validation

Policies are automatically validated during dependency operations:

```bash
# Install dependencies (validates policies after installation)
baseline deps install

# Update dependencies (validates policies after update)
baseline deps update

# Sync dependencies (validates policies after sync)
baseline deps sync
```

**Example Output:**

```
✓ Installed dependencies for 3 packages
⚠ Found 2 dependency policy violation(s)
⚠ api: lodash@^4.17.0 violates policy (>=4.17.21)
   Suggestion: Update lodash from ^4.17.0 to at least 4.17.21
⚠ web: react@^17.0.0 violates policy (>=18.0.0)
   Suggestion: Update react from ^17.0.0 to at least 18.0.0
```

#### Policy Types

- **`min`**: Minimum version required (e.g., `"min": "4.17.0"`)
- **`max`**: Maximum version allowed (e.g., `"max": "5.0.0"`)
- **`exact`**: Exact version required (e.g., `"exact": "5.0.0"`)
- **`source`**: Optional package manager filter (e.g., `"source": "npm"`)

#### Multi-Package Manager Support

When a dependency exists in multiple package managers, use `source` to disambiguate:

```json
{
  "dependencyPolicies": {
    "requests": {
      "min": "2.31.0",
      "source": "pip"  // Only applies to pip packages
    }
  }
}
```

### Workspace Protocol Support

Baseline automatically detects and resolves internal dependencies (dependencies between packages in your workspace) using workspace protocols. This ensures internal packages are resolved to local workspace versions.

#### How It Works

When you run `baseline workspace link`, Baseline:

1. **Creates workspace configuration files** (e.g., `package.json` workspaces, `pnpm-workspace.yaml`, `Cargo.toml` workspace)
2. **Detects internal dependencies** - finds packages that depend on other packages in the workspace
3. **Creates workspace-level overrides** - maps internal dependencies to `workspace:*` protocol

**Important**: Individual package files (e.g., `package.json`, `Cargo.toml`) are **NOT modified** - your repositories remain independent and can be cloned/used standalone. Only workspace-level configuration files are updated.

#### Example: npm/pnpm/yarn Workspace

```bash
# Your baseline.json
{
  "packages": [
    {
      "id": "core",
      "location": "https://github.com/myorg/core.git",
      "branch": "main"
    },
    {
      "id": "api",
      "location": "https://github.com/myorg/api.git",
      "branch": "main"
    }
  ],
  "packageManager": "pnpm"
}
```

**Before workspace link:**

- `api/package.json` has: `"dependencies": { "@myorg/core": "^1.0.0" }`
- `core/package.json` has: `"name": "@myorg/core", "version": "1.0.0"`

**After `baseline workspace link`:**

- Root `package.json` gets:
  ```json
  {
    "workspaces": ["core", "api"],
    "pnpm": {
      "overrides": {
        "@myorg/core": "workspace:*"
      }
    }
  }
  ```
- `api/package.json` **remains unchanged** - still shows `"@myorg/core": "^1.0.0"`
- pnpm resolves `@myorg/core` to the local workspace version automatically

#### Example: Cargo Workspace

```bash
# Your baseline.json
{
  "packages": [
    {
      "id": "core",
      "location": "https://github.com/myorg/core.git",
      "branch": "main"
    },
    {
      "id": "api",
      "location": "https://github.com/myorg/api.git",
      "branch": "main"
    }
  ]
}
```

**After `baseline workspace link`:**

- Root `Cargo.toml` gets:
  ```toml
  [workspace]
  members = ["core", "api"]
  ```
- `api/Cargo.toml` has: `core = { path = "../core" }` (or version if published)
- Cargo automatically resolves `core` to the local workspace version

#### Example: Pip Workspace

```bash
# Your baseline.json
{
  "packages": [
    {
      "id": "core",
      "location": "https://github.com/myorg/core.git",
      "branch": "main"
    },
    {
      "id": "api",
      "location": "https://github.com/myorg/api.git",
      "branch": "main"
    }
  ]
}
```

**After `baseline workspace link`:**

- Creates `.baseline/requirements-workspace.txt`:
  ```
  # Workspace dependencies - editable installs
  -e ./core
  -e ./api
  ```
- Install with: `pip install -r .baseline/requirements-workspace.txt -r requirements.txt`

#### Dependency Sync Behavior

The `deps sync` command automatically skips internal dependencies since they're resolved via workspace overrides:

```bash
# Sync dependency versions (internal dependencies are skipped)
baseline deps sync

# Output will show:
# "Skipping 2 internal workspace dependency/ies (resolved via workspace overrides)"
```

## Running Commands

### Run Tests

```bash
# Run tests across all packages
baseline run test

# Run with filtering
baseline run test --filter tag=lib

# Run in parallel
baseline run test --parallel

# Fail fast on first error
baseline run test --fail-fast
```

### Run Linting

```bash
# Lint all packages
baseline run lint

# With options
baseline run lint --filter name=core --parallel
```

### Start Applications

```bash
# Start all applications
baseline run start

# Start specific apps
baseline run start --filter tag=app
```

### Watch for Changes

```bash
# Watch library packages and run tests on changes
baseline run watch

# Watch specific packages
baseline run watch --filter tag=lib
```

### Run Custom Scripts

```bash
# Run any script across repositories
baseline run "npm run build"

# With filtering
baseline run "npm run build" --filter name=core,cli
```

## Workspace Management

### Update Workspace

```bash
# Sync repos and install dependencies
baseline workspace update

# Skip git sync
baseline workspace update --skip-sync

# Skip dependency installation
baseline workspace update --skip-install

# Install dependencies in parallel
baseline workspace update --parallel
```

### Sync Workspace Configs

```bash
# Regenerate package manager workspace configs
baseline workspace sync

# Force regeneration
baseline workspace sync --force
```

### Health Checks

```bash
# Run health checks
baseline doctor

# This checks:
# - Tool installations
# - Version compliance
# - Package manager setup
# - Node/TypeScript consistency
```

### Dependency Graph Visualization

Baseline can generate unified dependency graphs across all package managers with conflict detection.

#### Text Format (Default)

```bash
# Generate text graph
baseline graph

# Output example:
# Dependency Graph
# ==================================================
# 
# Packages: 3
# Dependencies: 15
# Conflicts: 2
# 
# ⚠️  Conflicts:
#   lodash:
#     4.17.0 (used by: repo-1, repo-3)
#     5.0.0 (used by: repo-2)
#   react:
#     17.0.0 (used by: repo-1)
#     18.0.0 (used by: repo-2, repo-3)
# 
# Graph Structure:
#   repo-1
#     └─ lodash (^4.17.0) ⚠️
#     └─ react (^18.0.0)
#   repo-2
#     └─ lodash (^5.0.0) ⚠️
#     └─ @myorg/core (^1.0.0)
```

#### DOT Format (Graphviz)

```bash
# Generate DOT graph for Graphviz
baseline graph --format dot --output graph.dot

# Render with Graphviz
dot -Tpng graph.dot -o graph.png
```

#### JSON Format

```bash
# Generate JSON graph
baseline graph --format json --output graph.json

# Use for programmatic access or custom visualization
```

#### HTML Format (Interactive)

```bash
# Generate interactive HTML graph
baseline graph --format html --output graph.html

# Open in browser for interactive visualization
# Features:
# - Drag and drop nodes
# - Zoom and pan
# - Conflict highlighting (red edges)
# - Internal dependency highlighting (green nodes)
```

**Features:**
- Unified graph across all package managers (npm, cargo, pip, maven, gradle)
- Version information for all dependencies
- Conflict detection and highlighting
- Internal vs external dependency distinction
- Multiple export formats (text, dot, json, html)

## Multi-Language Examples

### Node.js Workspace

```bash
# Initialize with Node.js
baseline init
# Select: npm/pnpm/yarn, node, typescript

# Add packages
baseline add packages/core
baseline add packages/cli

# Link workspace
baseline workspace link
# Creates: package.json with workspaces or pnpm-workspace.yaml

# Manage dependencies
baseline deps list
baseline deps outdated
baseline deps sync
```

### Rust Workspace

```bash
# Add Rust packages
baseline add packages/rust-lib
baseline add packages/rust-app

# Link workspace
baseline workspace link
# Creates: Cargo.toml with workspace members

# Manage dependencies
baseline deps list  # Parses Cargo.toml
baseline deps outdated  # Uses cargo-outdated if available
```

### Python Workspace

```bash
# Add Python packages
baseline add packages/python-lib
baseline add packages/python-app

# Manage dependencies
baseline deps list  # Parses requirements.txt
baseline deps outdated  # Uses pip list --outdated
```

### Java Workspace

```bash
# Add Java packages
baseline add packages/java-lib
baseline add packages/java-app

# Link workspace
baseline workspace link
# Creates: pom.xml (Maven) or settings.gradle (Gradle)

# Manage dependencies
baseline deps list  # Parses pom.xml or build.gradle
```

## Advanced Usage

### Filtering

```bash
# Filter by name
baseline run test --filter name=core

# Filter by tag
baseline run test --filter tag=lib

# Multiple filters
baseline run test --filter name=core,cli tag=lib
```

### Parallel Execution

```bash
# Run commands in parallel
baseline run test --parallel

# Install dependencies in parallel
baseline deps install --parallel
```

### Docker Integration

```bash
# Start Docker Compose services
baseline run docker-compose up

# Stop services
baseline run docker-compose down

# View logs
baseline run docker-compose logs
```

## Plugin Management

### Install Plugins

```bash
# Install from npm
baseline plugin install my-plugin

# Install from git
baseline plugin install my-plugin --url https://github.com/user/plugin.git

# Install from local path
baseline plugin install my-plugin --path ./local-plugin
```

### List and Search

```bash
# List installed plugins
baseline plugin list

# Search for plugins
baseline plugin search language

# Search in registry
baseline plugin search language --registry
```

## Configuration Examples

### `baseline.json` - Multi-Language Workspace

```json
{
	"packages": [
		{
			"id": "core",
			"location": "https://github.com/org/core.git",
			"branch": "main"
		},
		{
			"id": "api",
			"location": "https://github.com/org/api.git",
			"branch": "main"
		},
		"packages/rust-service",
		{
			"id": "lodash",
			"source": "npm",
			"package": "lodash",
			"version": "^4.17.21"
		}
	],
	"languages": {
		"node": ">=20.0.0",
		"typescript": ">=5.0.0",
		"rust": ">=1.70.0"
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

- **Git Repository Only:** Use `location` + `branch` (e.g., `{ location: "...", branch: "main" }`)
- **Package Manager Package Only:** Use `source` + `package` + `version` (e.g., `{ source: "npm", package: "lodash", version: "^4.17.0" }`)
- **Both:** Can specify both git repository data AND package manager data simultaneously

**Notes:**

- Use `branch` (not `version`) for git repositories (e.g., `branch: "main"`)
- `version` is reserved for semantic versions in package manager packages (e.g., `version: "^4.17.0"` for npm packages)
- Package manager fields (`source`, `package`, `version`) must all be present together if any are specified
- Language keys should match plugin IDs (e.g., "node", "typescript", "rust")

### `baseline.project.json` - Per-Project Configuration

```json
{
	"library": true,
	"commands": {
		"test": "npm test",
		"lint": "npm run lint",
		"start": "npm start"
	},
	"startInDocker": true,
	"dockerImage": "node:20",
	"requiredPlugins": ["@baseline/plugin-typescript"]
}
```

## Common Workflows

### Daily Development

```bash
# Morning: Sync and update
baseline workspace update

# Check status
baseline status

# Run tests
baseline run test

# Work on feature
baseline git branch feature/my-feature
# ... make changes ...
baseline run test --filter name=my-package
```

### Before Committing

```bash
# Run linting
baseline run lint

# Run tests
baseline run test

# Check for outdated dependencies
baseline deps outdated

# Sync dependency versions
baseline deps sync
```

### Release Preparation

```bash
# Sync all repos
baseline git sync

# Update dependencies
baseline deps update --strategy minor

# Run all tests
baseline run test --parallel

# Check release plan
baseline dev release plan

# Version and publish
baseline dev release version
baseline dev release publish
```

## Tips and Best Practices

1. **Use Workspace Linking**: Always run `baseline workspace link` after adding packages to enable workspace features.

2. **Regular Syncs**: Use `baseline workspace update` regularly to keep repos and dependencies up to date.

3. **Dependency Management**: Use `baseline deps sync` to keep dependency versions consistent across packages.

4. **Filtering**: Use filters to work with specific packages instead of running commands on everything.

5. **Parallel Execution**: Use `--parallel` for faster execution when commands are independent.

6. **Health Checks**: Run `baseline doctor` periodically to catch configuration issues early.

7. **Editor Integration**: Generate editor workspace files with `baseline workspace config` for better IDE support.
