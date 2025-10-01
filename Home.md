# Toy API Wiki

Complete documentation for Toy API - configurable test API servers and dummy data generation.

## Quick Links

- [GitHub Repository](https://github.com/yourusername/toy_api)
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
  - Port management and auto-selection
  - Built-in response types
  - Custom static and dynamic responses
  - Route parameters

#### Data Generation
- **[Table Generation Syntax](Table-Generation-Syntax)** - Master the table generation DSL
  - Data types and verbs (UNIQUE, CHOOSE)
  - Constants for realistic data (NAME, JOB, LOCATION, etc.)
  - Shared data across tables
  - Config variables for reuse

#### Configuration
- **[Configuration Discovery](Configuration-Discovery)** - Understand config file resolution
  - Priority order (local > current > package)
  - Directory structure best practices
  - Local overrides and versioning
  - Integration testing patterns

#### Command Line
- **[CLI Reference](CLI-Reference)** - Complete CLI documentation
  - `start` - Run API servers
  - `table` - Generate single tables
  - `tables` - Generate all tables
  - `init` - Initialize local config directory

## Installation

```bash
pip install toy_api
```

## Quick Start

```bash
# Start API server
toy_api start

# Generate dummy data
toy_api table db1

# Initialize project configs
toy_api init
```

## Common Tasks

### Create a Test API

```bash
# Initialize config directory
toy_api init

# Create API config
cat > toy_api_config/my_api.yaml <<EOF
name: my-test-api
port: 3000
routes:
  - route: "/users"
    methods: ["GET"]
    response: "user_list"
EOF

# Start server
toy_api start my_api
```

### Generate Test Data

```bash
# Create database config
cat > toy_api_config/databases/users.yaml <<EOF
tables:
  users[100]:
    id: UNIQUE[int]
    name: NAME
    email: str
    active: bool
EOF

# Generate Parquet file
toy_api table users

# Or as CSV
toy_api table users --type csv
```

### Integration Testing

See [Configuration Discovery](Configuration-Discovery#integration-testing) for complete integration testing patterns.

## Support

- **Issues**: [GitHub Issues](https://github.com/yourusername/toy_api/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/toy_api/discussions)

## License

CC-BY-4.0
