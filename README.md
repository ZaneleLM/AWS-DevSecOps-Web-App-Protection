# AWS-DevSecOps-Web-App-Protection

## Technology Stack

## Objective
The goal of this project is to deploy a web application securely and to automate the security checks through a secure, automated end-to-end solution.
Prior to deploying the AWS infrastructure using terraform (IAC), I started with ClickOps in the AWS Console before deploying the infrastructure through IAC. This method helped me understand how the various AWS resources (i.e. VPC, ECS IAM) connect.
To ensure that terraform changes contained the changes I expected. I followed this workflow: terraform validate → terraform plan → terraform apply
Changes were committed gradually rather than bundled into huge commits to keep the Git history readable and made troubleshooting easier. 

# (add a screenshot of the app- make sure its sits at my custom url)

## Application Containerisation


## Containerisation
I opted for a multi-stage build for this project for operational and security reasons. A multi-stage build allows me to include runtime artifacts to ships resulting in a small image size and from a security perspective, the attack surface is reduced (by what number- compare dependencies in single stage to multistage) because to tools used in the build do not reach the final image. Furthermore, I also opted for a Distroless image for its smaller attack surface and cleaner scan results at runtime. Distroless images do not have a shell, package manager or any coreutils meaning that attackers will not be able to use these tools to compromise a system. CVE counts roughly scale with the number of installed packages, distroless python images typically contain a handful (find exact number or rephrase) to a dozen packages. Subsequently, Distroless will report fewer findings, allowing my me to focus on triaging real vulnerabilities rather than being overwhelmed with a flood of low-priority OS package CVEs. As Distroless images are lean, my application size will be significantly smaller than slim variants which results in faster ECR pushes, faster ECR pulls ans less disk usage.
# add screenshots but redact my username)
