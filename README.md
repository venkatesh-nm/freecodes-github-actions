# Session 06: Docker, Amazon ECR, GitHub OIDC, and ECS Fargate

**FreeCodes In Telugu — GitHub Actions Course**

This repository contains a small Flask application and beginner-friendly GitHub Actions workflows. You will build and test a Docker image, push it to Amazon Elastic Container Registry (ECR), authenticate to AWS with GitHub OpenID Connect (OIDC), and deploy the image to Amazon ECS on AWS Fargate.

> This is an educational lab. AWS resources can incur charges. Delete resources after completing the practice.

## 1. What you will build

```text
Code pushed to GitHub (main)
          |
          v
    GitHub Actions
          |
          v
 GitHub OIDC -> AWS IAM Role
          |
          v
    Build Docker image
          |
          v
   Push image to Amazon ECR
          |
          v
 Register updated ECS task definition
          |
          v
   Update ECS Fargate service
```

### Learning objectives

- Understand Docker's role in CI/CD.
- Read a Dockerfile and `.dockerignore`.
- Build and run a Docker image locally.
- Understand a simple multi-stage Docker build.
- Create an ECR repository and push an image.
- Explain OIDC and why it avoids storing long-lived AWS access keys in GitHub.
- Configure the GitHub OIDC provider and an IAM role.
- Deploy an image to an existing ECS Fargate service.

## 2. Repository structure

```text
session_6/
├── .github/
│   └── workflows/
│       ├── docker-ci.yml
│       └── deploy-ecs.yml
├── app/
│   ├── app.py
│   └── requirements.txt
├── aws/
│   ├── github-actions-trust-policy.json
│   └── github-actions-deploy-policy.json
├── ecs/
│   └── task-definition.json
├── .dockerignore
├── .gitignore
├── Dockerfile
└── README.md
```

## 3. Prerequisites

1. A GitHub account and repository.
2. Docker Desktop (Windows/macOS) or Docker Engine (Linux).
3. An AWS account with permission to create IAM, ECR, ECS, and networking resources.
4. AWS CLI for local ECR testing and resource checks.
5. An ECS cluster and Fargate service in the same AWS Region used by this lab.

The examples use **`ap-south-1` (Mumbai)**. If you use another Region, update all Region-specific values consistently.

## 4. Understand the sample application

The Flask application provides two endpoints:

- `GET /` returns a welcome message.
- `GET /health` returns HTTP 200 and a healthy status.

The application listens on port `5000`. The ECS task definition uses the same container port.

## 5. Docker: build and test locally

### Step 1 — Open a terminal in the repository root

```bash
docker --version
```

Expected result: Docker prints its installed version.

### Step 2 — Build the image

```bash
docker build -t freecodes-session6:local .
```

**Definition:** A Docker image is a packaged, read-only template containing the application, runtime, dependencies, and startup command.

Expected result: Docker completes the build and creates the image tag `freecodes-session6:local`.

### Step 3 — Confirm the image exists

```bash
docker images
```

Look for `freecodes-session6` with the `local` tag.

### Step 4 — Run the container

```bash
docker run -d --name freecodes-session6-container -p 5000:5000 freecodes-session6:local
```

**Definition:** A container is a running instance of an image. `-p 5000:5000` maps port 5000 on your computer to port 5000 inside the container.

### Step 5 — Test the endpoints

Open `http://localhost:5000/` and `http://localhost:5000/health` in a browser, or run:

```bash
curl http://localhost:5000/health
```

Expected response:

```json
{"status":"healthy"}
```

### Step 6 — View logs and stop the container

```bash
docker logs freecodes-session6-container
docker rm -f freecodes-session6-container
```

## 6. Understand the Dockerfile

The Dockerfile uses a **multi-stage build**:

- The `builder` stage installs Python dependencies.
- The `runtime` stage copies the installed dependencies and application into a fresh Python image.
- Temporary build-stage files are not copied into the final runtime image.

A multi-stage build separates build-time work from the final runtime image. It can reduce image size and avoid carrying unnecessary build tools into the runtime image.

### What does `.dockerignore` do?

