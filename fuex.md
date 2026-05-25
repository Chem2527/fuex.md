# Fuex Connect (Payments API Integration)

Fuex Connect is a high-performance serverless payment integration API built on the **Serverless Framework (v3)** and **TypeScript**. It connects secure payment gateways, including **Visa Direct** and **Mastercard Cross-Border Services**, utilizing AWS Lambda, API Gateway, DynamoDB, SQS, and AWS Secrets Manager.

---

## 🏦 Banking Domain & Core Use Cases

This application functions as a **high-volume digital banking and payout bridge**. To understand why the components are set up this way, it helps to look at the three primary actors and their real-world banking flows:

### 👥 The Core Actors
1.  **The Customer (Cardholder):** The end-user who initiates or receives payments (e.g. transfers funds, receives payouts/disbursements, or validates their credit/debit card).
2.  **The Merchant (The Business Client):** The retail company, digital store, or financial institution that uses Fuex to process transactions. They use the **Merchant Portal** to view logs, pull Excel/CSV sales reports, manage tokens, and trigger bulk customer payouts.
3.  **The Administrator (Internal Tech Team):** The developers, security officers, and internal staff managing the API, rotating security keys, and monitoring the systems.

---

## 🔒 Security & Identity Model (Who logs in where?)

We use two completely separate identity providers to ensure a secure banking boundary between **Internal Admins** and **External Merchants**:

```mermaid
graph TD
    A[Public Access] --> B{API Router}
    B -->|Merchant Portal Request| C[lambda-auth-merchant-portal]
    C -->|Validates JWT Token| D[Azure AD B2C Tenant]
    D -->|Access Granted| E[Merchant Portal Dashboard]
    
    B -->|Internal/Admin API Request| F[lambda-auth]
    F -->|Validates Basic Credentials| G[AWS Cognito User Pool]
    G -->|Access Granted| H[Admin Console / Internal Tools]
```

### 🔑 1. AWS Cognito (`lambda-auth`) — *The Admin Vault Door*
*   **The Use Case:** Used to protect **Internal Developer APIs** and **Admin Consoles**.
*   **Real-world Analogy:** Think of Cognito as the *secure back-office door of the bank*. Only internal bank employees have cards to open it.
*   **How it works:** It uses standard **AWS Cognito** combined with HTTP Basic Auth. When an administrator accesses developer resources, their browser displays a login prompt, and their credentials are encrypted and verified against a secure Cognito User Pool.

### 🔑 2. Azure AD B2C (`lambda-auth-merchant-portal`) — *The VIP Merchant Lobby*
*   **The Use Case:** Used to protect the **Merchant Portal** (for external business clients).
*   **Real-world Analogy:** Think of this as the *VIP business lobby & teller counter*. Merchants dealing with multi-million dollar payouts need a professional, secure entrance that supports Single Sign-On (SSO), Custom branding, password resets, and Multi-Factor Authentication (MFA).
*   **How it works:** Instead of Cognito, the Merchant Portal integrates with **Azure Active Directory B2C**. The portal issues a secure **cryptographically signed JWT Bearer Token** when the merchant logs in. The `lambda-auth-merchant-portal` authorizer intercepts every request, checks the signature against Azure's public keys, and grants access.

---

## ⚙️ Core Infrastructure: SQS, DynamoDB, API Gateway, & Lambda

Here is how the main banking infrastructure handles transaction processing securely:

*   **AWS SQS (The Deposit Box):**
    *   *Real-world Analogy:* Think of SQS as the *bank's night deposit box*.
    *   *Why it is used:* Payouts (disbursements) via Visa/Mastercard are highly critical. If the merchant initiates thousands of bulk payouts, processing them instantly could crash the system or trigger Visa rate-limiting. Instead of doing it in real-time, the system drops the payout requests into the **SQS Queue (deposit box)**. A worker Lambda safely processes them one by one. If a network error occurs, the message stays safe in the queue to be retried, **guaranteeing that no customer money goes missing.**
*   **AWS DynamoDB (The Vault Ledger):**
    *   *Real-world Analogy:* The *bank's ledger book*.
    *   *Why it is used:* To keep a secure, lightning-fast NoSQL audit trail of every single card validation, funds transfer, and user account creation.
