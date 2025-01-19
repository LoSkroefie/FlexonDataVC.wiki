# Data Format

## Supported Types

FlexonDataVC supports the following data types:

| Type | Description | Example |
|------|-------------|---------|
| int | 32-bit integer | 42 |
| long | 64-bit integer | 123456789 |
| float | Single-precision float | 3.14 |
| double | Double-precision float | 3.14159265359 |
| string | Text string | "Hello" |
| datetime | Date and time | "2025-01-19T10:28:50" |
| bool | Boolean | true/false |

## File Format

### Dataset Structure
```json
{
  "schema": {
    "ID": "int",
    "Name": "string",
    "Value": "double",
    "Date": "datetime",
    "Active": "bool"
  },
  "data": [
    [1, "Test1", 10.5, "2025-01-19T10:28:50", true],
    [2, "Test2", 20.7, "2025-01-19T10:28:51", false]
  ]
}
```

### Version File Structure
```
[Header Section]
- Version number
- Timestamp
- Commit message
- Schema hash

[Schema Section]
- Column names
- Data types
- Constraints

[Data Section]
- Compressed rows
- Type information
- Validation data

[Delta Section]
- Added rows
- Removed rows
- Modified rows
```

## Binary Format

### Header Format
```
4 bytes: Magic number (0x44415447)
4 bytes: Version number
8 bytes: Timestamp
4 bytes: Message length
N bytes: Message
4 bytes: Schema length
N bytes: Schema
```

### Data Format
```
4 bytes: Row count
For each row:
  4 bytes: Row length
  For each column:
    1 byte:  Type identifier
    N bytes: Value
```

## Validation Rules

1. **Schema Validation**
   - All columns must have valid types
   - Column names must be unique
   - Types must be supported

2. **Data Validation**
   - Values must match schema types
   - Required fields must be present
   - Data must be properly formatted

3. **Format Validation**
   - File must be valid JSON
   - Schema must be complete
   - Data must match schema

## Best Practices

1. **Schema Design**
   - Use appropriate types
   - Keep names descriptive
   - Document constraints

2. **Data Organization**
   - Consistent formatting
   - Logical structure
   - Clear naming

3. **Version Management**
   - Regular commits
   - Clear messages
   - Proper validation

## Examples

### CSV Input
```csv
ID,Name,Value,Date,Active
1,Test1,10.5,2025-01-19,true
2,Test2,20.7,2025-01-19,false
```

### JSON Output
```json
{
  "schema": {
    "ID": "int",
    "Name": "string",
    "Value": "double",
    "Date": "datetime",
    "Active": "bool"
  },
  "data": [
    [1, "Test1", 10.5, "2025-01-19T00:00:00", true],
    [2, "Test2", 20.7, "2025-01-19T00:00:00", false]
  ]
}
```