`.dockerignore` tells Docker which files and folders to exclude from the build context. This example excludes Git metadata, Python cache files, virtual environments, and local environment files.

## 7. Amazon ECR: create a repository and push an image

**Amazon Elastic Container Registry (ECR)** is a managed registry for storing and retrieving container images.

### Step 1 — Choose the AWS Region

In the AWS Console, select **Asia Pacific (Mumbai) — `ap-south-1`**.

### Step 2 — Create the repository

1. Open **Amazon ECR**.
2. Select **Private registry → Repositories**.
3. Choose **Create repository**.
4. Visibility: **Private**.
5. Repository name: `freecodes`.
6. Keep the other settings at their defaults for this learning lab.
7. Choose **Create repository**.

The repository URI has this format:

```text
ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/freecodes
```

Replace `ACCOUNT_ID` with your 12-digit AWS account ID.

### Step 3 — Authenticate Docker to ECR

For a local manual test, configure the AWS CLI for your own AWS identity, then run:

```bash
aws sts get-caller-identity
aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com
```

Replace `ACCOUNT_ID`. The AWS identity used for this local test needs ECR push permissions.

### Step 4 — Tag and push the image

```bash
docker tag freecodes-session6:local ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/freecodes:manual-test
docker push ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/freecodes:manual-test
```

Open the ECR repository in the AWS Console. You should see the `manual-test` image tag.

**Image tag definition:** A tag is a human-readable label attached to an image. The GitHub workflow uses the commit SHA as its tag so each build can be identified.

## 8. GitHub OIDC: understand the authentication

**OpenID Connect (OIDC)** is an identity layer that allows GitHub Actions to request a short-lived identity token. AWS Security Token Service (STS) validates that token and provides temporary AWS credentials through an IAM role.

### Why use OIDC instead of long-lived access keys?

| Long-lived access keys | GitHub OIDC |
|---|---|
| Credentials are stored and rotated by a user | GitHub requests short-lived credentials |
| Keys may remain valid until rotated or disabled | Temporary credentials expire |
| Requires key lifecycle management | No permanent AWS access key is stored in GitHub |

OIDC does not automatically make a pipeline secure. The IAM role must restrict which repository and branch can assume it, and its permissions should be limited to required resources.

### Step 1 — Create the GitHub OIDC identity provider in AWS

1. Open **AWS IAM → Identity providers**.
2. Choose **Add provider**.
3. Provider type: **OpenID Connect**.
4. Provider URL:

```text
https://token.actions.githubusercontent.com
```

5. Audience:

```text
sts.amazonaws.com
```

6. Add the provider.

If this provider already exists in the AWS account, reuse it. Do not create a duplicate.

### Step 2 — Prepare the trust policy

The file `aws/github-actions-trust-policy.json` is a template. Replace `ACCOUNT_ID` in the Federated provider ARN with your AWS account ID.

The example repository and branch condition is:

```text
repo:freecodesintelugu/freecodes-github-actions:ref:refs/heads/main
```

This allows only the `main` branch of that exact repository to assume the role. If you use a different repository, replace the owner, repository, and branch values.

**Important claim-key syntax:** Use `token.actions.githubusercontent.com:aud` and `token.actions.githubusercontent.com:sub`. Do not add a slash before `:aud` or `:sub`.

### Step 3 — Create the deployment role

1. Open **IAM → Roles → Create role**.
2. Select **Custom trust policy** because you are entering the complete JSON trust policy.
3. Replace the editor contents with `aws/github-actions-trust-policy.json`, after updating `ACCOUNT_ID`.
4. Continue to permissions.
5. Attach the deployment permissions policy described below.
6. Role name: `FreeCodesGitHubActionsDeploy`.
7. Review and create the role.

Do not select **AWS service** as the trusted entity. GitHub Actions is an external OIDC identity provider, not an AWS service.

### Step 4 — Add the deployment permissions policy

The file `aws/github-actions-deploy-policy.json` is an example inline permissions policy.

Replace `ACCOUNT_ID` in each ARN with your AWS account ID. Confirm these resource names match your resources:

