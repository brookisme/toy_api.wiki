# Toy API Wiki

Complete documentation for Toy API - configurable test API servers and dummy data generation.

## Quick Links

- [Main README](https://github.com/yourusername/toy_api) - Quick start and overview
- [Installation](#installation)
- [Quick Start](#quick-start)

## Documentation

### Core Guides

| Guide | Description |
|-------|-------------|
| [API Configuration](API-Configuration) | Configure REST API servers with YAML |
| [Table Generation Syntax](Table-Generation-Syntax) | Generate dummy data with powerful DSL |
| [CLI Reference](CLI-Reference) | Complete command-line interface reference |
| [Configuration Discovery](Configuration-Discovery) | How Toy API finds and loads configs |

### Topics

#### API Servers
- **[API Configuration](API-Configuration)** - Learn how to define routes, methods, and responses
  - Route syntax: use `{{variable}}` for URL parameters
  - Port management and auto-selection
  - Built-in response types
  - Custom static and dynamic responses
  - Versioned API support

#### Data Generation
- **[Table Generation Syntax](Table-Generation-Syntax)** - Master the table generation DSL
  - Data types and verbs (UNIQUE, CHOOSE)
  - Constants for realistic data (NAME, JOB, LOCATION, etc.)
  - Shared data across tables using `[[reference]]`
  - Config variables for reuse

#### Configuration
- **[Configuration Discovery](Configuration-Discovery)** - Understand config file resolution
  - Priority order (local > current > package)
  - Directory structure best practices
  - Local overrides and versioning
  - Integration testing patterns

#### Command Line
- **[CLI Reference](CLI-Reference)** - Complete CLI documentation
  - `start` - Run API servers (foreground or background with `--all`)
  - `database` - Generate database tables
  - `stop` / `ps` - Manage background servers
  - `list` - List available configurations
  - `init` - Initialize local config directory

## Installation

Using pixi (recommended):
```bash
pixi add toy-api
```

Using pip:
```bash
pip install toy-api
```

## Quick Start

### Create and Start a Test API

```bash
# Initialize configuration
toy-api init

# Create API config
cat > toy_api_config/apis/my_api.yaml <<EOF
name: my-test-api
port: 3000
routes:
  - route: "/users"
    methods: ["GET"]
    response: "user_list"
  - route: "/users/{{user_id}}"
    methods: ["GET"]
    response: "user_detail"
EOF

# Start server
toy-api start my_api

# Test it
curl http://localhost:3000/users
curl http://localhost:3000/users/123
```

### Generate Test Data

```bash
# Create database config
cat > toy_api_config/databases/users.yaml <<EOF
tables:
  users[[100]]:
    id: UNIQUE[int]
    name: NAME
    email: str
    active: bool
EOF

# Generate Parquet files (outputs to databases/users/)
toy-api database users

# Or as CSV
toy-api database users --type csv

# Or generate all databases
toy-api database --all
```

### Background Server Management

```bash
# Start all configured servers in background
toy-api start --all

# List running servers
toy-api ps

# Stop specific server
toy-api stop my_api

# Stop all servers
toy-api stop --all
```

## Common Tasks

### Integration Testing

```bash
# Start all test APIs
toy-api start --all

# Generate all test databases
toy-api database --all

# Run your test suite
pytest tests/

# Cleanup
toy-api stop --all
```

See [Configuration Discovery](Configuration-Discovery#integration-testing) for complete integration testing patterns.

### Versioned APIs

Create versioned configurations:

```
toy_api_config/
└── apis/
    └── my_api/
        ├── 0.1.yaml
        ├── 0.2.yaml
        └── 1.2.yaml
```

Start specific version:
```bash
toy-api start my_api/0.1
toy-api start my_api/1.2
```

## Architecture

Toy API provides two main capabilities:

1. **Configurable Test Servers** - Flask-based APIs with YAML-defined routes and responses
2. **Dummy Data Generation** - Generate realistic test data in Parquet, CSV, or JSON formats

Both use the same configuration discovery system and support versioning.

## Use Cases

- **Mock APIs for Testing** - Create realistic test APIs without writing code
- **Integration Test Fixtures** - Generate consistent test data
- **Development Environments** - Prototype APIs before building real backends
- **API Exploration** - Test client code against different response scenarios
- **Demo and Training** - Quickly spin up example APIs

## Support

- **Issues**: [GitHub Issues](https://github.com/yourusername/toy_api/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/toy_api/discussions)

## License

BSD 3-Clause
