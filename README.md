# Clanker Registry Template 🛠️

A template repository for creating your own private Clanker tool registry. This template provides all the infrastructure needed to host, build, and distribute Clanker tools through a decentralized registry system.

## 🚀 Quick Start

### Using This Template

1. **Create Your Registry**
   - Click "Use this template" on GitHub
   - Choose a name for your registry repository  
   - Set repository visibility (public or private)

2. **Configure GitHub Authentication** (for private repos)
   ```bash
   # Ensure GitHub CLI is authenticated
   gh auth login
   
   # Add your registry to Clanker
   clanker --add-repository https://github.com/your-org/your-registry
   ```

3. **Submit Your First Tool**
   - Go to Issues → New Issue → Tool Submission
   - Fill in your tool's repository URL and description
   - The automated pipeline will handle the rest!

## 📦 Features

- **Automated CI/CD Pipeline**: Automatic tool building, validation, and publishing
- **Private Repository Support**: Works with both public and private repositories
- **Security Scanning**: Built-in security checks for submitted tools  
- **Version Management**: Automatic versioning and dependency resolution
- **Multiple Upstreams**: Support for waterfall/cascading repository priorities

## 🔧 Repository Structure

```
your-registry/
├── .github/
│   ├── workflows/
│   │   ├── tool-submission.yml    # Main submission pipeline
│   │   └── create-tool-pr.yml     # PR creation workflow
│   ├── ISSUE_TEMPLATE/
│   │   └── tool_submission.yml    # Tool submission template
│   └── PULL_REQUEST_TEMPLATE/
│       └── tool_submission.md      # PR template
├── scripts/
│   ├── build-tool.js              # Tool bundling script
│   ├── validate-tool.js           # Validation script
│   ├── generate-registry.js       # Registry index generator
│   └── test-integration.js        # Integration testing
├── tools/                         # Published tools (auto-generated)
├── templates/                     # Tool templates
└── registry.json                  # Registry index (auto-generated)
```

## 🔐 Private Repository Setup

### Prerequisites

1. **GitHub CLI Authentication**
   ```bash
   # Install GitHub CLI if needed
   brew install gh  # macOS
   # or visit: https://cli.github.com/
   
   # Authenticate
   gh auth login
   ```

2. **Configure Clanker**
   ```bash
   # Add your private registry
   clanker --add-repository https://github.com/your-org/private-registry
   
   # List configured repositories  
   clanker --list-repositories
   ```

### GitHub Token Configuration

For the automated workflows to work with private repositories:

1. Create a Personal Access Token:
   - Go to GitHub Settings → Developer settings → Personal access tokens
   - Create a token with `repo`, `workflow`, and `write:packages` permissions

2. Add as Repository Secret:
   - Go to your registry repository → Settings → Secrets
   - Add `BOT_TOKEN` with your PAT value

## 📝 Submitting Tools

### Via GitHub Issues (Recommended)

1. Navigate to Issues → New Issue
2. Select "Tool Submission" template
3. Fill in:
   - **Repository URL** (required)
   - **Description** (required)
   - Other fields are optional

The automated pipeline will:
- Clone your tool repository
- Build and bundle the tool
- Validate format and security
- Create a PR for review
- Update the registry index upon merge

### Tool Requirements

Your tool repository must have:
- `package.json` with Clanker configuration
- Entry point (`src/index.ts` or as specified in `main`)
- Tool exports: `id`, `name`, `description`, `execute`

Example `package.json`:
```json
{
  "name": "@your-org/tool-name",
  "version": "1.0.0",
  "description": "Tool description",
  "main": "src/index.ts",
  "clanker": {
    "category": "Utility",
    "capabilities": ["FileRead", "FileWrite"],
    "tags": ["productivity", "automation"],
    "minVersion": "0.1.33"
  },
  "peerDependencies": {
    "@ziggler/clanker": "*"
  }
}
```

## 🔄 Installing Tools

### From Public Registry
```bash
clanker install org/tool-name
```

### From Private Registry
```bash
# Ensure you're authenticated with GitHub CLI
gh auth status

# Install tool (Clanker will use gh auth for private repos)
clanker install org/tool-name
```

### Specific Versions
```bash
clanker install org/tool-name@1.0.0
clanker install org/tool-name@latest
```

## 🏗️ Customization

### Modify Validation Rules

Edit `scripts/validate-tool.js` to customize:
- Required files
- Security patterns
- Dependency restrictions
- Naming conventions

### Adjust Build Process

Edit `scripts/build-tool.js` to modify:
- Bundle format
- External dependencies
- Metadata extraction
- Output structure

### Update Workflows

Modify `.github/workflows/` files to:
- Add additional checks
- Integrate with external services
- Customize notifications
- Change approval process

## 🔍 Security Considerations

- All tools undergo automated security scanning
- Dependencies are audited for vulnerabilities
- Dangerous patterns are detected and blocked
- Submissions require maintainer approval

### Security Checks
- npm audit for dependency vulnerabilities
- Pattern matching for dangerous code
- Capability verification
- Network access validation

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for:
- Development setup
- Testing procedures
- Code standards
- Review process

## 📚 Advanced Configuration

### Multiple Upstreams

Configure Clanker to check multiple registries:
```bash
# Add registries in priority order
clanker --add-repository https://github.com/org1/registry1
clanker --add-repository https://github.com/org2/registry2

# Tools are resolved in order (waterfall)
```

### Custom Categories

Define your own tool categories in validation:
```javascript
// scripts/validate-tool.js
const VALID_CATEGORIES = ['Custom1', 'Custom2', ...];
```

## 🆘 Troubleshooting

### Authentication Issues
```bash
# Verify GitHub CLI auth
gh auth status

# Refresh authentication
gh auth refresh
```

### Tool Not Found
```bash
# Update registry cache
clanker --refresh-cache

# Check repository order
clanker --list-repositories
```

## 📜 License

This template is MIT licensed. Individual tools may have their own licenses.

## 🔗 Resources

- [Clanker Documentation](https://github.com/ziggle-dev/clanker)
- [Tool Development Guide](https://github.com/zigglers/rachet)
- [GitHub CLI Documentation](https://cli.github.com/)

---

*Created with ❤️ for the Clanker ecosystem*