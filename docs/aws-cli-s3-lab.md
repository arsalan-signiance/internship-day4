# Lab 1 - AWS CLI S3 Practice

## Commands used
```bash
aws sts get-caller-identity

aws s3 mb s3://my-cli-practice-bucket-arsalan

echo "hello aws cli" > test.txt
aws s3 cp test.txt s3://my-cli-practice-bucket-arsalan

aws s3 ls s3://my-cli-practice-bucket-arsalan

aws s3 cp s3://my-cli-practice-bucket-arsalan/test.txt .

aws s3 rm s3://my-cli-practice-bucket-arsalan/test.txt
aws s3 rb s3://my-cli-practice-bucket-arsalan
```
## Notes
- Bucket name must be globally unique
- Cleanup done to avoid unnecessary charges
