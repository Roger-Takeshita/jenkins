# JENKINS

- [GitHub](https://github.com/LinkedInLearning/learning-jenkins-3981454)

## Installation

### MACOS

```bash
brew install openjd@21
brew install jenkins
```

- Jenkins Service

  ```bash
  brew services start jenkins
  brew services stop jenkins
  ```

- Retrieve Admin Password

  ```bash
  cat ~/.jenkins/secrets/initialAdminPassword
  ```

- Localhost

  ```bash
  http://localhost:8080
  ```

### Docker

- Pull LTS Image

  ```bash
  docker pull jenkins/jenkins:lts-jdk21

  # lts-jdk21: Pulling from jenkins/jenkins
  # c50764ec33c1: Download complete
  # 6ea1356a8779: Download complete
  # 5b63a9b7a03e: Download complete
  # a0974633676c: Download complete
  # 496b4c1d15f6: Download complete
  # 23b69c48ce5c: Download complete
  # 5b8af2fa956d: Download complete
  # c1500f8e087b: Download complete
  # 89adde51bc7e: Download complete
  # d56de5671fa2: Download complete
  # 26af8ab8acdb: Download complete
  # 4f52b78a5a2f: Download complete
  # Digest: sha256:161ec15b027ea80911256552191034bf2aaede1aa39dd06ca1fef60d9b585be5
  # Status: Downloaded newer image for jenkins/jenkins:lts-jdk21
  # docker.io/jenkins/jenkins:lts-jdk21
  ```

- Create Docker volume

  ```bash
  docker volume create jenkins
  ```

- Run Jenkins in a container

  ```bash
  docker run --detach --volume jenkins:/var/jenkins_home --publish 8181:8080 --name jenkins jenkins/jenkins:lts-jdk21
  ```

- Retrieve Admin Password

  ```bash
  docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
  ```

## Uninstall Plugins

After uninstalling a plugin we need to restart jenkins. Use `/safeRestart`

- [safeRestart](http://localhost:8181/safeRestart)

## Job

- [newJob](http://localhost:8181/view/all/newJob)

- New Job Step
  - Enter an item name: `Hello-Jenkins`
  - Select: `Freestyle project`
  - Click on: `Ok`

  > Freestyle jobs provide a wide range of options that let you tailor how Jenkins runs your job.
  > Pipeline jobs are perfect for project that outgrow Freestyle jobs. Pipelines can chain together multiple stages of a build process and capture the entire project configuration as code.
  > Multi-configuration project is usefull when you might have multiple jobs that do the same thing but for different combinations of parameters. Instead of creating many jobs for each set of parameters, you can use the multi-configuration project to create one job that applies the parameters for you
  > Multibranch Pipeline and Organization folder job types are especially suited for working with code repositories
  > Organization jobs are configured to scan repositories for specifc type of files that Jenkins can use to configure jobs automatically
  > Multibranch jobs can be used to configure jobs for different branches belonging to the same repo

- Configure Step
  - Build Steps
    - Click on: `Add build step`
    - Select: `Execute shell`
    - Type: `echo "Hello, Jenkins"`
    - Click on `Apply`, then `Save`

## Start Building

- On the main `Hello-Jenkins` page, click on `Build Now`
- This will start a build, and after a few seconds it will appear a new item in `Builds`
- Click on the [green icon](http://localhost:8181/job/Hello-Jenkins/1/console). This will show the console output

  ```bash
  # Started by user Roger Takeshita
  # Running as SYSTEM
  # Building in workspace /var/jenkins_home/workspace/Hello-Jenkins
  # [Hello-Jenkins] $ /bin/sh -xe /tmp/jenkins10960724817283465875.sh
  # + echo Hello, Jenkins
  # Hello, Jenkins
  # Finished: SUCCESS
  ```

## Pipelines

- Stored in a file named `Jenkinsfile`
- Can be versioned in a code repository
- Configure Jenkins jobs
- Contains stages and steps

### Stages

- Stages are sections of the pipeline

  ```json
  pipeline {
    stages {
      stage('Test') {
      }
      stage('Build') {
      }
      stage('Deploy') {
      }
    }
  }
  ```

### Steps

Steps are instructions that Jenkins follows to complete each stage
Each stage must have a step

- Checking code
- Running tests
- Compiling code
- Archiving artifacts

By breaking down the pipeline into stages and steps, your automation becomes easier to read, maintain, and troubleshot

```json
pipeline {
  stages {
    stage('Build') {
        echo "Compiling code..."
        sh "mvn package -DskipTests"
    }
  }
}
```
