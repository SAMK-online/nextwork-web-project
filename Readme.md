## Nextwork Web Project (Java Maven WAR)

Simple JSP web app packaged as a WAR, intended for CI/CD practice with GitHub and deployment to AWS (EC2 + Tomcat). Based on the Nextwork AWS DevOps + GitHub project guide: [learn.nextwork.org/projects/aws-devops-github?track=high](https://learn.nextwork.org/projects/aws-devops-github?track=high).

### Tech stack
- **Build**: Apache Maven
- **Language**: Java (WAR packaging)
- **Web**: JSP (`src/main/webapp`) + `web.xml`
- **App server**: Apache Tomcat (recommended)

### Repository structure
```
pom.xml
src/
  main/
    webapp/
      index.jsp
      WEB-INF/
        web.xml
```

### Prerequisites
- Java 11+ (or 8+, matching your Tomcat runtime)
- Maven 3.8+
- Git
- Tomcat 9+ (for local run/deploy) on your machine or EC2

### Setup
1) Clone
```bash
git clone https://github.com/SAMK-online/nextwork-web-project.git
cd nextwork-web-project
```

2) Configure Git remote (if needed)
```bash
# Add or fix the remote
git remote add origin https://github.com/SAMK-online/nextwork-web-project.git || \
git remote set-url origin https://github.com/SAMK-online/nextwork-web-project.git
git remote -v
```

3) Authenticate with GitHub (choose one)
- HTTPS + Personal Access Token (PAT): when prompted for password, paste your PAT (with repo scope). Do NOT use your GitHub account password.
- SSH (recommended): add an SSH key to GitHub, then set the remote:
```bash
git remote set-url origin git@github.com:SAMK-online/nextwork-web-project.git
```

### Build
```bash
mvn clean package
# Output: target/nextwork-web-project.war
```

### Run locally (Tomcat)
1) Install and start Tomcat 9+
2) Copy the WAR to Tomcat `webapps/` and restart Tomcat
```bash
cp target/nextwork-web-project.war /path/to/tomcat/webapps/
# Restart Tomcat service, then access:
# http://localhost:8080/nextwork-web-project/
```

### Tests
- Project currently includes a JUnit dependency placeholder. Add tests under `src/test/java` and run with:
```bash
mvn test
```

### CI (GitHub Actions) – build and upload artifact
Create `.github/workflows/maven.yml`:
```yaml
name: Build WAR
on:
  push:
    branches: ["main", "master"]
  pull_request:
    branches: ["main", "master"]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up JDK
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - name: Build with Maven
        run: mvn -B -DskipTests clean package
      - name: Upload WAR artifact
        uses: actions/upload-artifact@v4
        with:
          name: war
          path: target/*.war
```

### Deploy to AWS EC2 (Tomcat)
High-level steps aligned with the Nextwork guide:
1) Provision EC2 (Amazon Linux 2023 or Ubuntu), open inbound port 8080 (or use Nginx in front).
2) Install Java and Tomcat on EC2.
3) Copy the WAR to `/opt/tomcat/webapps/` (path may vary) and restart Tomcat.

Example (on your local machine/CI runner, using SSH key; replace variables accordingly):
```bash
scp -i ~/.ssh/YOUR_KEY.pem target/nextwork-web-project.war ec2-user@EC2_PUBLIC_IP:/opt/tomcat/webapps/
ssh -i ~/.ssh/YOUR_KEY.pem ec2-user@EC2_PUBLIC_IP 'sudo systemctl restart tomcat'
# Visit: http://EC2_PUBLIC_IP:8080/nextwork-web-project/
```

### GitHub Actions – deploy to EC2 (optional)
Add a deploy job that runs after build. Requires repository secrets: `EC2_HOST`, `EC2_USER`, `EC2_SSH_KEY` (private key), and `TOMCAT_WEBAPPS_PATH`.
```yaml
deploy:
  needs: build
  runs-on: ubuntu-latest
  steps:
    - uses: actions/download-artifact@v4
      with:
        name: war
        path: dist
    - name: Install SSH client
      run: sudo apt-get update && sudo apt-get install -y openssh-client
    - name: Add SSH key
      run: |
        mkdir -p ~/.ssh
        echo "$EC2_SSH_KEY" > ~/.ssh/id_rsa
        chmod 600 ~/.ssh/id_rsa
    - name: Copy WAR and restart Tomcat
      env:
        EC2_HOST: ${{ secrets.EC2_HOST }}
        EC2_USER: ${{ secrets.EC2_USER }}
        TOMCAT_WEBAPPS_PATH: ${{ secrets.TOMCAT_WEBAPPS_PATH }}
      run: |
        scp -o StrictHostKeyChecking=no dist/*.war ${EC2_USER}@${EC2_HOST}:${TOMCAT_WEBAPPS_PATH}/
        ssh -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_HOST} 'sudo systemctl restart tomcat'
```

### Troubleshooting
- 403/Authentication errors when pushing: use a PAT (with `repo` scope) or SSH key; passwords are not accepted by GitHub for Git operations.
- Remote not found: set or rename remote to `origin`, then `git remote -v` to verify.
- Tomcat deploy fails: confirm Java/Tomcat versions match your WAR’s target Java, check Tomcat logs (`logs/catalina.out`).

### Reference
- Nextwork AWS DevOps + GitHub project guide: [learn.nextwork.org/projects/aws-devops-github?track=high](https://learn.nextwork.org/projects/aws-devops-github?track=high)