*   **AWS API Gateway & AWS Lambda (The Bank Tellers):**
    *   *Real-world Analogy:* The *teller windows*. API Gateway is the reception desk that routes you to the correct teller window (Lambda). Each teller window (Lambda) only opens when a customer walks up to it (receives an event), keeps operations highly cost-effective, and scales to thousands of concurrent transactions instantly.

---

## 📁 Repository Structure

The repository is structured as a multi-service monorepo containing three distinct Serverless services:
*   **Root Service (`/serverless.yml`)**: The primary payment API hosting transaction handshakes, report queries, Azure B2C, and Bluefin integrations.
*   **Cognito Auth Service (`/lambda-auth/serverless.yml`)**: Cognito authentication custom authorizers.
*   **Merchant Portal Auth Service (`/lambda-auth-merchant-portal/serverless.yml`)**: Special custom authorizer dedicated to the Merchant Portal.

---


## 🛠️ Getting Started

### 1. Prerequisites
Ensure you have the following installed on your machine:
*   **Node.js** (v16+ recommended, compatible up to Node v24)
*   **AWS CLI** (configured with your AWS profiles)
*   **Serverless CLI** (installed locally via devDependencies, run using `npx serverless`)

### 2. Initial Setup
Install the project dependencies inside the root folder:
```bash
npm install
```

### 3. Create your `keys.yml` Configuration
The Serverless blueprint dynamically reads configuration values from a root `keys.yml` file. This file is ignored by Git to keep credentials secure.

1.  Copy the sample file to create your active configuration:
    *   **Windows (PowerShell):** `copy keys.sample.yml keys.yml`
    *   **macOS / Linux / Git Bash:** `cp keys.sample.yml keys.yml`
2.  Open `keys.yml` and modify:
    *   `SWITCH_USER_NAME`: Set this to your identifier (e.g., `dev-yourname`). This suffixes the CloudFormation stack to prevent overlapping deployments.
    *   `FUEX_GENERAL_REGION`: Set to `us-east-1` (or your target deployment region).
    *   **Visa/Mastercard Credentials:** Set these to the corresponding AWS Secrets Manager **Secret Names** or **full ARNs** present in your account (see the Secrets Manager section below).

---

## 🚀 Deployment Commands

To deploy your isolated developer stack directly to your AWS Account:

### 1. Deploy the Main Service (from root folder):
```powershell
npx serverless deploy --aws-profile FUEX_AWS_Development --region us-east-1
```

### 2. Deploy Cognito Auth Services (optional):
```powershell
# Deploy lambda-auth
cd lambda-auth
npm install
npx serverless deploy --aws-profile FUEX_AWS_Development --region us-east-1
cd ..

# Deploy lambda-auth-merchant-portal
cd lambda-auth-merchant-portal
npm install
npx serverless deploy --aws-profile FUEX_AWS_Development --region us-east-1
cd ..
```

> [!TIP]
> **Windows File Locking (EBUSY Error) Fix:**
> On Windows, background processes occasionally lock the compiled `.build` directory files during deployment. If you encounter an `EBUSY: resource busy or locked` error, run:
> ```powershell
> Stop-Process -Name "node" -Force -ErrorAction SilentlyContinue
> Remove-Item -Recurse -Force .build, .serverless -ErrorAction SilentlyContinue
> npx serverless deploy --aws-profile FUEX_AWS_Development --region us-east-1
> ```

---

## 🔒 AWS Secrets Manager Integration

This project is built with high security standards. Passwords, private keys, and Visa certificates are **never** hardcoded or bundled in the deployment zip. Instead, they are retrieved dynamically at runtime from AWS Secrets Manager.

### Standard Secret Mappings in `keys.yml`
Configure these names inside `keys.yml` to match the secrets stored in your AWS console:
*   `FUEX_VISA_USER_ID`: `dev/visa_user`
*   `FUEX_VISA_PASS`: `dev/visa_pass`
*   `FUEX_VISA_GENERAL_CERT`: `dev/cert`
*   `FUEX_VISA_GENERAL_KEY`: `dev/key`
*   `FUEX_VISA_MLE_KEY_ID`: `dev/visa-KeyId`
*   `FUEX_VISA_MLE_SERVER_ENCRYPTION_CERTIFICATE`: `dev/visa_server_encryption_certificate`
*   `FUEX_VISA_MLE_PRIVATE_DECRYPTION_CERTIFICATE`: `dev/visa_private_decryption_certificate`

