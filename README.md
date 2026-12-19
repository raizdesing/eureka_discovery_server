# Shield Mutual Insurance — Eureka Discovery Server

Deployment and testing guide for the central Spring Boot / Netflix Eureka Discovery Server on AWS.

**Last verified project checkpoint:** 19 December 2026

The Eureka dashboard was successfully opened on the local computer through SSH port forwarding. It showed one registered application, `API-GATEWAY`, with status `UP (1)`. Gateway-to-Eureka HTTP connectivity was also confirmed with HTTP 200.

This guide reproduces the deployment procedure and adds an Actuator health test. The exact Eureka image tag and the Actuator test result were not supplied; verify them using the steps below.

## 1. Deployment configuration

| Item | Value |
|---|---|
| AWS account | `183255891999` |
| AWS Region | `ap-southeast-2` (Sydney) |
| Central VPC | `shield-central-vpc` — `10.0.0.0/16` |
| Gateway EC2 | `shield-api-gateway-ec2` |
| Gateway public IPv4 (last observed) | `13.236.116.135` |
| Gateway private IPv4 | `10.0.4.240` |
| Gateway public subnet | `10.0.0.0/20` |
| Gateway application port | `8080` |
| Eureka EC2 | `shield-eureka-ec2` |
| Eureka private IPv4 | `10.0.131.36` |
| Eureka private subnet | `10.0.128.0/20` |
| Eureka public IPv4 | None |
| Eureka application port | `8761` |
| EC2 OS | Amazon Linux 2023 |
| Java | 21 |
| Spring Boot | 4.2.0 |
| Spring Cloud | 2026.0.0 |
| ECR repository name used in this guide | `eureka-discovery-server` |
| Full ECR URI | `183255891999.dkr.ecr.ap-southeast-2.amazonaws.com/eureka-discovery-server` |
| Docker container name used in this guide | `eureka-server` |
| Local SSH key file | `shield-central-key.pem` |
| Gateway Linux login | `ec2-user` |
| Gateway-to-Eureka SSH shortcut | `ssh eureka` |

> Verify the ECR repository name against the successful CI pipeline. The GitHub repository, Maven project directory and ECR repository do not need identical names. The ECR image path must match the actual ECR repository exactly. The Gateway public IP can change after EC2 stop/start. Use the current public IPv4 from the EC2 console in all PowerShell commands.

### Architecture

```mermaid
flowchart TD
  GH["GitHub Actions<br/>Maven tests + SonarCloud + Docker + Trivy"] -->|Push approved SHA-tagged image| ECR["Amazon ECR<br/>eureka-discovery-server"]
  subgraph VPC["Central VPC 10.0.0.0/16"]
    subgraph PUB["Public subnet 10.0.0.0/20"]
      GW["Gateway EC2<br/>10.0.4.240<br/>Docker :8080"]
    end
    subgraph PRIV["Private subnet 10.0.128.0/20"]
      EU["Eureka EC2<br/>10.0.131.36<br/>Docker :8761"]
    end
    GW -->|Registration, heartbeats and discovery :8761| EU
    GW -->|SSH :22 or forwarded HTTP :8761| EU
  end
  EU -->|Pull approved image via NAT or VPC endpoints| ECR
  PC["Windows PowerShell + browser + Postman"] -->|SSH :22 / local port forwarding| GW
```

The Gateway acts as the SSH entry point. Other microservices will register directly with Eureka after private cross-account networking is configured.

## 2. Create an Amazon ECR repository using AWS CLI and IAM

### 2.1 Use the correct AWS identity

Run the following commands in **AWS CloudShell** in the central account, or in a trusted AWS CLI terminal authenticated with an authorized IAM identity. The examples here use Bash (CloudShell).

```bash
aws sts get-caller-identity
aws configure get region
```

Check that the returned account is `183255891999`. The commands below explicitly specify Sydney.

Separate responsibilities:

