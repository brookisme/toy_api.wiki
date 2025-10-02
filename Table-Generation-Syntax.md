# Table Generation Syntax

Complete reference for Toy API table generation DSL.

## Data Types

Basic data types for column definitions:

- `str` - Random string
- `int` - Random integer (0-1000)
- `float` - Random float (0-1000)
- `bool` - Random boolean

## Verbs

### UNIQUE - Generate unique values

Generate unique sequential or distinct values:

```yaml
id: UNIQUE[int]      # 1000, 1001, 1002, ...
code: UNIQUE[str]    # unique_0000, unique_0001, ...
```

### CHOOSE - Select from list or range

Select random values from options or ranges:

```yaml
city: CHOOSE[[NYC, LA, SF]]              # Random city
age: CHOOSE[[21-89]]                     # Random age 21-89
tags: CHOOSE[[a, b, c, d]][[2]]         # Exactly 2 tags
items: CHOOSE[[1-100]][[5]]             # 5 random numbers
random: CHOOSE[[x, y, z]][[n]]          # 1-3 items (variable count)
```

## Constants

Pre-defined constants for realistic test data.

### Singular (single value)

Returns one random value:
- `FIRST_NAME` - Random first name
- `LAST_NAME` - Random last name
- `LOCATION` - Random city/location
- `PERMISSION` - Random permission string
- `THEME` - Random theme name
- `LANGUAGE` - Random programming language
- `POST_TAG` - Random blog post tag
- `JOB` - Random job title

### Plural (list of values)

Returns multiple values:
- `FIRST_NAMES` - List of first names
- `LAST_NAMES` - List of last names
- `LOCATIONS` - List of locations
- `PERMISSIONS` - List of permissions
- `THEMES` - List of themes
- `LANGUAGES` - List of languages
- `POST_TAGS` - List of post tags
- `JOBS` - List of job titles

### With Count

Specify exact or variable count:

```yaml
tags: POST_TAGS[3]          # Exactly 3 tags
perms: PERMISSIONS[n]       # 1 to all permissions
items: LANGUAGES[5]         # Exactly 5 languages
```

### Special Constants

```yaml
name: NAME                  # Full name (first + last)
names: NAMES                # List of full names
```

## Shared Data

Share column values across multiple tables:

```yaml
shared:
  user_id[[10]]: UNIQUE[int]           # 10 unique user IDs
  region_name: CHOOSE[[East, West]][[1]]  # One region name

tables:
  users[[10]]:
    user_id: [[user_id]]               # Reference shared user_id
    name: NAME
    region: [[region_name]]

  permissions:
    user_id: [[user_id]]               # Same user IDs
    access_level: CHOOSE[[1-5]]
```

## Config Variables

Define variables for reuse:

```yaml
config:
  NB_USERS: 100
  NB_POSTS: 500

tables:
  users[[NB_USERS]]:
    id: UNIQUE[int]
    name: NAME

  posts[[NB_POSTS]]:
    post_id: UNIQUE[int]
    user_id: CHOOSE[[1000-1099]]  # Matches user IDs
    title: str
```

## Object-Based Data Generation (NEW!)

Define reusable object templates for cleaner, more maintainable configurations.

### Defining Objects

Create object definitions in `config/objects/` or `toy_api_config/objects/`:

```yaml
# config/objects/my_objects.yaml
user:
  user_id: UNIQUE[int]
  name: NAME
  email: str
  username: str
  active: bool

premium_user:
  user_id: UNIQUE[int]
  name: NAME
  email: str
  subscription_tier: CHOOSE[[basic, premium, enterprise]]
  credits: int
  joined_date: DATE
```

### Using Objects in Tables

Reference objects with the `object` key:

```yaml
tables:
  # Basic object reference
  users[[10]]:
    object: "my_objects.user"

  # Object with field override
  users_with_region[[10]]:
    object: "my_objects.user"
    user_id: [[shared_user_id]]  # Override to use shared data

  # Object with field extension
  premium_users[[5]]:
    object: "my_objects.premium_user"
    referral_code: UNIQUE[str]     # Add new field
    region: LOCATION                # Add another field
```

### Built-in Core Objects

Toy API includes built-in objects in `config/objects/core.yaml`:

| Object | Description |
|--------|-------------|
| `core.user` | Basic user (id, name, email, username, active) |
| `core.user_profile` | Extended profile (bio, location, followers, etc.) |
| `core.user_permissions` | User permissions and role |
| `core.user_settings` | User preferences (theme, language, etc.) |
| `core.post` | Blog post (title, content, tags, etc.) |
| `core.admin` | Admin user with elevated permissions |
| `core.health_check` | Health check response |

### Example with Objects

```yaml
config:
  NB_USERS: 10
  NB_POSTS: 30

shared:
  user_id[[NB_USERS]]: UNIQUE[int]

tables:
  # Use built-in core.user object
  users[[NB_USERS]]:
    object: "core.user"
    user_id: [[user_id]]  # Override with shared ID

  # Use built-in core.post object with extension
  posts[[NB_POSTS]]:
    object: "core.post"
    author_id: CHOOSE[[user_id]]  # Add author reference
    created_date: DATE             # Add creation date

  # Old explicit syntax still works!
  user_permissions:
    user_id: [[user_id]]
    permission_name: PERMISSION
    granted_date: DATE
```

### Benefits

- **DRY Principle**: Define once, use everywhere
- **Consistency**: Same structure across tables and APIs
- **Maintainability**: Update object definition, all usages updated
- **Flexibility**: Override or extend as needed
- **Backward Compatible**: Old syntax still works perfectly

## Complete Example

```yaml
config:
  NB_USERS: 10
  NB_REGIONS: 3

shared:
  user_id[[NB_USERS]]: UNIQUE[int]
  region_name: CHOOSE[[Atlanta, SF, NYC]][[NB_REGIONS]]

tables:
  users[[NB_USERS]]:
    user_id: [[user_id]]
    age: CHOOSE[[21-89]]
    name: NAME
    job: JOB
    active: bool
    region: [[region_name]]

  permissions:
    user_id: [[user_id]]
    permissions: PERMISSIONS[n]
    level: CHOOSE[[1-5]]

  regions[[NB_REGIONS]]:
    region_name: [[region_name]]
    area: CHOOSE[[1000-9000]]
    timezone: CHOOSE[[EST, PST, MST]]
```

## Output Formats

Generate tables in multiple formats:

```bash
# Parquet (default)
toy_api table db1

# CSV
toy_api table db1 --type csv

# JSON
toy_api table db1 --type json

# Line-delimited JSON
toy_api table db1 --type ld-json
```