### Useful Secret Queries (AWS CLI)
To view existing secrets stored under your profile:
```powershell
aws secretsmanager list-secrets --profile FUEX_AWS_Development --region us-east-1 --query "SecretList[*].[Name, ARN]" --output table
```

---

## 💻 Local Development (Offline Server)

To run the API Gateway locally on your machine for quick development iterations without deploying to AWS:

```powershell
# For Windows
npm run dev:win

# For macOS/Linux
npm run dev
```
This spins up a local server at **`http://localhost:3600`** mimicking AWS API Gateway and routing requests to your local Lambdas.

---

## ⚙️ CI/CD Pipeline Architecture

The staging and production deployments are automated using **AWS CodeBuild** (CI) and **AWS CodePipeline** (CD). 

### 🌿 Git Branching & Environment Mapping
Your branch mapping dictates where the automatic deployments are targeted:

| Git Branch | Triggers Pipeline | Targets AWS Environment | Target AWS Account ID |
| :--- | :--- | :--- | :--- |
| **`develop`** | *None (Local Dev Only)* | Your local workspace stack | Your dev account (`381577229793`) |
| **`sandbox`** | `CI-Transpile-Sandbox` | **Sandbox Environment** | Sandbox account (`321872629712`) |
| **`testing`** | `CI-Transpile-Testing` | **Testing Environment** | Testing account (`817533583417`) |
| **`master`** | `CI-Transpile-Prod` | **Production Environment** | Production account |

#### How to Promote Code to Sandbox:
To deploy your local changes from your `develop` branch to the **Sandbox** environment, merge it and push the `sandbox` branch to CodeCommit:
```powershell
# 1. Commit your changes on develop
git add .
git commit -m "Your commit message"
git push origin develop

# 2. Merge into sandbox and trigger the pipeline
git checkout sandbox
git pull origin sandbox
git merge develop
git push origin sandbox

# 3. Return to develop branch
git checkout develop
```

---

### 🛠️ AWS CLI Discovery & Diagnostic Commands
Use these standard AWS CLI commands to verify environment states, parameters, and pipelines locally:

*   **List all active Pipelines:**
    ```powershell
    aws codepipeline list-pipelines --profile FUEX_AWS_Development --region us-east-1
    ```
*   **Check the Trigger Branch of a Pipeline:**
    ```powershell
    aws codepipeline get-pipeline --name "CI-Transpile-Sandbox" --profile FUEX_AWS_Development --region us-east-1 --query "pipeline.stages[0]"
    ```
*   **Query environment Account IDs from SSM Parameter Store:**
    ```powershell
    aws ssm get-parameter --name "SANDBOX_ACCOUNT_ID" --profile FUEX_AWS_Development --region us-east-1
    aws ssm get-parameter --name "TESTING_ACCOUNT_ID" --profile FUEX_AWS_Development --region us-east-1
    ```
*   **List existing secrets in AWS Secrets Manager:**
    ```powershell
    aws secretsmanager list-secrets --profile FUEX_AWS_Development --region us-east-1 --query "SecretList[*].[Name, ARN]" --output table
    ```

---

### ⚙️ Pipeline Execution Flow
1.  **Buildspec CI (`Scripts/codebuild/buildspec.yml`)**:
    *   Triggers automatically upon Git push to your target environment branch (`sandbox` or `testing`).
    *   Identifies the target environment variable `TARGET_ENV`.
    *   Logs into the target account (cross-account) using `Scripts/shell/assumerole/assumerole.sh` and the corresponding SSM account ID parameter.
    *   Minifies TypeScript controllers with `esbuild` and zips/uploads them to S3 via `Scripts/shell/transpile/transpile.sh`.
2.  **Deployment CD (AWS CodePipeline)**:
    *   Triggered immediately post-build (e.g., `CD-Deploy-to-sandbox`).
    *   Retrieves the zipped artifacts from S3 and updates the active AWS Lambda functions inside the target AWS account instantly.


