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
