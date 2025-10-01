# Configuration Discovery

How Toy API finds and loads configuration files.

## Priority Order

Toy API searches for configurations in this order (highest to lowest priority):

1. **Local project directory**: `toy_api_config/<config_name>.yaml`
2. **Current directory**: `config/<config_name>.yaml`
3. **Package defaults**: `toy_api/config/<config_name>.yaml`

The first match found is used.

## Directory Structure

### Project-level Configs (Highest Priority)

Create `toy_api_config/` in your project root:

```
my_project/
├── toy_api_config/
│   ├── my_api.yaml
│   ├── test_api.yaml
│   └── databases/
│       ├── users.yaml
│       └── posts.yaml
└── ...
```

Usage:
```bash
toy_api start my_api  # Uses toy_api_config/my_api.yaml
```

### Current Directory Configs

```
current_dir/
├── config/
│   ├── v1.yaml
│   ├── v2.yaml
│   └── databases/
│       └── simple.yaml
└── ...
```

Usage:
```bash
toy_api start v1      # Uses config/v1.yaml
toy_api table simple  # Uses config/databases/simple.yaml
```

### Package Defaults (Lowest Priority)

Built-in configs shipped with Toy API:

```
toy_api/
└── config/
    ├── v1.yaml
    ├── v2.yaml
    ├── v3.yaml
    ├── v4.yaml
    └── databases/
        ├── simple.yaml
        ├── complex.yaml
        └── db1.yaml
```

These are always available as fallbacks.

## Local Overrides

Override package defaults by creating local configs with the same name:

**Package default** (`toy_api/config/v1.yaml`):
```yaml
name: toy-api-v1
port: 1234
routes:
  - route: "/users"
    methods: ["GET"]
    response: "user_list"
```

**Local override** (`toy_api_config/v1.yaml`):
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
toy_api start v1  # Uses local override with port 5000
```

## Initializing Local Configs

Create a local `toy_api_config/` directory:

```bash
toy_api init
```

This creates:
```
toy_api_config/
└── .gitkeep
```

Then add your own configs:
```bash
cp toy_api/config/v1.yaml toy_api_config/my_api.yaml
# Edit my_api.yaml
toy_api start my_api
```

## Versioned Configs

Support versioning by creating subdirectories:

```
toy_api_config/
└── my_api/
    ├── 0.1.yaml
    ├── 0.2.yaml
    └── 1.0.yaml
```

Usage:
```bash
toy_api start my_api/0.1    # Version 0.1
toy_api start my_api/1.0    # Version 1.0
toy_api start my_api        # Latest version (1.0)
```

## Config Not Found

If a config isn't found in any location:

```bash
$ toy_api start nonexistent
Error: Configuration 'nonexistent' not found
```

## Listing Available Configs

See all available configurations:

```bash
toy_api list
```

Output shows configs from all locations with priority indicators.

## Best Practices

1. **Use local configs for projects**: Create `toy_api_config/` for project-specific APIs
2. **Version your configs**: Commit `toy_api_config/` to version control
3. **Override defaults**: Copy and modify package defaults rather than editing them directly
4. **Organize by purpose**: Use subdirectories like `databases/` and `apis/`

## Examples

### Project Setup

```bash
# Create project directory
mkdir my_project && cd my_project

# Initialize toy_api
toy_api init

# Create API config
cat > toy_api_config/dev_api.yaml <<EOF
name: dev-api
port: 3000
routes:
  - route: "/test"
    methods: ["GET"]
    response: {"status": "ok"}
EOF

# Start API
toy_api start dev_api
```

### Integration Testing

```bash
# Project structure
integration_tests/
├── toy_api_config/
│   ├── mock_api_v1.yaml
│   ├── mock_api_v2.yaml
│   └── databases/
│       └── test_data.yaml
└── test_suite.py

# Start mocks
toy_api start mock_api_v1 &
toy_api start mock_api_v2 --port 4000 &

# Generate test data
toy_api table test_data

# Run tests
python test_suite.py
```

## See Also

- [API Configuration](API-Configuration) - Configuring API servers
- [Table Generation Syntax](Table-Generation-Syntax) - Table configuration
- [CLI Reference](CLI-Reference) - Command-line interface
