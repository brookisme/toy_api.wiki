# API Configuration

Complete guide to configuring Toy API servers.

## Basic Configuration

Create a YAML file defining your API:

```yaml
name: my-api
description: Simple test API
port: 1234

routes:
  - route: "/"
    methods: ["GET"]
    response: "api_info"

  - route: "/users"
    methods: ["GET"]
    response: "user_list"

  - route: "/users/{{user_id}}"
    methods: ["GET"]
    response: "user_detail"
```

## Port Management

### Fixed Port

Specify a port in the config:

```yaml
port: 5000
```

### Command Line Override

```bash
toy-api start my_config --port 8080
```

### Auto-Selection

If the configured port is in use, Toy API automatically selects the next available port:

```
Config port 5000 is in use. Auto-selected port 5001.
```

The auto-selection starts from `config_port + 1` and scans sequentially.

## Response Types

Available built-in response generators:

| Response Type | Description | Example Output |
|--------------|-------------|----------------|
| `api_info` | API metadata | `{"name": "...", "routes": [...]}` |
| `user_list` | List of users | `[{"user_id": 1, "name": "Alice"}, ...]` |
| `user_detail` | Single user | `{"user_id": "123", "name": "User 123"}` |
| `user_profile` | User profile | `{"user_id": "123", "bio": "..."}` |
| `user_permissions` | Permissions | `{"user_id": "123", "permissions": [...]}` |
| `user_settings` | Settings | `{"user_id": "123", "theme": "dark"}` |
| `user_posts` | User's posts | `{"user_id": "123", "posts": [...]}` |
| `post_list` | List of posts | `[{"post_id": 1, "title": "..."}, ...]` |
| `post_detail` | Single post | `{"post_id": "456", "title": "..."}` |
| `health_check` | Health status | `{"status": "ok"}` |
| `admin_dashboard` | Admin view | `{"admin": true, "stats": {...}}` |
| `admin_detail` | Admin info | `{"admin_id": "789"}` |
| `admin_dangerous` | Warning response | `{"warning": "dangerous operation"}` |
| `system_config` | System config | `{"system_id": "...", "config": {...}}` |

### Route Parameters

Use double curly braces for URL parameters:

```yaml
routes:
  - route: "/users/{{user_id}}"
    methods: ["GET"]
    response: "user_detail"
```

Parameters are automatically passed to response generators.

### Object-Based Responses (NEW!)

Use object definitions for API responses:

```yaml
routes:
  - route: "/users/{{user_id}}"
    methods: ["GET"]
    response: "core.user"  # Use built-in user object

  - route: "/posts/{{post_id}}"
    methods: ["GET"]
    response: "core.post"  # Use built-in post object

  - route: "/premium/users/{{user_id}}"
    methods: ["GET"]
    response: "custom.premium_user"  # Use custom object
```

**Built-in objects** (from `config/objects/core.yaml`):
- `core.user` - Basic user data
- `core.user_profile` - Extended user profile
- `core.user_permissions` - User permissions
- `core.post` - Blog post data
- `core.health_check` - Health check response
- `core.api_info` - API metadata

**Custom objects** from `toy_api_config/objects/*.yaml`:
```yaml
# toy_api_config/objects/custom.yaml
premium_user:
  user_id: UNIQUE[int]
  name: NAME
  email: str
  subscription_tier: CHOOSE[[premium, enterprise]]
  credits: int
```

Then reference in API:
```yaml
routes:
  - route: "/premium/{{user_id}}"
    response: "custom.premium_user"
```

**Benefits**:
- Same objects used in tables and API responses
- Consistent data structure
- Override with URL parameters (e.g., `user_id` from route)
- Fallback to legacy response types for compatibility

## Multiple HTTP Methods

Define multiple methods per route:

```yaml
routes:
  - route: "/users/{{user_id}}"
    methods: ["GET", "PUT", "DELETE"]
    response: "user_detail"
```

## Custom Responses

### Static JSON Response

```yaml
routes:
  - route: "/status"
    methods: ["GET"]
    response:
      status: "operational"
      version: "1.0"
      uptime: 12345
```

### List Response

```yaml
routes:
  - route: "/colors"
    methods: ["GET"]
    response:
      - red
      - green
      - blue
```

### Dynamic Response with Variables

Response generators can use route parameters:

```yaml
routes:
  - route: "/users/{{user_id}}/posts"
    methods: ["GET"]
    response: "user_posts"  # Automatically receives user_id
```

The response will include the parameter:
```json
{
  "user_id": "123",
  "posts": [...]
}
```

## Versioned APIs

Support multiple API versions using subdirectories:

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

## Complete Example

```yaml
name: comprehensive-api
description: Full-featured test API
host: 0.0.0.0
port: 8080

routes:
  # Root endpoint
  - route: "/"
    methods: ["GET"]
    response: "api_info"

  # User management
  - route: "/users"
    methods: ["GET", "POST"]
    response: "user_list"

  - route: "/users/{{user_id}}"
    methods: ["GET", "PUT", "DELETE"]
    response: "user_detail"

  - route: "/users/{{user_id}}/profile"
    methods: ["GET"]
    response: "user_profile"

  - route: "/users/{{user_id}}/permissions"
    methods: ["GET"]
    response: "user_permissions"

  # Posts
  - route: "/posts"
    methods: ["GET"]
    response: "post_list"

  - route: "/posts/{{post_id}}"
    methods: ["GET"]
    response: "post_detail"

  # Custom static response
  - route: "/version"
    methods: ["GET"]
    response:
      version: "1.0.0"
      api_name: "comprehensive-api"

  # Health check
  - route: "/health"
    methods: ["GET"]
    response: "health_check"
```

## See Also

- [Configuration Discovery](Configuration-Discovery) - How Toy API finds configs
- [CLI Reference](CLI-Reference) - Command-line options
- [Main README](https://github.com/yourusername/toy_api) - Quick start guide
