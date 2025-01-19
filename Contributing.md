# Contributing

## Getting Started

### Setup Development Environment
1. Install prerequisites
   - .NET 6.0 SDK
   - Git
   - Visual Studio or VS Code

2. Clone repository
```bash
git clone https://github.com/LoSkroefie/FlexonDataVC.git
cd FlexonDataVC
```

3. Build project
```bash
dotnet build
```

4. Run tests
```bash
dotnet test
```

## Development Workflow

### 1. Create Branch
```bash
git checkout -b feature/your-feature
```

### 2. Make Changes
- Follow coding standards
- Add tests
- Update documentation

### 3. Test Changes
```bash
# Run all tests
dotnet test

# Run specific test
dotnet test --filter "FullyQualifiedName~YourTest"
```

### 4. Submit Changes
1. Commit changes
```bash
git add .
git commit -m "Description of changes"
```

2. Push branch
```bash
git push origin feature/your-feature
```

3. Create pull request

## Coding Standards

### C# Guidelines
- Use PascalCase for types
- Use camelCase for fields
- Add XML documentation
- Follow SOLID principles

### Example
```csharp
/// <summary>
/// Handles dataset operations.
/// </summary>
public class DatasetHandler
{
    private readonly string _repositoryPath;

    /// <summary>
    /// Initializes handler with repository path.
    /// </summary>
    public DatasetHandler(string path)
    {
        _repositoryPath = path;
    }
}
```

## Testing

### Unit Tests
- Test each component
- Cover edge cases
- Mock dependencies
- Clear assertions

### Example Test
```csharp
[Fact]
public void SerializeDeserialize_PreservesData()
{
    // Arrange
    var data = new TestData();

    // Act
    var result = Process(data);

    // Assert
    Assert.Equal(expected, result);
}
```

## Documentation

### Code Documentation
- XML comments
- Method descriptions
- Parameter details
- Return values

### Wiki Documentation
- Clear examples
- Step-by-step guides
- Troubleshooting tips
- Best practices

## Pull Requests

### PR Guidelines
1. Clear description
2. Reference issues
3. Include tests
4. Update docs

### Review Process
1. Code review
2. Test verification
3. Documentation check
4. Final approval

## Release Process

### Version Numbers
- Major.Minor.Patch
- Semantic versioning
- Clear changelog

### Release Steps
1. Version bump
2. Update docs
3. Create tag
4. Push release

## Community

### Communication
- GitHub issues
- Discussions
- Pull requests
- Wiki updates

### Code of Conduct
1. Be respectful
2. Stay professional
3. Help others
4. Follow guidelines