- ECR repository: `freecodes`
- ECS cluster: `freecodes-session6-cluster`
- ECS service: `freecodes-session6-service`
- ECS task execution role: `FreeCodesEcsTaskExecutionRole`

Attach this policy to `FreeCodesGitHubActionsDeploy`.

The policy grants:
- ECR authorization and image push actions for the specified repository.
- ECS task-definition registration and description.
- Update and describe access for the specified ECS service and cluster.
- Permission to pass only the named ECS task execution role to ECS tasks.

The `Resource: "*"` on `ecr:GetAuthorizationToken` and task-definition registration/description is needed by the relevant AWS APIs. The other resources are scoped to this lab's repository, cluster, service, and role.

### Step 5 — Understand the two IAM roles

**GitHub Actions deployment role — `FreeCodesGitHubActionsDeploy`**

- Assumed by the GitHub Actions workflow through OIDC.
- Can push an image to ECR and update the ECS service.
- Uses the trust policy and deployment permissions policy in this repository.

**ECS task execution role — `FreeCodesEcsTaskExecutionRole`**

- Used by ECS/Fargate to pull the image from ECR and send container logs to CloudWatch.
- Create this role with the AWS managed policy `AmazonECSTaskExecutionRolePolicy`.
- Its trusted entity must be `ecs-tasks.amazonaws.com`.
- Do not use the GitHub Actions deployment role as the task execution role.

## 9. Prepare ECS Fargate

The task definition template is `ecs/task-definition.json`.

### Step 1 — Create the ECS task execution role

1. Open **IAM → Roles → Create role**.
2. Trusted entity: **AWS service**.
3. Use case: **Elastic Container Service Task**.
4. Attach `AmazonECSTaskExecutionRolePolicy`.
5. Role name: `FreeCodesEcsTaskExecutionRole`.
6. Create the role.

### Step 2 — Create an ECS cluster

1. Open **Amazon ECS → Clusters → Create cluster**.
2. Cluster name: `freecodes-session6-cluster`.
3. Select the Fargate/Networking option available in the console.
4. Create the cluster.

### Step 3 — Prepare the task definition

Before registering the task definition, replace:

- `ACCOUNT_ID` in `executionRoleArn` with your AWS account ID.
- `REPLACE_WITH_ECR_IMAGE_URI` with a valid image URI if registering it manually.
- `awslogs-region` if you are not using `ap-south-1`.

The GitHub workflow replaces the container image field with the newly pushed ECR image before deployment.

The task definition uses:
- Fargate compatibility.
- `awsvpc` network mode.
- `256` CPU units and `512` MiB memory.
- Container name `freecodes-app`.
- Container port `5000`.

### Step 4 — Create the ECS service

Create an ECS service with:

- Cluster: `freecodes-session6-cluster`.
- Task definition family: `freecodes-session6-task`.
- Launch type/capacity provider: Fargate.
- Desired tasks: `1` for this learning lab.
- Networking: select a VPC and subnets.
- Security group: for temporary direct testing, allow inbound TCP port `5000` only from your own public IP (`YOUR_PUBLIC_IP/32`). Alternatively, use an Application Load Balancer if you have configured one.

Name the service:

```text
freecodes-session6-service
```

For direct public-IP testing, the task needs a public IP and a subnet with a route to an Internet Gateway. This is only a learning setup; do not use this direct exposure pattern for production.

## 10. Configure GitHub repository variables

In GitHub, open **Settings → Secrets and variables → Actions → Variables → New repository variable**.

Create these repository variables:

| Variable | Example value | Purpose |
|---|---|---|
| `AWS_REGION` | `ap-south-1` | AWS Region |
| `AWS_ROLE_ARN` | `arn:aws:iam::ACCOUNT_ID:role/FreeCodesGitHubActionsDeploy` | Role assumed through OIDC |
| `ECR_REPOSITORY` | `freecodes` | ECR repository name |
| `ECS_CLUSTER` | `freecodes-session6-cluster` | ECS cluster |
| `ECS_SERVICE` | `freecodes-session6-service` | ECS service |

Replace `ACCOUNT_ID` in the role ARN.