| Identity | Required access |
|---|---|
| Repository administrator | Authorized to create and inspect the ECR repository |
| GitHub Actions deployment identity | Authenticate to ECR and push image layers and tags |
| Eureka EC2 instance role | Authenticate to ECR and pull images |
| Gateway EC2 instance role | Pull its own Gateway image; it does not need to push Eureka images |

Do not add AWS administrator permissions to either EC2 just to create an ECR repository.

The earlier Eureka EC2 command failed because `AWSEC2RoleforDefaultAWSServiceAccess` did not permit `ecr:CreateRepository`. This is expected for a role without repository-management permissions.

**Recommended:** create the repository once through CloudShell using an existing authorized administrator or repository-management role. The required creation action is `ecr:CreateRepository`; inspection also needs the relevant read permissions. No custom JSON policy is required if you already have an authorized administrative identity.

### 2.2 Create the repository

First check if it exists:

```bash
aws ecr describe-repositories \
  --repository-names eureka-discovery-server \
  --region ap-southeast-2
```

If the response is `RepositoryNotFoundException` and the intended name is confirmed, create it:

```bash
aws ecr create-repository \
  --repository-name eureka-discovery-server \
  --region ap-southeast-2 \
  --image-tag-mutability IMMUTABLE
```

Expected repository URI:

```text
183255891999.dkr.ecr.ap-southeast-2.amazonaws.com/eureka-discovery-server
```

Immutable tags are an optional recommended configuration for a new repository with commit-SHA tags. An existing mutable repository can continue to be used. With immutable tags, re-running a successful build with the same SHA may fail if it attempts to overwrite that tag; use the existing artifact or a new unique tag instead. Do not recreate an existing repository or delete its images.

### 2.3 Assign the Eureka EC2 pull role

AWS Console:

1. Open **IAM → Roles**.
2. Choose the role attached to `shield-eureka-ec2`, or create a dedicated role with **AWS service → EC2** as the trusted entity.
3. Under **Permissions → Add permissions → Attach policies**, select the AWS-managed policy:
   - `AmazonEC2ContainerRegistryPullOnly`
4. Optionally select `AmazonSSMManagedInstanceCore` if Systems Manager Session Manager will be used.
5. Open **EC2 → Instances → shield-eureka-ec2**.
6. Choose **Actions → Security → Modify IAM role**.
7. Select the intended EC2 instance profile and save.

If the existing role is already sufficient, there is no need to attach redundant policies. Prefer a dedicated runtime role rather than changing a role shared by unrelated instances. Check for other required permissions before switching roles.

From the Eureka EC2 terminal, verify:

```bash
aws sts get-caller-identity
```

The instance should use temporary credentials issued to its attached IAM role. Do not run `aws configure` with permanent access keys on EC2.

### 2.4 Confirm private-subnet outbound connectivity

Eureka has no public IP. ECR image pulls require DNS resolution and HTTPS access to AWS services.

Use the existing private subnet connectivity:
- A public NAT Gateway reached through the private subnet route table; or
- ECR API and ECR Docker interface endpoints (`com.amazonaws.ap-southeast-2.ecr.api`, `com.amazonaws.ap-southeast-2.ecr.dkr`) and an S3 gateway endpoint, with correct routes, endpoint security groups and private DNS.

If Systems Manager is used without NAT, configure its required service endpoints too. Do not open public inbound port 8761.

## 3. Upload the Docker image through GitHub Actions

The project's existing DevSecOps workflow has already completed successfully. The next steps document how to reproduce it or configure another repository.

### 3.1 Check the Maven project layout

In the local repository root (Windows PowerShell):

```powershell
Get-ChildItem -Recurse -Filter pom.xml
Get-ChildItem -Recurse -Filter Dockerfile
```

The Maven and Docker build commands must run in the directory containing `pom.xml` and `Dockerfile`. This guide assumes `discovery-server/`; verify the actual directory and adjust the workflow's working-directory if necessary.

