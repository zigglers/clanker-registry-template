# Contributing to This Registry

Thank you for your interest in contributing tools to this registry!

## Quick Start

1. **Create Your Tool**
   - Use the [tool template](templates/tool-template) as a starting point
   - Ensure your tool follows the Clanker format
   - Test locally with `clanker your-tool-name`

2. **Submit Your Tool**
   - Go to Issues → New Issue → Tool Submission
   - Provide your repository URL and description
   - The automated pipeline will handle the rest

## Tool Requirements

### Required Files
- `package.json` - Tool metadata and configuration
- `README.md` - Documentation and usage examples
- Entry point (`src/index.ts` or as specified)

### Tool Format

Your tool must export an object with these properties:
```typescript
export default {
  id: 'tool-name',
  name: 'Tool Display Name',
  description: 'What this tool does',
  execute: async (args, context) => {
    // Tool implementation
  }
};
```

### Package.json Configuration

```json
{
  "name": "@org/tool-name",
  "version": "1.0.0",
  "clanker": {
    "category": "Utility",
    "capabilities": ["FileRead"],
    "tags": ["keyword1", "keyword2"]
  }
}
```

## Development Workflow

1. **Fork and Clone**
   ```bash
   gh repo fork registry-repo
   git clone your-fork
   ```

2. **Develop Your Tool**
   ```bash
   npm init
   npm install --save-dev @ziggler/clanker
   # Develop your tool
   ```

3. **Test Locally**
   ```bash
   npm link
   clanker your-tool --help
   ```

4. **Submit**
   - Push to your repository
   - Create a tool submission issue

## Code Standards

- Use TypeScript when possible
- Follow existing code style
- Include comprehensive error handling
- Write clear documentation
- Add usage examples

## Review Process

1. Automated validation runs on submission
2. Security scanning checks for vulnerabilities
3. Maintainer reviews code and functionality
4. PR is created and merged upon approval
5. Tool becomes available for installation

## Getting Help

- Check existing tools for examples
- Review the [Clanker documentation](https://github.com/ziggle-dev/clanker)
- Open a discussion issue for questions

Thank you for contributing!