**Do not create AWS access key ID or secret access key GitHub Secrets for this workflow.** GitHub requests an OIDC token and exchanges it for temporary AWS credentials.

## 11. Understand the GitHub Actions workflows

### Workflow A — `.github/workflows/docker-ci.yml`

This workflow runs for pull requests targeting `main`, and can also be started manually from the Actions tab.

It:
1. Checks out the repository.
2. Builds the Docker image.
3. Runs the container.
4. Calls the `/health` endpoint.
5. Removes the test container, even if an earlier step fails.

Expected result: the workflow is green when the image builds and the health endpoint returns HTTP 200.

### Workflow B — `.github/workflows/deploy-ecs.yml`

This workflow runs when code is pushed to `main`, or when manually started.

It:
1. Checks out the code.
2. Requests temporary AWS credentials using GitHub OIDC.
3. Verifies the AWS identity.
4. Logs Docker in to ECR.
5. Builds the Docker image.
6. Tags the image with the Git commit SHA.
7. Pushes the image to ECR.
8. Renders the new image URI into the ECS task definition.
9. Deploys the new task definition to the ECS service.
10. Waits for the service to become stable.

The workflow requires `id-token: write` so GitHub can issue an OIDC token. It also uses `contents: read` so the workflow can check out the repository.

## 12. Run the GitHub Actions pipeline

### Step 1 — Upload the files to GitHub

Place the files in the repository using the structure shown in Section 2.

### Step 2 — Check repository variables

Confirm all five variables from Section 10 are configured correctly.

### Step 3 — Confirm AWS configuration

Before pushing to `main`, verify:

- The GitHub OIDC provider exists in the same AWS account.
- The deployment role trust policy has the exact repository and `main` branch subject.
- The deployment policy contains the correct account ID, Region, repository, cluster, service, and task execution role.
- The ECS task execution role exists.
- The ECS cluster and service exist.
- The task definition family and container name match the workflow.

### Step 4 — Push to main

```bash
git add .
git commit -m "Add Session 06 Docker and AWS deployment pipeline"
git push origin main
```

### Step 5 — Watch the workflow

1. Open the repository's **Actions** tab.
2. Select **Build, Push, and Deploy to ECS**.
3. Open the latest run.
4. Review each step.

Expected results:
- AWS identity verification succeeds.
- ECR login succeeds.
- Docker image build and push succeed.
- ECS task definition is registered.
- ECS service becomes stable.

### Step 6 — Verify in AWS

- **ECR:** open `freecodes` and confirm an image tagged with the commit SHA.
- **ECS:** open the cluster and service; confirm the service is stable and a task is running.
- **CloudWatch:** open `/ecs/freecodes-session6` and inspect container logs.
- **Application:** use the task's public IP and port `5000` only if you configured temporary direct access.

## 13. Troubleshooting

### Docker

**`docker: command not found` or Docker daemon unavailable**
- Install/start Docker Desktop or Docker Engine.
- On Windows, confirm Docker Desktop is running and the Linux container engine is enabled.
- Retry `docker version`.

**Port 5000 is already allocated**
- Stop the process or container already using port 5000.
- Or use `-p 5001:5000` and test `http://localhost:5001/health`.

**Container exits immediately**
```bash
docker ps -a
docker logs freecodes-session6-container
```
Review the logs for application or dependency errors.

### ECR

**`no basic auth credentials`**
- Authenticate Docker to the correct ECR registry and Region.
- Confirm the AWS identity has ECR push permissions.

**Repository not found**
- Confirm the repository name is exactly `freecodes`.
- Confirm the repository is in `ap-south-1`.
- Confirm the registry account ID is correct.

**Access denied during push**
- Check the deployment role's ECR permissions.
- Confirm the ECR repository ARN and account ID in the policy.

### GitHub OIDC and IAM