For Actuator health, the `pom.xml` should make Actuator available. If not already present explicitly or through a dependency, add this inside the existing `<dependencies>` block:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Retain the currently working Eureka dependencies, Java 21 configuration, and previously corrected Guava version. Do not replace your entire working POM.

Merge these settings into the existing `src/main/resources/application.yaml` (avoid duplicate top-level YAML keys):

```yaml
server:
  port: 8761

spring:
  application:
    name: discovery-server

eureka:
  instance:
    hostname: localhost
  client:
    register-with-eureka: false
    fetch-registry: false
    service-url:
      defaultZone: http://localhost:8761/eureka/

management:
  endpoints:
    web:
      exposure:
        include: health
  endpoint:
    health:
      show-details: never
```

The standalone server does not need to register with itself or fetch another Eureka registry. Preserve any additional settings your existing application requires. If the application already exposes health, do not rebuild solely to add Actuator.

### 3.2 Configure GitHub repository secrets and variables

Open the Eureka GitHub repository → **Settings → Secrets and variables → Actions**.

Keep the existing successful SonarCloud and scanning setup. Confirm:

| Type | Name | Value / purpose |
|---|---|---|
| Variable | `AWS_REGION` | `ap-southeast-2` |
| Variable (optional) | `ECR_REPOSITORY` | `eureka-discovery-server` |
| Secret | `SONAR_TOKEN` | Eureka project's authorized Sonar token |
| Variable | `SONAR_PROJECT_KEY` | Actual Eureka Sonar project key |
| Variable | `SONAR_ORGANIZATION` | Actual Sonar organization |
| Secret (existing credential method) | `AWS_ACCESS_KEY_ID` | IAM CI identity access key ID |
| Secret (existing credential method) | `AWS_SECRET_ACCESS_KEY` | IAM CI identity secret |

Use the existing CI identity with permission to push to the correct repository. For a simple lab setup, an authorized IAM CI identity can use the managed `AmazonEC2ContainerRegistryPowerUser` policy (broader than one repository); repository-scoped permissions are preferred. GitHub-to-AWS OIDC with a dedicated role and temporary credentials is the preferred longer-term solution. Do not put credentials in the YAML, Git repository or EC2 shell.

### 3.3 Verify the existing workflow

File: `.github/workflows/devsecops.yml`

The pipeline should execute in this order:

1. Check out repository.
2. Set up JDK 21.
3. Run Maven build/tests and SonarCloud analysis.
4. Build the Docker image.
5. Scan the same image with Trivy.
6. Configure AWS credentials and log in to ECR.
7. Tag and push the approved image with the Git commit SHA.

Keep quality gates and vulnerability scanning enabled. The workflow must build, scan, tag and push the same image, and the ECR repository must match exactly.

The following is the relevant workflow **fragment** for the container and ECR stages (not a full replacement for the successful pipeline). Merge it under the existing job's `steps:` and keep the existing working checkout, Java, Maven and Sonar steps. It uses the existing access-key method and action versions from the project's pipeline.

```yaml
      - name: Build Container
        run: |
          docker build -t eureka-discovery-server:${{ github.sha }} .

      - name: Aqua Security Trivy Scan
        uses: aquasecurity/trivy-action@v0.35.0
        with:
          image-ref: 'eureka-discovery-server:${{ github.sha }}'
          format: 'table'
          exit-code: '1'
          ignore-unfixed: true
          severity: 'CRITICAL,HIGH'

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v6
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ vars.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Tag Container Image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
        run: |
          docker tag eureka-discovery-server:${{ github.sha }} \
            "$ECR_REGISTRY/eureka-discovery-server:${{ github.sha }}"

      - name: Push Container Image to ECR
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
        run: |
          docker push "$ECR_REGISTRY/eureka-discovery-server:${{ github.sha }}"
```

If the existing workflow uses a different local Docker image name, keep it consistent throughout. The remote repository remains the actual ECR repository name. An image pushed successfully by CI does **not** automatically update a running EC2 container; the manual deployment steps below are still necessary.

### 3.4 Trigger the pipeline and identify the approved tag

