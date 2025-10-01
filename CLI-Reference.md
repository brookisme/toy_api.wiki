# CLI Reference

Complete command-line interface reference for Toy API.

## Commands

### `toy_api start`

Start an API server from a configuration file.

```bash
toy_api start [CONFIG_NAME] [OPTIONS]
```

**Arguments:**
- `CONFIG_NAME` - Name of config file or directory (without .yaml extension)

**Options:**
- `--host HOST` - Host to bind to (default: 127.0.0.1)
- `--port PORT, -p PORT` - Override configured port
- `--debug` - Enable Flask debug mode (auto-reload on code changes)
- `--all` - Start all servers in directory (runs in background)
- `--out CONFIG` - With --all, print output for specific config (default: last)

**Examples:**

```bash
# Start with default config (foreground)
toy_api start

# Start specific config (foreground)
toy_api start v2

# Start with custom port
toy_api start v3 --port 5000

# Start versioned config
toy_api start my_api/1.0

# Debug mode (not recommended for production)
toy_api start dev_api --debug

# Start all servers in toy_api_config/ (background)
toy_api start --all

# Start all servers in versioned_remote/ (background)
toy_api start --all versioned_remote

# Start all servers, print output for specific one
toy_api start --all versioned_remote --out versioned_remote/0.1
```

**Notes:**
- Without --all: Runs in foreground, press Ctrl+C to stop
- With --all: Runs in background, use `toy_api stop` to stop servers
- Debug mode enables Flask reloader which spawns a subprocess
- If configured port is in use, auto-selects next available port
- Background servers log to .toy_api/<config_name>.log (in current directory)

### `toy_api table`

Generate a single table from configuration.

```bash
toy_api table CONFIG_NAME [OPTIONS]
```

**Arguments:**
- `CONFIG_NAME` - Name of database config (from `config/databases/`)

**Options:**
- `--dest PATH` - Output file path (default: `tables/<name>.parquet`)
- `--type FORMAT` - Output format: `parquet`, `csv`, `json`, `ld-json` (default: `parquet`)
- `--force` - Overwrite existing files without prompting

**Examples:**

```bash
# Generate default Parquet file
toy_api table db1

# Custom destination
toy_api table simple --dest my_data/users.parquet

# Generate as CSV
toy_api table complex --type csv --dest output.csv

# Generate as JSON
toy_api table db1 --type json

# Line-delimited JSON
toy_api table db1 --type ld-json

# Force overwrite
toy_api table db1 --force
```

**Output Formats:**

| Format | Extension | Description |
|--------|-----------|-------------|
| `parquet` | `.parquet` | Columnar binary format (default) |
| `csv` | `.csv` | Comma-separated values |
| `json` | `.json` | JSON array of objects |
| `ld-json` | `.jsonl` | Line-delimited JSON (one object per line) |

### `toy_api tables`

Generate all tables defined in local database configs.

```bash
toy_api tables [OPTIONS]
```

**Options:**
- `--force` - Overwrite existing files without prompting

**Examples:**

```bash
# Generate all tables in toy_api_config/databases/
toy_api tables

# Force overwrite all
toy_api tables --force
```

**Behavior:**
- Scans `toy_api_config/databases/` for all `.yaml` files
- Generates each table to `tables/<table_name>.parquet`
- Skips files that already exist (unless `--force`)
- Shows progress for each table

### `toy_api stop`

Stop running toy API server(s).

```bash
toy_api stop [CONFIG_NAME] [OPTIONS]
```

**Arguments:**
- `CONFIG_NAME` - Name of config to stop (e.g., basic, versioned_remote/0.1)

**Options:**
- `--all` - Stop all running servers (or all matching a prefix)

**Examples:**

```bash
# Stop specific server
toy_api stop basic

# Stop versioned server
toy_api stop versioned_remote/0.1

# Stop all running servers
toy_api stop --all

# Stop all servers matching prefix
toy_api stop --all versioned_remote
```

**Notes:**
- Only works with servers started using `--all` flag
- Servers must be tracked in .toy_api/processes.json (in current directory)
- Sends SIGTERM to gracefully stop processes


### `toy_api ps`

List running toy API servers.

```bash
toy_api ps
```

**Example Output:**

```bash
Running servers:

  basic
    URL: http://127.0.0.1:5000
    PID: 12345
    Log: .toy_api/basic.log

  versioned_remote/0.1
    URL: http://127.0.0.1:5200
    PID: 12346
    Log: .toy_api/versioned_remote_0.1.log
```

**Notes:**
- Shows only servers started with `--all` flag
- Automatically cleans up stale entries (processes that exited)


### `toy_api init`

Initialize local configuration directory.

```bash
toy_api init
```

**What it does:**
- Creates `toy_api_config/` directory in current location
- Creates `toy_api_config/databases/` subdirectory
- Adds `.gitkeep` files to preserve directories in git

**Example:**

```bash
cd my_project
toy_api init

# Directory structure created:
# toy_api_config/
# ├── .gitkeep
# └── databases/
#     └── .gitkeep
```

### `toy_api list` (Planned)

List available configurations.

```bash
toy_api list [--type TYPE]
```

This command is planned for future releases.

### `toy_api` (no command)

Show help and available commands.

```bash
toy_api
toy_api --help
```

## Global Options

These options work with any command:

- `--help` - Show help message
- `--version` - Show version number

**Examples:**

```bash
toy_api --version
toy_api start --help
toy_api table --help
```

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error (config not found, invalid syntax, etc.) |
| 2 | Port in use (when using `--port` explicitly) |

## Environment Variables

Currently no environment variables are supported. All configuration is file-based.

## Configuration File Paths

Commands search for configs in order:

1. `toy_api_config/<name>.yaml` (local project)
2. `config/<name>.yaml` (current directory)
3. Package defaults (built-in configs)

See [Configuration Discovery](Configuration-Discovery) for details.

## Examples

### Development Workflow

```bash
# Setup
toy_api init
cp config/v1.yaml toy_api_config/my_api.yaml

# Edit config
vim toy_api_config/my_api.yaml

# Start API
toy_api start my_api --port 3000

# In another terminal
curl http://localhost:3000/users
```

### Data Generation

```bash
# Generate test data
toy_api table db1
toy_api table db1 --type csv --dest data.csv

# Generate all local databases
toy_api tables --force

# Verify output
ls tables/
head tables/users.parquet
```

### Integration Testing

```bash
# Start multiple APIs in background
toy_api start --all

# Or start specific ones
toy_api start --all versioned_remote

# Check running servers
toy_api ps

# Generate test data
toy_api tables

# Run tests
pytest tests/

# Cleanup
toy_api stop --all
```

## Tips

1. **Port conflicts**: If a port is in use, Toy API auto-selects the next available port unless you used `--port` explicitly
2. **Debug mode**: Use `--debug` for development, but avoid in production (spawns subprocess)
3. **Force flag**: Use `--force` carefully as it overwrites files without confirmation
4. **Config organization**: Use `toy_api_config/` for project-specific configs

## See Also

- [API Configuration](API-Configuration) - API server configuration
- [Table Generation Syntax](Table-Generation-Syntax) - Database configuration
- [Configuration Discovery](Configuration-Discovery) - How configs are found
