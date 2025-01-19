# Command Reference

## Core Commands

### init
Initializes a new FlexonDataVC repository.

```bash
datagit init
```

Options: None

### add
Stages a dataset for versioning.

```bash
datagit add <file>
```

Options:
- `<file>`: Path to the dataset file

### commit
Commits staged changes.

```bash
datagit commit -m <message>
```

Options:
- `-m <message>`: Commit message (required)

### diff
Shows differences between versions.

```bash
datagit diff <version>
```

Options:
- `<version>`: Version number to compare against

### rollback
Restores a previous version.

```bash
datagit rollback <version>
```

Options:
- `<version>`: Version number to restore

## Command Details

### init
- Creates `.datagit` directory
- Initializes metadata storage
- Sets up version tracking

Example:
```bash
datagit init
```

### add
- Validates dataset format
- Copies dataset to staging area
- Prepares for commit

Example:
```bash
datagit add data.csv
datagit add path/to/dataset.json
```

### commit
- Saves staged changes
- Creates new version
- Updates metadata

Example:
```bash
datagit commit -m "Added Q1 sales data"
```

### diff
- Shows added rows
- Shows removed rows
- Shows modified rows

Example:
```bash
datagit diff 1
datagit diff 2
```

### rollback
- Restores previous version
- Updates current state
- Preserves history

Example:
```bash
datagit rollback 1
```

## Error Messages

Common error messages and their solutions:

1. "Repository already initialized"
   - Solution: Use existing repository or create in different directory

2. "No file staged for commit"
   - Solution: Use `datagit add` before committing

3. "Version not found"
   - Solution: Check available versions and use valid version number

4. "Invalid dataset format"
   - Solution: Ensure dataset follows supported format