In the repository root, after reviewing the changes:

```powershell
git status
git add .
git commit -m "Configure Eureka discovery server deployment"
git push origin main
```

Only commit intended files; never commit PEM keys or credentials. If no source change is needed, use the existing successful workflow/image instead of creating a new commit.

In GitHub → Actions, verify all stages succeeded. In AWS Console → ECR → Private repositories → `eureka-discovery-server` → Images, copy the tag for that successful commit.

Alternatively, in an authorized CloudShell session:

```bash
aws ecr describe-images \
  --repository-name eureka-discovery-server \
  --region ap-southeast-2 \
  --query 'reverse(sort_by(imageDetails,&imagePushedAt))[].{Tags:imageTags,Pushed:imagePushedAt,Digest:imageDigest}' \
  --output table
```

Match the image tag to the successful GitHub Actions commit. Do not blindly pick the newest image if its provenance is uncertain. This command is intended for an authorized operator, not the pull-only EC2 role.

## 4. Connect to the EC2 instances from Windows

Open PowerShell on your PC:

```powershell
cd "I:\Raiz\Desktop\Cloud Mini Project\SSH\sheild-central-vpc"
ssh -o IdentitiesOnly=yes -i "shield-central-key.pem" ec2-user@13.236.116.135
```

Replace the IP if the public address changed.

**Important:** the terminal prompt displays `API-Gateway`, but the actual Linux user is `ec2-user`, as confirmed by:

```bash
whoami
echo "$HOME"
```

Expected:

```text
ec2-user
/home/ec2-user
```

Using `API-Gateway@...` previously resulted in `Permission denied (publickey,gssapi-keyex,gssapi-with-mic)`, even though the correct public key was already authorized.

If SSH asks you to trust a new Gateway host key, compare it with the fingerprint retrieved from a separate trusted EC2 console or existing verified session:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Run that command on the Linux Gateway EC2, not on Windows. The previously verified Gateway fingerprint was:

```text
SHA256:pM0BTXw/83b1vf9dBmoNJiJKGdJMzsd5cv+GqQTnc/Y
```

Accept only if it matches the trusted current fingerprint.

From the Gateway terminal, connect to the private Eureka instance using the already configured SSH shortcut:

```bash
ssh eureka
```

Check where you are:

```bash
whoami
hostname
hostname -I
```

The Eureka private IP is `10.0.131.36`. The display prompt may say `Eureka`; use the actual login account and existing SSH alias rather than assuming that prompt text is the username.

If the shortcut is missing, inspect the existing Gateway SSH configuration using `ssh -G eureka`. The dedicated private key `~/.ssh/eureka-access` remains on Gateway; the matching public key must be authorized on the Eureka instance. Do not copy the Windows PEM private key onto either EC2.

## 5. Install Docker and pull the image into Eureka EC2

Run all commands in this section on **Eureka EC2** (private IP `10.0.131.36`), not the Gateway and not PowerShell.

### 5.1 Install and start Docker (only if needed)

```bash
sudo dnf install -y docker
sudo systemctl enable --now docker
sudo systemctl is-active docker
sudo docker --version
sudo docker ps
aws --version
```

Expected Docker service output: `active`. If Docker is already installed, skip the installation.

Use `sudo docker` consistently; access to the Docker socket is effectively root-level. The AWS CLI must be installed and configured to use the instance role.

### 5.2 Define image details

```bash
REGION=ap-southeast-2
REGISTRY=183255891999.dkr.ecr.ap-southeast-2.amazonaws.com
REPOSITORY=eureka-discovery-server
read -r -p "Enter the approved Eureka ECR image tag: " TAG
IMAGE="$REGISTRY/$REPOSITORY:$TAG"
printf 'Image: %s\n' "$IMAGE"
```

Enter the actual approved commit-SHA tag from Step 3.4. The exact Eureka image tag has not been recorded in the conversation; do not use the API Gateway tag.

### 5.3 Authenticate to private ECR

