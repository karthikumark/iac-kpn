# Contributing to Infrastructure as Code - KPN

Thank you for your interest in contributing to the KPN Infrastructure as Code project! We welcome contributions that help improve our infrastructure automation framework.

## Code of Conduct

We are committed to providing a welcoming and inclusive environment. All contributors must:
- Treat others with respect and professionalism
- Provide constructive feedback
- Report security issues confidentially
- Follow all contribution guidelines

## Getting Started

### Prerequisites

- Terraform 1.0+
- Azure CLI
- Git
- Basic understanding of Azure and Terraform

### 1. Fork the Repository

```bash
git clone https://github.com/your-username/InfraAsCodeKPN.git
cd InfraAsCodeKPN
```

### 2. Create a Feature Branch

```bash
git checkout -b feature/description

# Branch naming conventions:
# feature/name        - new features
# bugfix/name         - bug fixes
# docs/name           - documentation
# module/name         - new modules
# refactor/name       - code improvements
```

### 3. Make Your Changes

Follow Terraform and Azure best practices:
- Keep modules focused and reusable
- Use consistent variable naming
- Add comprehensive comments
- Maintain security standards

### 4. Test Thoroughly

```bash
# Validate syntax
terraform validate

# Format code
terraform fmt -recursive

# Plan changes
terraform plan -var-file="dev.tfvars"

# Test in dev environment
terraform apply -var-file="dev.tfvars"

# Verify resources
az resource list -g <resource-group>
```

### 5. Commit and Push

```bash
git add .
git commit -m "Clear, descriptive commit message"
git push origin feature/description
```

### 6. Create Pull Request

Submit PR with:
- Clear title and description
- Related issues reference
- Testing performed
- Any deployment notes

## Code Standards

### Terraform Style

```hcl
# Use terraform fmt for formatting
terraform fmt -recursive

# Follow consistent structure:
# 1. Provider/version info
# 2. Data sources
# 3. Resources (main resources first, then supporting)
# 4. Outputs

# Example resource
resource "azurerm_resource_group" "main" {
  name     = "rg-${var.project}-${var.environment}"
  location = var.location
  
  tags = merge(
    local.common_tags,
    {
      "CreatedBy"  = "terraform"
      "Environment" = var.environment
    }
  )
}
```

### Variable Conventions

```hcl
# Use descriptive, lowercase names with underscores
variable "environment_name" {
  type        = string
  description = "Environment name (dev, tst, acc, prd)"
  validation {
    condition     = contains(["dev", "tst", "acc", "prd"], var.environment_name)
    error_message = "Environment must be dev, tst, acc, or prd."
  }
}

variable "vm_count" {
  type        = number
  description = "Number of VMs to create"
  default     = 1
  
  validation {
    condition     = var.vm_count > 0 && var.vm_count <= 100
    error_message = "VM count must be between 1 and 100."
  }
}
```

### Module Structure

```
modules/component/
├── main.tf           # Resource definitions
├── variables.tf      # Input variables
├── outputs.tf        # Output values
├── locals.tf         # Local values (optional)
├── versions.tf       # Version constraints
└── README.md         # Module documentation
```

### Documentation

```hcl
# Add comments for complex logic
resource "azurerm_key_vault" "vault" {
  # Use premium for production workloads
  sku_name = "premium"
  
  # Enable soft delete to prevent accidental deletion
  soft_delete_retention_days = 7
  
  tags = local.common_tags
}
```

## Security Requirements

### Secret Management

- ❌ Never commit `.tfvars` files with secrets
- ✅ Use Azure Key Vault for sensitive data
- ✅ Add `*.tfvars` to `.gitignore`
- ✅ Use managed identities for authentication
- ✅ Review all variable files before committing

### Access Control

- Implement least privilege RBAC
- Document access requirements
- Use service principals for CI/CD
- Review security implications

### Code Review Security

Reviewers will check:
- No hardcoded credentials
- Appropriate encryption
- Access controls properly configured
- Compliance with policies

## Testing Requirements

### Local Testing

```bash
# Validate all modules
for dir in modules/*/; do
  echo "Testing $dir"
  terraform -chdir="$dir" validate
  terraform -chdir="$dir" fmt -check
done

# Test in development environment
terraform plan -var-file="dev.tfvars"
terraform apply -var-file="dev.tfvars"
```

### Pipeline Testing

