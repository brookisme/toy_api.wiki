# CLI Reference

Complete command-line interface reference for Toy API.

## Commands

### `toy-api start`

Start an API server from a configuration file.

```bash
toy-api start [CONFIG_NAME] [OPTIONS]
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
toy-api start

# Start specific config (foreground)
toy-api start v2

# Start with custom port
toy-api start v3 --port 5000

# Start versioned config
toy-api start my_api/1.0

# Debug mode (not recommended for production)
toy-api start dev_api --debug

# Start all servers in toy_api_config/apis/ (background)
toy-api start --all

# Start all servers in versioned_remote/ (background)
toy-api start --all versioned_remote

# Start all servers, print output for specific one
toy-api start --all versioned_remote --out versioned_remote/0.1
```

**Notes:**
- Without --all: Runs in foreground, press Ctrl+C to stop
- With --all: Runs in background, use `toy-api stop` to stop servers
- Debug mode enables Flask reloader which spawns a subprocess
- If configured port is in use, auto-selects next available port
- Background servers log to .toy_api/<config_name>.log (in current directory)

### `toy-api database`

Generate database tables from configuration.

```bash
toy-api database [CONFIG_NAME] [OPTIONS]
```

**Arguments:**
- `CONFIG_NAME` - Name of database config (e.g., `test_db` or `versioned_db/1.2`)

**Options:**
- `--dest PATH` - Output directory (default: `databases/<config_path>/`)
- `--type FORMAT` - Output format: `parquet`, `csv`, `json`, `ld-json` (default: `parquet`)
- `--tables TABLES` - Comma-separated list of specific tables to generate
- `--force` - Overwrite existing files without prompting
- `--all` - Generate all database configs

**Examples:**

```bash
# Generate single database to databases/test_db/ as Parquet
toy-api database test_db

# Generate versioned database
toy-api database versioned_db/1.2

# Custom destination directory
toy-api database test_db --dest my_data/

# Generate as CSV
toy-api database test_db --type csv

# Generate specific tables only
toy-api database test_db --tables users,permissions

# Force overwrite
toy-api database test_db --force

# Generate all databases
toy-api database --all

# Generate all versions of versioned_db
toy-api database --all versioned_db
```

**Output Formats:**

| Format | Extension | Description |
|--------|-----------|-------------|
| `parquet` | `.parquet` | Columnar binary format (default) |
| `csv` | `.csv` | Comma-separated values |
| `json` | `.json` | JSON array of objects |
| `ld-json` | `.jsonl` | Line-delimited JSON (one object per line) |

### `toy-api stop`

Stop running toy API server(s).

```bash
toy-api stop [CONFIG_NAME] [OPTIONS]
```

**Arguments:**
- `CONFIG_NAME` - Name of config to stop (e.g., basic, versioned_remote/0.1)

**Options:**
- `--all` - Stop all running servers (or all matching a prefix)

**Examples:**

```bash
# Stop specific server
toy-api stop basic

# Stop versioned server
toy-api stop versioned_remote/0.1

# Stop all running servers
toy-api stop --all

# Stop all servers matching prefix
toy-api stop --all versioned_remote
```

**Notes:**
- Only works with servers started using `--all` flag
- Servers must be tracked in .toy_api/processes.json (in current directory)
- Sends SIGTERM to gracefully stop processes

### `toy-api ps`

List running toy API servers.

```bash
toy-api ps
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

### `toy-api init`

Initialize local configuration directory.

```bash
toy-api init
```

**What it does:**
- Creates `toy_api_config/` directory in current location
- Creates `toy_api_config/apis/` subdirectory
- Creates `toy_api_config/databases/` subdirectory
- Creates `toy_api_config/objects/` subdirectory
- Copies example.yaml to apis/ directory

**Example:**

```bash
cd my_project
toy-api init

# Directory structure created:
# toy_api_config/
# ├── apis/
# │   └── example.yaml
# ├── databases/
# │   └── .gitkeep
# └── objects/
#     └── .gitkeep
```

### `toy-api list`

List available configurations.

```bash
toy-api list
```

**Example Output:**

```
Available API Configurations:
  basic (local)
  versioned_remote/0.1 (local)
  versioned_remote/0.2 (local)
  versioned_remote/1.2 (local)
  v1 (package)
  v2 (package)
  v3 (package)
  v4 (package)

Available Database Configurations:
  test_db (local)
  versioned_db/0.1 (local)
  versioned_db/1.2 (local)
  simple (package)
  complex (package)
  db1 (package)
```

### `toy-api` (no command)

Show help and available commands.

```bash
toy-api
toy-api --help
```

## Global Options

These options work with any command:

- `--help` - Show help message
- `--version` - Show version number

**Examples:**

```bash
toy-api --version
toy-api start --help
toy-api database --help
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

1. `toy_api_config/apis/<name>.yaml` (local project)
2. `config/apis/<name>.yaml` (current directory)
3. Package defaults (built-in configs in `config/apis/`)

See [Configuration Discovery](Configuration-Discovery) for details.

## Examples

### Development Workflow

```bash
# Setup
toy-api init

# Use the example config or create new one
cp config/apis/v1.yaml toy_api_config/apis/my_api.yaml

# Edit config
vim toy_api_config/apis/my_api.yaml

# Start API
toy-api start my_api --port 3000

# In another terminal
curl http://localhost:3000/users
```

### Data Generation

```bash
# Generate test database
toy-api database test_db

# Generate as CSV
toy-api database test_db --type csv --dest data/

# Generate all databases
toy-api database --all

# Verify output
ls databases/
ls databases/test_db/
```

### Integration Testing

```bash
# Start multiple APIs in background
toy-api start --all

# Check running servers
toy-api ps

# Generate all test databases
toy-api database --all

# Or generate specific databases
# toy-api database test_db
# toy-api database versioned_db/1.2

# Run tests
pytest tests/

# Cleanup
toy-api stop --all
```

### Managing Background Servers

```bash
# Start all servers
toy-api start --all

# List running servers
toy-api ps

# Check logs
tail -f .toy_api/basic.log
tail -f .toy_api/versioned_remote_0.1.log

# Stop specific server
toy-api stop basic

# Stop all servers with prefix
toy-api stop --all versioned_remote

# Stop everything
toy-api stop --all
```

## Tips

1. **Port conflicts**: If a port is in use, Toy API auto-selects the next available port unless you used `--port` explicitly
2. **Debug mode**: Use `--debug` for development, but avoid in production (spawns subprocess)
3. **Force flag**: Use `--force` carefully as it overwrites files without confirmation
4. **Config organization**: Use `toy_api_config/` for project-specific configs
5. **Background processes**: Check `.toy_api/` directory for logs and process tracking
6. **Versioned configs**: Use subdirectories like `my_api/0.1.yaml` for versioned APIs

## See Also

- [API Configuration](API-Configuration) - API server configuration
- [Table Generation Syntax](Table-Generation-Syntax) - Database configuration
- [Configuration Discovery](Configuration-Discovery) - How configs are found
- [Main README](https://github.com/yourusername/toy_api) - Quick start guide