```bash
aws ecr get-login-password --region "$REGION" | \
  sudo docker login --username AWS --password-stdin "$REGISTRY"
```

Expected: `Login Succeeded`.

The ECR authorization token normally expires after 12 hours. Repeat this login before future pulls if the token expired. It is not necessary to login again merely to keep an existing container running.

### 5.4 Pull and inspect the image

```bash
sudo docker pull "$IMAGE"
sudo docker images
sudo docker image inspect "$IMAGE" --format '{{json .RepoDigests}}'
```

Confirm the downloaded image is the Eureka image and has the intended tag/digest.

## 6. Run Eureka in Docker

First check whether an instance is already running:

```bash
sudo docker ps -a
```

If `eureka-server` is already running and the desired image is deployed, skip the create command and proceed to testing. If an old container exists, follow the update section instead of launching a duplicate.

For a first deployment:

```bash
sudo docker run -d \
  --name eureka-server \
  --restart unless-stopped \
  -p 8761:8761 \
  -e SERVER_PORT=8761 \
  -e EUREKA_CLIENT_REGISTER_WITH_EUREKA=false \
  -e EUREKA_CLIENT_FETCH_REGISTRY=false \
  "$IMAGE"
```

| Option | Purpose |
|---|---|
| `-d` | Run in background |
| `--name eureka-server` | Consistent container name |
| `--restart unless-stopped` | Restart after Docker/EC2 restart unless manually stopped |
| `-p 8761:8761` | Map EC2 TCP 8761 to container TCP 8761 |
| `SERVER_PORT=8761` | Ensure Spring Boot listens on the expected port |
| `EUREKA_CLIENT_REGISTER_WITH_EUREKA=false` | Standalone server does not register itself |
| `EUREKA_CLIENT_FETCH_REGISTRY=false` | Standalone server does not fetch a peer registry |

The host port is available only to network sources permitted by EC2 security groups and routing. Do not open port 8761 to the internet.

## 7. Test the Eureka container on its own EC2

### 7.1 Check container status

```bash
sudo docker ps --filter name=eureka-server
sudo docker logs --tail 100 eureka-server
```

Confirm the container is running, the application startup completed, and port 8761 is published.

For continuous logs:

```bash
sudo docker logs -f eureka-server
```

Press Ctrl+C to leave log-follow mode (this does not stop a detached container).

### 7.2 Test the dashboard HTTP endpoint

```bash
curl -I --max-time 10 http://localhost:8761/
```

Expected HTTP status: `200`.

### 7.3 Test the Actuator health endpoint

```bash
curl -i --max-time 10 http://localhost:8761/actuator/health
```

Expected if Actuator is present and enabled:

```http
HTTP/1.1 200
Content-Type: application/vnd.spring-boot.actuator.v3+json

{"status":"UP"}
```

The exact content type and headers can vary. If the endpoint returns 404, check the Actuator dependency and management settings in Step 3.1; rebuild via CI and redeploy only if needed. If it returns DOWN or HTTP 503, inspect server logs and health configuration. Do not disable health checks to hide failures.

## 8. Test connectivity from API Gateway EC2

Exit the Eureka SSH session to return to Gateway:

```bash
exit
hostname -I
```

Check that the Gateway private address is `10.0.4.240`.

### 8.1 Test direct private HTTP connectivity

```bash
curl -I --max-time 10 http://10.0.131.36:8761/
```

Previously verified actual output:

```http
HTTP/1.1 200
Content-Type: text/html;charset=UTF-8
Content-Language: en-US
Date: Sat, 19 Dec 2026 16:24:21 GMT
```

This confirms the Gateway host can reach Eureka through the central VPC without a public Eureka IP.

### 8.2 Test Actuator over the private connection

```bash
curl -i --max-time 10 http://10.0.131.36:8761/actuator/health
```

Expected response: HTTP 200 and `{"status":"UP"}`, if Actuator is configured.

### 8.3 Verify the Gateway's Eureka client

The Gateway container should use this discovery URL:

