# Terraform Project - Claude Settings

## Quick Reference
- Format: `terraform fmt -recursive`
- Validate: `terraform validate`
- Plan: `terraform plan -out=tfplan`
- Security: `tfsec .`

## Project Structure
```
modules/{vpc,eks,rds}/   # Reusable modules
envs/{dev,staging,prod}/ # Environment configs
global/{iam,dns}/        # Global resources
```

## CRITICAL Rules

1. **State Backend** - Verify: `grep "backend" envs/*/backend.tf`
   ```hcl
   backend "s3" {
     bucket         = "company-terraform-state"
     encrypt        = true
     dynamodb_table = "terraform-state-lock"
   }
   ```

2. **Sensitive Variables** - Verify: `grep "sensitive" variables.tf`
   ```hcl
   variable "db_password" {
     type      = string
     sensitive = true
   }
   ```

3. **No Hardcoded Secrets** - Verify: `grep -r "password\s*=" .`
   ```hcl
   # Use Secrets Manager
   data "aws_secretsmanager_secret_version" "db" {
     secret_id = "prod/db/password"
   }
   ```

## Common Mistakes

| Mistake | Correct | Verify |
|---------|---------|--------|
| `Action: "*"` | Specific actions | `grep 'Action.*\*'` |
| `0.0.0.0/0` ingress | Restricted CIDR | `grep "0.0.0.0/0"` |
| No encryption | Enable KMS | `grep "encrypted"` |
| No variable validation | Add validation block | `grep "validation"` |
| No state locking | Use DynamoDB | Check backend.tf |

## Skills Reference
아래 skill 과 Commands 의 command 는 plugin 으로 설치했을 때의 호출명이다. 필요한 plugin: `infra` (`/plugin install infra@ress` 처럼 설치). 프로젝트에 복사해 쓰면 접두사 없이 부른다(`/terraform-modules`).

- `/infra:terraform-modules` - Module development patterns
- `/infra:terraform-security` - Security best practices

## Commands
- `/infra:terraform-plan-review` - Analyze terraform plan
- `/infra:terraform-security-check` - tfsec security scan
- `/infra:terraform-module-gen` - Generate module scaffold
- `/infra:terraform-validate` - Best practice validation

---
*Applies with global CLAUDE.md settings*
