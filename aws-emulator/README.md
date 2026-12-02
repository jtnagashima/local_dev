# AWS Emulator
What it does: creates a local endpoint that simulates interactions with AWS. 
Website: https://docs.aws.amazon.com/emulator/latest/userguide/cli-reference.html

Example: 
```
$aws s3 mb s3://demo
> make_bucket: demo
$echo hello | aws s3 cp - s3://demo/hello.txt
$aws s3 ls s3://demo
> 2026-12-02 00:04:50          6 hello.txt
```

## How its used here.
- `just setup` initiates the emulator and creates an s3 bucket used for terraform state.
- practice creating AWS resources.