```text
http://10.0.131.36:8761/eureka/
```

For example, the Gateway's existing runtime configuration used:

```json
{"eureka":{"client":{"serviceUrl":{"defaultZone":"http://10.0.131.36:8761/eureka/"}}}}
```

Check the running Gateway logs:

```bash
sudo docker logs --tail 100 api-gateway 2>&1 | grep -Ei 'eureka|discovery|registration|status'
```

Previously verified Gateway log:

```text
DiscoveryClient : The response status is 200
```

The Gateway periodically renews its Eureka registration and fetches the registry. Registration itself can be confirmed using:

```bash
curl -i --max-time 10 \
  -H 'Accept: application/json' \
  http://10.0.131.36:8761/eureka/apps/API-GATEWAY
```

Expected: HTTP 200 with the registered application details. Inspect the instance status, hostname/IP, and port. A registered `UP` service does not by itself prove end-to-end business API routing works.

## 9. Access the private server from Windows via SSH tunnel

This is the exact method that worked for the project.

Open a **new local PowerShell window** on the Windows computer (not inside Gateway or Eureka):

```powershell
cd "I:\Raiz\Desktop\Cloud Mini Project\SSH\sheild-central-vpc"
ssh -o IdentitiesOnly=yes -o ExitOnForwardFailure=yes -i "shield-central-key.pem" -N -L 127.0.0.1:8761:10.0.131.36:8761 ec2-user@13.236.116.135
```

| Parameter | Meaning |
|---|---|
| `-i "shield-central-key.pem"` | Windows key used for Gateway login |
| `-N` | Do not start a remote shell |
| `-L 127.0.0.1:8761:10.0.131.36:8761` | Forward local port 8761 to the private Eureka server via Gateway |
| `ec2-user@13.236.116.135` | Actual Gateway Linux user and last observed public IP |
| `IdentitiesOnly=yes` | Use the intended SSH identity |
| `ExitOnForwardFailure=yes` | Fail if the listening forward cannot be established |

A blank terminal is normal. Keep this window open for the browser and Postman tests. The forward listener is bound to local loopback, so it is not shared with other machines on the local network. The SSH leg is encrypted; the Gateway-to-Eureka leg is private HTTP.

If local port 8761 is already in use, use another local port:

```powershell
ssh -o IdentitiesOnly=yes -o ExitOnForwardFailure=yes -i "shield-central-key.pem" -N -L 127.0.0.1:18761:10.0.131.36:8761 ec2-user@13.236.116.135
```

Then use `http://localhost:18761` in Postman and the browser instead.

### 9.1 Confirm the tunnel from a second PowerShell window

```powershell
Test-NetConnection 127.0.0.1 -Port 8761
curl.exe -I http://localhost:8761/
```

Expected: TCP test succeeds and HTTP returns 200. A successful TCP test by itself only confirms the local listener; the HTTP test confirms access to the remote server.

## 10. Test Actuator health in Postman

Keep the SSH tunnel running. Open the desktop Postman application (or use the desktop agent if using the web app).

1. Create a new HTTP request.
2. Select the `GET` method.
3. Enter `http://localhost:8761/actuator/health`.
4. Leave the request body empty.
5. Click **Send**.

| Field | Value |
|---|---|
| Method | GET |
| URL | `http://localhost:8761/actuator/health` |
| Expected status | 200 OK |
| Expected body | `{"status":"UP"}` |
| Authentication | Existing lab configuration; use configured credentials if security is enabled |

Example successful response:

```json
{
  "status": "UP"
}
```

For the registration API, create a second GET request to `http://localhost:8761/eureka/apps/API-GATEWAY` and add header `Accept: application/json`.

**Evidence status:** the health request above is the recommended test, not a previously observed Postman result. Capture a screenshot after you verify HTTP 200 and UP.

This request reaches Eureka directly via SSH forwarding; it is not an API Gateway application route. To test the Gateway's own health, use its own configured Actuator endpoint and allowed network access.

## 11. Open the Eureka dashboard in the browser