**`Not authorized to perform sts:AssumeRoleWithWebIdentity`**
- Confirm the IAM OIDC provider URL is `https://token.actions.githubusercontent.com`.
- Confirm the provider audience is `sts.amazonaws.com`.
- Confirm the workflow has `permissions: id-token: write`.
- Confirm the trust policy claim keys are `token.actions.githubusercontent.com:aud` and `token.actions.githubusercontent.com:sub`.
- Confirm the `sub` value exactly matches the repository owner, repository name, and branch.
- Confirm `AWS_ROLE_ARN` is correct and belongs to the same AWS account.

For this repository and branch, the expected subject is:

```text
repo:freecodesintelugu/freecodes-github-actions:ref:refs/heads/main
```

**ECR or ECS access denied**
- Check that the permissions policy is attached to the GitHub deployment role.
- Check account ID, Region, ECR repository, ECS cluster, ECS service, and task execution role ARNs.
- Check the workflow is assuming the intended role with `aws sts get-caller-identity`.

**`iam:PassRole` denied**
- Confirm the `PassRole` resource ARN exactly matches `FreeCodesEcsTaskExecutionRole`.
- Confirm the role is an ECS task execution role trusted by `ecs-tasks.amazonaws.com`.

### ECS Fargate

**Task stops shortly after starting**
- Open ECS → Cluster → Service → Tasks.
- Select the stopped task and inspect the stopped reason.
- Check CloudWatch logs.
- Confirm the image URI exists in ECR.
- Confirm the ECS task execution role has `AmazonECSTaskExecutionRolePolicy`.
- Confirm the task has network access to pull the ECR image and send logs.

**Service deployment does not become stable**
- Check service events in the ECS console.
- Check task stopped reasons and container logs.
- Confirm Fargate compatibility, `awsvpc`, and valid CPU/memory values.
- Confirm the container name is exactly `freecodes-app`.
- Confirm the container port is `5000`.

**Application cannot be reached**
- Confirm the task is running.
- Confirm the application binds to `0.0.0.0`, not `127.0.0.1`.
- Confirm the security group permits TCP `5000` from the testing source.
- Confirm the task has a reachable network path. A running task is not automatically publicly reachable.

## 14. Beginner practice tasks

1. Change the welcome message returned by `/`.
2. Add a `/version` endpoint.
3. Change the local Docker image tag to `freecodes-session6:v2`.
4. Build and run the updated image.
5. Change the Docker health test to call `/`.
6. Create a second ECR image tag such as `practice-1`.
7. Find the commit SHA tag in the ECR console.
8. Temporarily change the workflow trigger to a practice branch and observe which branch is allowed by the IAM trust policy. The practice branch will not assume the role until the trust policy is intentionally updated.
9. Read ECS service events and identify the reason for a failed deployment in a safe test environment.

## 15. Cost and cleanup

AWS resources may incur charges, including running Fargate tasks, public IPv4 addresses, load balancers, NAT gateways, CloudWatch logs, and stored ECR images.

After the lab:

1. Set the ECS service desired task count to `0`, then delete the service.
2. Delete the ECS cluster after its services are removed.
3. Delete unused ECR images and the `freecodes` repository if no longer needed.
4. Delete the CloudWatch log group `/ecs/freecodes-session6` if no longer needed.
5. Delete the GitHub deployment IAM role and its inline policy if no longer needed.
6. Delete the ECS task execution role if it was created only for this lab.
7. Remove the OIDC provider only if no other GitHub Actions roles in the account use it.

A budget alert is a notification, not a hard spending limit. Check the AWS Billing console after cleanup.

## 16. Official documentation

### GitHub
- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [Workflow syntax](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions)
- [OIDC in AWS](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)

### Docker
- [Docker documentation](https://docs.docker.com/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Docker build](https://docs.docker.com/build/)

### AWS
- [Amazon ECR user guide](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [Push Docker image to ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html)
- [IAM OIDC identity providers](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html)
- [Create a role for OIDC federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html)
- [Amazon ECS developer guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)
- [ECS Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)
- [ECS task execution IAM role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html)
- [AWS credentials action](https://github.com/aws-actions/configure-aws-credentials)
- [Amazon ECS deploy action](https://github.com/aws-actions/amazon-ecs-deploy-task-definition)

---

**Course:** GitHub Actions — Session 06  
**Channel:** FreeCodes In Telugu
