# Java Web Application – GitHub, Maven & Jenkins Integration

## 1. Project Overview

This project demonstrates how to create a Java web application using Maven, push the source code to GitHub, and automate the build process using Jenkins.

Jenkins fetches the source code from GitHub and invokes Maven to compile, test, and package the application into a deployable WAR file. The generated WAR file is then deployed manually on Apache Tomcat for application testing.

**Objectives:**
- Create a Java web application using Maven Archetype.
- Manage source code using Git and GitHub.
- Configure Jenkins Freestyle Project.
- Integrate GitHub with Jenkins using Source Code Management (SCM).
- Automate the Maven build process.
- Generate a deployable WAR artifact.
- Deploy and verify the application using Apache Tomcat.

## 2. Architecture and Workflow

```text
                 Developer
                     |
              Writes Java Code
                     |
                Git Commands
             (Add, Commit, Push)
                     |
                     v
              GitHub Repository
              (Source Code + pom.xml)
                     |
                     v
              Jenkins Freestyle Job
              (Fetches Source Code)
                     |
                     v
                Maven Build
             (Clean → Compile → Test
                  → Package)
                     |
                     v
                WAR Artifact
                (web-app.war)
                     |
                     v
              Apache Tomcat
                (Deployment)
                     |
                     v
                Web Browser
              (Application Access)
```

**Workflow Explanation:**

1. Developer creates a Java web application using Maven.
2. Git is used to track changes and push the project to GitHub.
3. Jenkins fetches the source code from the GitHub repository.
4. Jenkins invokes Maven to execute the configured build goals.
5. Maven generates a WAR file.
6. The WAR file is manually deployed to Apache Tomcat.
7. The application is accessed through a web browser.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Java JDK | Java development and compilation |
| Apache Maven | Project management and build automation |
| Git | Version control |
| GitHub | Remote source code repository |
| Jenkins | Continuous Integration and build automation |
| Apache Tomcat | Java web application server |
| JSP / HTML | Web application interface |

## 4. Prerequisites

Install the following tools:

- Java JDK
- Apache Maven
- Git
- Jenkins
- Apache Tomcat

Verify Java and Maven installations:

```bash
java -version
mvn -version
```

Verify Git:

```bash
git --version
```

## 5. Implementation Steps

### Phase 1: Create Java Web Application Using Maven

**Step 1: Generate Maven Project**

Execute the following command in Command Prompt:

```bash
mvn archetype:generate ^
-DgroupId=in.ashokit ^
-DartifactId=web-app ^
-DarchetypeArtifactId=maven-archetype-webapp ^
-DarchetypeVersion=1.4 ^
-DinteractiveMode=false
```

This generates a Maven-based Java web application.

**Step 2: Navigate to Project Directory**

```bash
cd web-app
```

**Step 3: Project Structure**

```text
web-app/
│
├── pom.xml
│
└── src/
    └── main/
        └── webapp/
            ├── WEB-INF/
            │   └── web.xml
            │
            └── index.jsp
```

**Important Files:**

- `pom.xml` – Maven configuration file containing project dependencies and build configuration.
- `index.jsp` – Application's welcome page.
- `web.xml` – Web application deployment descriptor.
- `src/main/webapp/` – Contains JSP, HTML and other web resources.

**Step 4: Edit Application Code**

Open `index.jsp` and add the required JSP/HTML application code.

### Phase 2: Build Java Application Using Maven

**Step 5: Execute Maven Build**

From the project root directory:

```bash
mvn clean package
```

Maven performs the following operations:

- Clean: Removes previously generated build files.
- Compile: Compiles Java source code where applicable.
- Test: Executes configured unit tests.
- Package: Generates the deployable WAR file.

**Step 6: Verify Build Artifact**

After successful execution:

```text
web-app/
└── target/
    └── web-app.war
```

The `web-app.war` file is the deployable application artifact.

### Phase 3: Push Source Code to GitHub

**Step 7: Create GitHub Repository**

1. Log in to GitHub.
2. Create a new repository named `web-app`.
3. Select Public or Private visibility.
4. Create an empty repository.

**Step 8: Initialize Git Repository**

Execute inside the project directory:

```bash
git init
```

**Step 9: Create .gitignore**

Create a `.gitignore` file in the project root:

```gitignore
target/
.idea/
*.iml
.classpath
.project
.settings/
```

This excludes generated build files and IDE-specific files from version control.

**Step 10: Check Repository Status**

```bash
git status
```

**Step 11: Stage Project Files**

```bash
git add .
```

**Step 12: Commit Changes**

```bash
git commit -m "Initial commit - Java Maven web application"
```

**Step 13: Configure Remote Repository**

```bash
git branch -M main
git remote add origin https://github.com/USERNAME/web-app.git
```