With the same PowerShell tunnel still running, open:

```text
http://localhost:8761/
```

The successfully observed dashboard showed:

| Dashboard field | Observed value |
|---|---|
| Registered application | API-GATEWAY |
| Status | UP (1) |
| Instance ID | e8eea4d5ebf1:api-gateway:8080 |
| Uptime | 00:28 |
| Renews threshold | 3 |
| Renews in last minute | 4 |
| Lease expiration enabled | true |

The Docker-based instance ID is an identifier, not proof that the advertised network address can be reached. For future services on separate EC2 instances, configure Eureka registration to advertise a reachable private host IP and the published service port, rather than an unreachable Docker bridge address.

The server is intentionally standalone. The localhost replica display, by itself, does not indicate a failed server in this design.

**Suggested report figure caption:** Successful registration of the Spring Boot API Gateway with the Netflix Eureka Discovery Server deployed on separate Amazon EC2 instances within the central VPC, accessed securely through SSH port forwarding.

Close the tunnel with Ctrl+C in the original PowerShell window when finished. This closes local access but does not stop Eureka or Gateway.

## 12. Required security groups and route checks

Recommended rules for this implementation; keep the existing working rules if they already provide these restrictions.

| Security group | Direction | Protocol / port | Source or destination |
|---|---|---|---|
| Gateway | Inbound | TCP 22 | Your current public IPv4 /32 |
| Gateway | Inbound | TCP 8080 | Approved client IPs for API testing |
| Gateway | Outbound | TCP 8761 | Eureka security group or private IP /32 |
| Gateway | Outbound | TCP 22 | Eureka security group or private IP /32 |
| Eureka | Inbound | TCP 8761 | Gateway security group; approved microservice sources later |
| Eureka | Inbound | TCP 22 | Gateway security group |
| Eureka | Outbound | TCP 443 | Required AWS service endpoints or NAT-routed HTTPS access |

Retain other necessary outbound access (for example, to configured AWS services or OS package sources). Security groups are stateful, so replies to permitted connections do not require separate reverse rules. Verify custom network ACLs also permit the required traffic and return ports.

| Route table | Destination | Target |
|---|---|---|
| Central public | 10.0.0.0/16 | local |
| Central public | 0.0.0.0/0 | Internet Gateway |
| Central private | 10.0.0.0/16 | local |
| Central private (NAT design) | 0.0.0.0/0 | NAT Gateway |

The NAT default route is not necessary for private intra-VPC Gateway-to-Eureka traffic. An endpoint-only design can use the applicable endpoint routes instead of NAT for ECR pulls. Do not change the working route tables blindly.

## 13. Update to a new image and roll back (manual deployment)

The existing GitHub Actions pipeline uploads a new image; it does not automatically replace the EC2 container.

On Eureka, select the new approved tag and pull before interrupting the running server (see Step 5). Save the prior image reference:

```bash
sudo docker inspect --format '{{.Config.Image}}' eureka-server
```

Review and record the existing container configuration privately, including port mappings, environment and mounts. The following commands assume the exact simple configuration in Step 6, without additional mounts or environment variables.

```bash
sudo docker stop eureka-server
sudo docker rename eureka-server eureka-server-previous
sudo docker run -d \
  --name eureka-server \
  --restart unless-stopped \
  -p 8761:8761 \
  -e SERVER_PORT=8761 \
  -e EUREKA_CLIENT_REGISTER_WITH_EUREKA=false \
  -e EUREKA_CLIENT_FETCH_REGISTRY=false \
  "$IMAGE"
```

Make sure `eureka-server-previous` does not already exist before using this procedure. After validating local health, Gateway connectivity and service re-registration, remove the stopped backup container when no longer needed:

```bash
sudo docker rm eureka-server-previous
```

If validation fails, and the previous container is retained, roll back:

```bash
sudo docker rm -f eureka-server
sudo docker rename eureka-server-previous eureka-server
sudo docker start eureka-server
```

