# AWS Infrastructure as Code (IaC) - Final Project

This project contains Terraform and CloudFormation templates to provision AWS infrastructure components:

- **S3 Buckets**  
  - Terraform: Creates 4 private S3 buckets without public access and versioning enabled (bonus).  
  - CloudFormation: Creates 3 private S3 buckets with PublicAccessBlockConfiguration and versioning enabled (bonus).

- **VPC and EC2 Instances**  
  - Terraform: Sets up a custom VPC and deploys EC2 instances with dynamic variables for AMI ID and instance type. Public IP and SSH (port 22) are enabled.  
  - CloudFormation: Deploys EC2 instance with necessary networking components like Internet Gateway and route tables, outputs public IP.

- **RDS MySQL Database**  
  - Terraform: Creates a MySQL RDS instance (`db.t3.micro`) with database name, username, and password as input variables. Deploys into a dedicated DB subnet group.  
  - CloudFormation: Deploys a MySQL RDS instance with subnet group and security groups configured for public access and MySQL port (3306).

- **Dynamic Configuration**  
  - Uses input variables and parameters to avoid hardcoding values for better flexibility.

- **Backend/State Management**  
  - Terraform state file is stored locally.  
  - CloudFormation stacks are deployed and managed via AWS CLI.

- **GitHub Repository**  
  - This project is hosted at: [https://github.com/Shivansh3634/finalproject-aws-iac](https://github.com/Shivansh3634/finalproject-aws-iac)  
  - Includes Terraform code (`main.tf`, `variables.tf`, `terraform.tfvars`, `backend.tf`) and CloudFormation YAML templates for S3, EC2, and RDS.  
  - Sensitive information (like passwords) are excluded from version control.

---

## Repository Structure