Replace `USERNAME` with your GitHub username.

**Step 14: Push Code to GitHub**

```bash
git push -u origin main
```

The source code is now available in the GitHub repository.

### Phase 4: Configure Jenkins

**Step 15: Access Jenkins Dashboard**

Open Jenkins:

```text
http://JENKINS_SERVER_IP:8080
```

Log in using your Jenkins credentials.

**Step 16: Create Freestyle Project**

1. Click New Item.
2. Enter the project name:

   `1-Git_Hub+Maven_Integration_Job`

3. Select Freestyle Project.
4. Click OK.

**Step 17: Configure Source Code Management**

Navigate to:

`Job → Configure → Source Code Management`

1. Select Git.
2. Enter the GitHub repository URL:

```text
https://github.com/USERNAME/web-app.git
```

3. Configure credentials if required.
4. Specify the branch:

```text
*/main
```

For public repositories, credentials are generally not required for cloning.

**Step 18: Configure Maven in Jenkins**

Navigate to:

`Dashboard → Manage Jenkins → Tools → Maven Installations`

1. Click Add Maven.
2. Enter the installation name:

   `Maven-3.9`

3. Select the required Maven version.
4. Enable automatic installation if required.
5. Click Apply and Save.

Ensure a compatible Java JDK is also configured and available to Jenkins.

**Step 19: Configure Maven Build Step**

Navigate to:

`Job → Configure → Build Steps`

1. Click Add build step.
2. Select Invoke top-level Maven targets.
3. Select the configured Maven installation.
4. Enter the following goals:

```bash
clean package
```

**Step 20: Save Configuration**

Click Apply and Save.

### Phase 5: Execute Jenkins Build

**Step 21: Trigger Build**

Open the Jenkins job and click:

`Build Now`

Jenkins starts the build process.

**Step 22: Verify Console Output**

Open:

`Build History → Build Number → Console Output`

Expected successful output:

```text
BUILD SUCCESS
Finished: SUCCESS
```

This indicates that the Maven build completed successfully.

**Step 23: Verify Jenkins Workspace**

For a standard Linux Jenkins installation, navigate to:

```bash
cd /var/lib/jenkins/workspace/
```

List the contents:

```bash
ls -l
```

Navigate into the Jenkins job workspace:

```bash
cd 1-Git_Hub+Maven_Integration_Job
```

Check project files:

```bash
ls -l
```

Expected structure:

```text
pom.xml
src/
target/
```

Navigate to the target directory:

```bash
cd target
ls -l
```

Expected artifact:

```text
web-app.war
```

The generated WAR file is available inside the Jenkins workspace.

### Phase 6: Deploy Application on Apache Tomcat

**Step 24: Install Apache Tomcat**

Download and extract Apache Tomcat on the local machine.

Example:

```text
C:\apache-tomcat\
```

**Step 25: Start Tomcat**

Navigate to:

```text
apache-tomcat/bin/
```

Execute:

```text
startup.bat
```

Tomcat starts on port `8080`, provided the port is available.

**Step 26: Deploy WAR File**

Copy the generated WAR file:

```text
web-app/target/web-app.war
```

Paste it into:

```text
apache-tomcat/webapps/
```

Tomcat automatically deploys the application.

**Step 27: Access Application**

Open the browser:

```text
http://localhost:8080/web-app/
```

Verify that the application loads successfully.

**Step 28: Stop Tomcat**

Navigate to:

```text
apache-tomcat/bin/
```

Execute:

```text
shutdown.bat
```

This stops the Tomcat server.

## 6. Final Project Output

The successful execution of this project demonstrates:

- Java web application creation using Maven.
- Source code management using Git and GitHub.
- Jenkins integration with GitHub.
- Maven build automation through Jenkins.
- Successful generation of WAR artifacts.
- Manual deployment and verification using Apache Tomcat.

## 7. Key DevOps Concepts Learned

| Concept | Practical Implementation |
|---|---|
| Version Control | Git |
| Remote Repository | GitHub |
| Source Code Management | Jenkins SCM |
| Continuous Integration | Jenkins Freestyle Job |
| Build Automation | Apache Maven |
| Maven Lifecycle | Clean, Compile, Test, Package |
| Build Artifact | WAR file |
| Application Server | Apache Tomcat |
| Deployment | Manual WAR deployment |

## 8. Important Notes

- The Jenkins job currently automates source code retrieval and Maven packaging.
- Tomcat deployment is performed manually in this implementation.
- Automatic GitHub webhook triggering is not configured in this project.
- The generated WAR file is the build artifact.
- The Jenkins workspace location may vary depending on the installation.

---

**Project Summary:**

This project demonstrates a basic Continuous Integration workflow using GitHub, Jenkins and Maven, followed by manual deployment of the generated Java web application on Apache Tomcat.
