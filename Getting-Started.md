# Getting Started

## Quick Start

1. Initialize a repository:
```bash
datagit init
```

2. Add a dataset:
```bash
datagit add dataset.csv
```

3. Commit changes:
```bash
datagit commit -m "Initial dataset"
```

## Basic Workflow

### 1. Repository Initialization
Creates a new `.datagit` directory to store versions:
```bash
datagit init
```

### 2. Adding Datasets
Stage a dataset for versioning:
```bash
datagit add path/to/dataset.csv
```

### 3. Committing Changes
Save staged changes with a message:
```bash
datagit commit -m "Added sales data for Q1"
```

### 4. Viewing Differences
Compare versions:
```bash
datagit diff 1
```

### 5. Rolling Back
Restore a previous version:
```bash
datagit rollback 1
```

## Example Workflow

```bash
# Initialize a new repository
datagit init

# Add initial dataset
datagit add sales_data.csv

# Commit the dataset
datagit commit -m "Initial sales data"

# Make changes to sales_data.csv
# Add updated dataset
datagit add sales_data.csv

# Commit changes
datagit commit -m "Updated Q2 sales figures"

# View differences
datagit diff 1

# Rollback if needed
datagit rollback 1
```

## Best Practices

1. Use meaningful commit messages
2. Commit frequently
3. Validate data before committing
4. Keep datasets organized
5. Regular backups

## Next Steps

- Read the [Command Reference](Command-Reference) for detailed command usage
- Learn about the [Data Format](Data-Format)
- Review [Best Practices](Best-Practices)
