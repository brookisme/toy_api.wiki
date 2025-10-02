# Configuration Discovery

How Toy API finds and loads configuration files.

## Priority Order

Toy API searches for configurations in this order (highest to lowest priority):

1. **Local project directory**: `toy_api_config/apis/<config_name>.yaml`
2. **Current directory**: `config/apis/<config_name>.yaml`
3. **Package defaults**: `toy_api/config/apis/<config_name>.yaml`

The first match found is used.

## Directory Structure

### Project-Level Configs (Highest Priority)

Create `toy_api_config/` in your project root:

```
my_project/
├── toy_api_config/
│   ├── apis/
│   │   ├── my_api.yaml
│   │   ├── test_api.yaml
│   │   └── versioned_api/
│   │       ├── 0.1.yaml
│   │       ├── 0.2.yaml
│   │       └── 1.2.yaml
│   ├── databases/
│   │   ├── users.yaml
│   │   └── posts.yaml
│   └── objects/
│       └── custom.yaml
└── ...
```

Usage:
```bash
toy-api start my_api          # Uses toy_api_config/apis/my_api.yaml
toy-api database users        # Uses toy_api_config/databases/users.yaml
toy-api start versioned_api/1.2  # Uses toy_api_config/apis/versioned_api/1.2.yaml
```

### Current Directory Configs

```
current_dir/
├── config/
│   ├── apis/
│   │   ├── v1.yaml
│   │   └── v2.yaml
│   ├── databases/
│   │   └── simple.yaml
│   └── objects/
│       └── core.yaml
└── ...
```

Usage:
```bash
toy-api start v1          # Uses config/apis/v1.yaml
toy-api database simple   # Uses config/databases/simple.yaml
```

### Package Defaults (Lowest Priority)

Built-in configs shipped with Toy API:

```
toy_api/
└── config/
    ├── apis/
    │   ├── v1.yaml
    │   ├── v2.yaml
    │   ├── v3.yaml
    │   └── v4.yaml
    ├── databases/
    │   ├── simple.yaml
    │   ├── complex.yaml
    │   └── db1.yaml
    └── objects/
        └── core.yaml
```

These are always available as fallbacks.

## Local Overrides

Override package defaults by creating local configs with the same name:

**Package default** (`toy_api/config/apis/v1.yaml`):
```yaml
name: toy-api-v1
port: 1234
routes:
  - route: "/users"
    methods: ["GET"]
    response: "user_list"
```

**Local override** (`toy_api_config/apis/v1.yaml`):
```yaml
name: my-custom-api
port: 5000
routes:
  - route: "/users"
    methods: ["GET"]
    response: "user_list"
  - route: "/posts"
    methods: ["GET"]
    response: "post_list"
```

```bash
toy-api start v1  # Uses local override with port 5000
```

## Initializing Local Configs

Create a local `toy_api_config/` directory:

```bash
toy-api init
```

This creates:
```
toy_api_config/
├── apis/
│   └── example.yaml
├── databases/
│   └── .gitkeep
└── objects/
    └── .gitkeep
```

Then add your own configs:
```bash
# Edit the example API config
vim toy_api_config/apis/example.yaml

# Or create a new one
cp toy_api/config/apis/v1.yaml toy_api_config/apis/my_api.yaml
vim toy_api_config/apis/my_api.yaml
toy-api start my_api
```

## Versioned Configs

Support versioning by creating subdirectories:

```
toy_api_config/
├── apis/
│   └── my_api/
│       ├── 0.1.yaml
│       ├── 0.2.yaml
│       └── 1.0.yaml
└── databases/
    └── user_db/
        ├── 0.1.yaml
        └── 1.0.yaml
```

Usage:
```bash
# Start specific versions
toy-api start my_api/0.1
toy-api start my_api/1.0

# Generate from specific database version
toy-api database user_db/1.0
```

## Config Not Found

If a config isn't found in any location:

```bash
$ toy-api start nonexistent
Error: Configuration 'nonexistent' not found
```

## Listing Available Configs

See all available configurations:

```bash
toy-api list
```

Output shows configs from all locations with priority indicators:
```
Available API Configurations:
  basic (local)
  versioned_remote/0.1 (local)
  versioned_remote/1.2 (local)
  v1 (package)
  v2 (package)
  v3 (package)

Available Database Configurations:
  test_db (local)
  versioned_db/1.2 (local)
  simple (package)
  complex (package)
```

## Best Practices

1. **Use local configs for projects**: Create `toy_api_config/` for project-specific APIs
2. **Version control configs**: Commit `toy_api_config/` to version control
3. **Override defaults**: Copy and modify package defaults rather than editing them directly
4. **Organize by purpose**: Use subdirectories like `databases/` and versioned directories
5. **Test discovery**: Use `toy-api list` to verify configs are found

## Examples

### Project Setup

```bash
# Create project directory
mkdir my_project && cd my_project

# Initialize toy_api
toy-api init

# Create API config
cat > toy_api_config/apis/dev_api.yaml <<EOF
name: dev-api
port: 3000
routes:
  - route: "/test"
    methods: ["GET"]
    response: {"status": "ok"}
EOF

# Start API
toy-api start dev_api
```

### Integration Testing

Common structure for integration testing with API Box:

```
integration_tests/
├── toy_api_config/
│   ├── apis/
│   │   ├── basic.yaml
│   │   └── versioned_remote/
│   │       ├── 0.1.yaml
│   │       ├── 0.2.yaml
│   │       └── 1.2.yaml
│   ├── databases/
│   │   ├── test_db.yaml
│   │   └── versioned_db/
│   │       ├── 0.1.yaml
│   │       └── 1.2.yaml
│   └── objects/
│       └── custom.yaml
├── api_box_config/
│   └── ...
└── tests/
    └── test_api_box_with_toy_api.py
```

Workflow:
```bash
# Start all mock APIs in background
toy-api start --all

# Generate test databases
toy-api database test_db
toy-api database versioned_db/1.2

# Run tests
pytest tests/

# Cleanup
toy-api stop --all
```

### Multi-Environment Setup

Different configs for different environments:

```
my_project/
├── toy_api_config/          # Development (default)
│   └── apis/
│       └── dev_api.yaml
├── toy_api_config_staging/  # Staging
│   └── apis/
│       └── staging_api.yaml
└── toy_api_config_prod/     # Production
    └── apis/
        └── prod_api.yaml
```

Usage:
```bash
# Development (uses toy_api_config/)
cd my_project
toy-api start dev_api

# Staging (use specific directory)
cd my_project/toy_api_config_staging
toy-api start staging_api

# Or copy config to toy_api_config/
cp toy_api_config_staging/apis/staging_api.yaml toy_api_config/apis/
toy-api start staging_api
```

## See Also

- [API Configuration](API-Configuration) - Configuring API servers
- [Table Generation Syntax](Table-Generation-Syntax) - Database configuration
- [CLI Reference](CLI-Reference) - Command-line interface
- [Main README](https://github.com/yourusername/toy_api) - Quick start guide