Re-run the tests. Keep prior approved ECR images available for future rollback. Do not delete the registry or unrelated containers.

### RTO and RPO

- **RTO:** measure the time from service interruption to a working server with recovered registrations and Gateway connectivity. A single EC2/container replacement causes a short outage; no measured recovery target has yet been established.
- **RPO:** Eureka's service registry is in memory and rebuilt through client registration/renewal; it is not the business-data database. Preserve source/configuration and approved images for redeployment. Database and queue recovery must be planned separately.
- The two central EC2 instances are single points of failure in this mini-project design. Multi-AZ instances, replicated Eureka and automated recovery can be considered after basic functionality is proven.

## 14. Troubleshooting

| Symptom | Action |
|---|---|
| `ecr:CreateRepository` AccessDenied | Use authorized CloudShell/admin identity for repository creation; do not broaden runtime roles unnecessarily. |
| ECR login/pull AccessDenied | Check central account, region, attached EC2 role and ECR pull permissions. |
| ECR HTTPS timeout | Check private subnet NAT/endpoints, endpoint policies, DNS and outbound security rules. |
| Image/tag not found | Verify exact ECR name and tag against the successful GitHub run. |
| Docker socket permission denied | Use `sudo docker`. |
| Container exits | Run `sudo docker ps -a` and `sudo docker logs --tail 100 eureka-server`. |
| Port 8761 already allocated on EC2 | Check existing container and `sudo ss -lntp`; do not start a duplicate. |
| Gateway cannot reach Eureka | Test localhost on Eureka first, then check port publishing, SG rules and private routing. |
| PowerShell publickey error | Use `ec2-user`, verify current Gateway IP and intended private key. Check server logs/authorized keys only if still unsuccessful. |
| Host authenticity prompt | Verify the host fingerprint from an already trusted session before accepting. |
| Tunnel exits / local port in use | Check the error; use an unused local port such as 18761. |
| Tunnel open but HTTP fails | Test Gateway-to-Eureka HTTP, then check SSH forwarding configuration and Eureka container health. |
| Actuator 404 | Verify Actuator dependency, endpoint exposure and management port/base path. |
| Actuator 401/403 | Check configured Spring Security authentication/authorization; do not disable security just to pass a test. |
| No API-GATEWAY registered | Check Gateway discovery URL, client registration setting, logs, networking and allow time for retry. |
| Service UP but Gateway route fails | Check route configuration and that the advertised host/IP and port are reachable from Gateway. |

## 15. Implementation checklist

- [x] Central Gateway and private Eureka EC2 instances reachable within the VPC.
- [x] Eureka CI pipeline reported successful.
- [x] Eureka dashboard HTTP 200 returned from Gateway.
- [x] Gateway discovery client returned HTTP 200.
- [x] Windows SSH tunnel opened successfully.
- [x] Eureka dashboard showed API-GATEWAY UP (1).
- [ ] Record the exact deployed Eureka ECR image tag/digest and IAM instance profile.
- [ ] Verify and capture Postman Actuator health response.
- [ ] Configure cross-account VPC peering and non-overlapping CIDRs for the other microservices.
- [ ] Register and verify the other services, including their reachable private addresses.
- [ ] Test actual end-to-end API routing and measure recovery time.

## Official reference documentation

- [AWS ECR CLI workflow](https://docs.aws.amazon.com/AmazonECR/latest/userguide/getting-started-cli.html)
- [ECR image push IAM permissions](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-push-iam.html)
- [ECR private registry authentication](https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry_auth.html)
- [ECR AWS managed IAM policies](https://docs.aws.amazon.com/AmazonECR/latest/userguide/security-iam-awsmanpol.html)
- [ECR VPC endpoints](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html)
- [EC2 SSH troubleshooting](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html)
- [GitHub Actions authentication to AWS using OIDC](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)
- [Spring Cloud Netflix Eureka](https://docs.spring.io/spring-cloud-netflix/reference/spring-cloud-netflix.html)
- [Spring Boot Actuator endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