- Automated validation in CI/CD
- Plan review required
- Optional: Apply to test environment
- Documentation verification

## Pull Request Process

### Before Submission

- ✅ All tests pass
- ✅ Code formatted with `terraform fmt`
- ✅ No sensitive data in commits
- ✅ Documentation updated
- ✅ Comments added for complexity

### PR Template

```markdown
## Description
What does this PR accomplish?

## Type of Change
- [ ] New module
- [ ] Feature enhancement
- [ ] Bug fix
- [ ] Documentation update
- [ ] Dependency update

## Related Issues
Closes #(issue number)

## Testing
- [ ] Tested in dev environment
- [ ] Plan output reviewed
- [ ] Security reviewed
- [ ] No breaking changes

## Checklist
- [ ] Updated README/documentation
- [ ] Added comments for complex code
- [ ] No secrets committed
- [ ] Followed code standards
- [ ] Tested across environments

## Screenshots/Plan Output
Include relevant terraform plan output
```

## Module Development

### Creating New Modules

```hcl
# 1. Create module directory
mkdir -p modules/new_component

# 2. Create main.tf with resources
# 3. Create variables.tf with inputs
# 4. Create outputs.tf with outputs
# 5. Create README.md with documentation

# Module example structure
module "storage_account" {
  source = "./modules/storage/storage-account"
  
  storage_account_name      = "sa${var.project}${var.environment}"
  resource_group_name       = azurerm_resource_group.main.name
  location                  = azurerm_resource_group.main.location
  account_tier              = "Standard"
  account_replication_type  = "GRS"
  
  tags = local.common_tags
}
```

### Module Documentation

Include in README.md:
- Module description
- Usage examples
- Input variables
- Output values
- Required providers
- Module dependencies

## Deployment Changes

### Environment Promotion

Changes should be tested in order:
1. **DEV**: Initial testing
2. **TST**: Extended testing
3. **ACC**: Acceptance testing
4. **PRD**: Production deployment

### Deployment Checklist

- [ ] Tested in lower environments
- [ ] Backup created (if applicable)
- [ ] Change window scheduled (for production)
- [ ] Rollback plan documented
- [ ] Stakeholders notified

## Common Contributions

### Adding a New Module

```bash
# Create module structure
mkdir -p modules/category/new_module
cd modules/category/new_module

# Create files
touch main.tf variables.tf outputs.tf README.md
```

### Improving Existing Module

- Enhance functionality
- Add input validation
- Improve documentation
- Optimize performance
- Increase security

### Documentation Updates

- Add examples
- Clarify instructions
- Update diagrams
- Fix errors
- Add missing information

## Review Process

1. **Automated Checks**
   - Syntax validation
   - Format checking
   - Security scanning

2. **Maintainer Review**
   - Code quality
   - Standards compliance
   - Security review
   - Architecture alignment

3. **Approval & Merge**
   - Address feedback
   - Final approval
   - Merge to main

## Development Workflow Example

```bash
# 1. Create feature branch
git checkout -b feature/add-backup-module

# 2. Create module
mkdir -p modules/backup/backup-policy
cd modules/backup/backup-policy
touch main.tf variables.tf outputs.tf README.md

# 3. Implement module
# ... write Terraform code ...

# 4. Test locally
terraform validate
terraform fmt -recursive

# 5. Commit changes
git add .
git commit -m "feat: Add backup policy module

- Creates Azure backup policies
- Supports multiple resource types
- Includes retention configuration"

# 6. Push and create PR
git push origin feature/add-backup-module
# Create PR on GitHub
```

## Recognition

Contributors are:
- Added to CONTRIBUTORS.md
- Credited in release notes
- Recognized in documentation
- Acknowledged as project supporters

## Resources

- [Terraform Documentation](https://www.terraform.io/docs/)
- [Azure Provider Docs](https://registry.terraform.io/providers/hashicorp/azurerm/latest)
- [Terraform Best Practices](https://www.terraform.io/docs/cloud/recommended-practices/)
- [Azure Architecture Center](https://docs.microsoft.com/en-us/azure/architecture/)

## Questions or Issues?

- Review existing issues
- Check documentation
- Open a discussion issue
- Contact maintainers

## License

By contributing, you agree your contributions are licensed under the MIT License.

---

Thank you for contributing to make KPN's infrastructure better! 🚀
