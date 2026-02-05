# Lab 2 - AWS CLI IAM Practice

## Commands used
```bash
aws iam list-users

aws iam create-user --user-name arsalan-cli

aws iam attach-user-policy --user-name arsalan-cli 
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
```
## Notes
- Admin policy used only for lab learning.
- In production: enforce least-privilege permissions.
