# Terraform Workflow Answers

## 1. What is the Terraform state file used for?
It keeps track of created infrastructure and maps real resources to configuration.

## 2. Why is storing state locally risky?
It causes conflicts, inconsistency, and security risks in team environments.

## 3. What is a remote backend?
A shared storage location (like S3) for Terraform state files.

## 4. Example backend block
terraform {
  backend "s3" {
    bucket         = "my-terraform-state-bucket"
    key            = "terraform/state.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}