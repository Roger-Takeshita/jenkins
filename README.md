# JENKINS

- [learning-jenkins](https://github.com/LinkedInLearning/learning-jenkins-3981454)
- [essential-jenkins](https://github.com/LinkedInLearning/essential-jenkins-2468076)
- Pipeline
  - [Syntax](http://localhost:8181/job/complex-pipeline/pipeline-syntax/)
- Steps
  - [Basic Steps](https://www.jenkins.io/doc/pipeline/steps/workflow-basic-steps/)
  - [Additional pipeline steps for tools and plugins](https://www.jenkins.io/doc/pipeline/steps)
- Expressions
  - [Operators](https://groovy-lang.org/operators.html)
- Plugins
  - [Copy Artifact Plugin](https://plugins.jenkins.io/copyartifact/)

## Table of Contents

<details>
  <summary id='table-of-contents'>
    <strong>Table of Contents</strong>
  </summary>

<!-- Begin Table of Contents GFM -->

- [Installation](#installation)
  - [MACOS](#macos)
  - [Docker](#docker)
  - [Uninstall Plugins](#uninstall-plugins)
- [Job](#job)
- [Start Building](#start-building)
- [Pipelines](#pipelines)
  - [Stages](#stages)
  - [Steps](#steps)
  - [Variables](#variables)
  - [Conditional Expressions](#conditional-expressions)
  - [Manual Approvals](#manual-approvals)
  - [Jenkinsfile](#jenkinsfile)
  - [GitHub Webhook](#github-webhook)
  - [Scripts](#scripts)
  - [Distribute Builds with Agents](#distribute-builds-with-agents)
    - [Node Types](#node-types)
  - [Artifacts](#artifacts)
    - [Fingerprinting](#fingerprinting)
    - [Tests](#tests)

<!-- End Table of Contents -->

</details>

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

### Uninstall Plugins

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

- [Pipeline Syntax](http://localhost:8181/job/complex-pipeline/pipeline-syntax/)

- Stored in a file named `Jenkinsfile`
- Can be versioned in a code repository
- Configure Jenkins jobs
- Contains stages and steps

Jenkins supports two types of pipelines:

- Scripted
- Declerative

**Scripted**

- Starts with the word `node`

  ```json
  node { }
  ```

- Based on `Groovy-based DSL` language

**Declerative**

- Starts with the word `pipeline`

  ```json
  pipeline { }
  ```

- Specifically designed for configuring Jenkins projects as code
- A declerative pipeline configuration has 3 required sections
  - agent section
  - stage section
    - step section (minimum 1)

```json
pipeline {
  agent any
  stages {
    state('Hello') {
      steps {
        echo "Hello World"
      }
    }
  }
}
```

- `Agent` specifies where pipeline steps will be run
  - `any`: Run the pipeline on the first available system
  - `label`: `agent { label 'linux' }` Run on a sytem with this label
  - `docker`: `agent { docker { image 'maven } }` Run the pipeline inside a docker container using the specified image
  - `none`: Defer agent selection to stages, this is usefull to run different agents for each step in the pipeline

### Stages

- Stages are sections of the pipeline
- This where we run programs and commands

  ```json
  pipeline {
    stages {
      stage('Build') {
        steps {
          echo 'This is the build step'
        }
      }
      stage('Test') {
      }
      stage('Deploy') {
      }
    }
  }
  ```

  ```json
  pipeline {
      agent any
      stages {
          stage('Requirements') {
              steps {
                  echo 'Getting Requirements....'
              }
          }
          stage('Build') {
              steps {
                  echo 'Building....'
              }
          }
          stage('Test') {
              steps {
                  echo 'Testing..1'
                  echo 'Testing..2'
                  echo 'Testing..3'
              }
          }
          stage('Report') {
              steps {
                  echo 'Reporting....'
              }
          }
      }
  }
  ```

### Steps

- [Basic Steps](https://www.jenkins.io/doc/pipeline/steps/workflow-basic-steps/)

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

- `echo` print message
- `git` check out code from git repo
- `sh` run shell script or local command
- `archiveArtifacts` Archive artifacts

### Variables

- Environment
- Current Build
- Parameters

**Environment Variables**

- Name with all capital letters
- Can be set globally or locally

- Global Variables

  ```json
  pipeline {
    agent any
    environment {
      MIN_SIZE = 1
      MAX_SIZE = 10
    }
  }
  ```

- Local Variables

  ```json
  ...
  stage {
    stage('Scale by 10x') {
      environment {
        MIN_SIZE = 1
        MAX_SIZE = 10
      }
      ...
    }
  }
  ```

- How to use

  ```json
  step {
    echo "${env.MAX_SIZE}"
  }

  // or

  step {
    echo "${MAX_SIZE}"
  }
  ```

**currentBuild Variables**

- Values refer to the currently running build
- Properties of the variables names `currentBuild`:
  - `currentBuild.startTimeInMillis`
  - `currentBuild.duration`
  - `currentBuild.currentResult`

```json
pipeline {
    agent any
    environment {
        MAX_SIZE = 10
        MIN_SIZE = 1
    }
    stages {
        stage('Default Scale') {
            steps {
                echo "MAX_SIZE = ${env.MAX_SIZE}"
                echo "MIN_SIZE = ${env.MIN_SIZE}"
            }
        }
        stage('Scale by 10x') {
            environment {
                MAX_SIZE = 100
                MIN_SIZE = 10
            }
            steps {
                echo "MAX_SIZE = ${env.MAX_SIZE}"
                echo "MIN_SIZE = ${env.MIN_SIZE}"
            }
        }
    }
}
```

**Parameters**

- Must include a name, default value, and description
- Use all capital letters in the name for easy identification
- Parameters types:
  - String
  - Text
  - Boolean
  - Choice
  - Password
- **Pipeline parameters aren't available immediately after being defined**
  - Jenkins applies parameters after the first run
  - The first run may encounter errors, if default values are not available
  - This also applies when parameters are added or changed

```json
pipeline {
  agent any
  parameters {
    ...
  }
}
```

```bash
"${params.PARAMETER_NAME}"
```

- String

  ```json
  string(
    name: 'FATHER',
    defaultValue: 'Hiroshi',
    description: 'Enter your father\'s name.'
  )
  ```

- Text

  ```json
  text(
    name: 'PHRASE',
    defaultValue: 'It was the best of times, it was the worst of times, ...',
    description: 'Enter your favorite phrase from a Charles Dickens book.'
  )
  ```

- Boolean

  ```json
  booleanParam(
    name: 'RUN_TESTS',
    defaultValue: false,
    description: 'Toggle this value to run tests.'
  )
  ```

- Choice

  ```json
  choice(
    name: 'AWS_REGION',
    choices: [
      'us-east-1',
      'us-east-2',
      'us-west-1',
      'us-west-2'
    ],
    description: 'Select a region for deployment.'
  )
  ```

- Password

  ```json
  password(
    name: 'DATABASE_PASSWORD',
    defaultValue: 'DATABASE_PASSWORD',
    description: 'Enter the database password.'
  )
  ```

```json
pipeline {
    agent any
    parameters {
        string(name: 'FATHER',
               defaultValue: 'Vader',
               description: 'Enter Your father’s name')

        text(name: 'PHRASE',
                description: 'Enter your favorite phrase from a Charles Dickens Book',
                defaultValue: 'It was the best of times, it was the worst of times,\nit was the age of wisdom, it was the age of foolishness,\nit was the epoch of belief, it was the epoch of incredulity,\nit was the season of light, it was the season of darkness,\nit was the spring of hope, it was the winter of despair.')

        booleanParam(name: 'RUN_TESTS',
                defaultValue: false,
                description: 'Toggle this value to run tests.')

        choice(name: 'AWS_REGION',
                choices: ['us-east-1', 'us-east-2', 'us-west-1', 'us-west-2'],
                description: 'Select the AWS region for deployment.')

        password(name: 'DATABASE_PASSWORD',
                defaultValue: 'DATABASE_PASSWORD',
                description: 'Enter the database password')
    }
    stages {
        stage('Example') {
            steps {
                echo "I am your father.  My name is ${params.FATHER}"
                echo "My favorite phrase is ${params.PHRASE}"
                echo "Will I rule the universe? ${params.RUN_TESTS}"
                echo "I live in ${params.AWS_REGION}"
                echo "Can I tell you a secret? ${params.DATABASE_PASSWORD}"
            }
        }
    }
}
```

### Conditional Expressions

- [Operators](https://groovy-lang.org/operators.html)

- We use the `when` keyword
- Condition for when:
  - branch
  - environment
  - expression

```json
pipeline {
  agent any
  stages {
    stage('xyz') {
      when {}
    }
  }
}
```

- **Branch**
  - It's used when we interact with version control like github

  ```json
  when { branch 'default' }
  when {
    environment name: 'DEPLOY_TO',
    value: 'production'
  }
  ```

- **Expressions**

  ```json
  when {
    expression {
      params.ENVIRONMENT == 'PRODUCTION'
    }
  }
  ```

### Manual Approvals

```json
pipeline {
  agent any
  stages {
    stage('XYZ') { steps {
        input message: 'Confirm deployment to production...',
        ok: 'Deploy'
      }
    }
  }
}
```

```json
pipeline {
    agent any
    parameters {
        choice(name: 'ENVIRONMENT',
            choices: ['DEVELOPMENT' , 'STAGING', 'PRODUCTION'],
            description: 'Choose the environment for this deployment')
    }

    stages {
        stage ('Build') {
            steps {
                echo "Building..."
            }
        }
        stage ('Deploy to non-production environments') {
            when {
                // Only deploy if the environment is NOT production
                expression { params.ENVIRONMENT != 'PRODUCTION' }
            }
            steps {
                echo "Deploying to ${params.ENVIRONMENT}"
            }
        }
        stage ('Deploy to production environment') {
            when {
                expression { params.ENVIRONMENT == 'PRODUCTION' }
            }
            steps {
                input message: 'Confirm deployment to production...', ok: 'Deploy'
                echo "Deploying to ${params.ENVIRONMENT}"
            }
        }
    }
}
```

### Jenkinsfile

- Can be stored along with other project files
- Tracks changes to the pipeline configuration
- Supports GitOps approach by using the repo as the single source of truth
- Changes are reviewed before being merged and applied using automation

```json
pipeline {
    agent any
    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['DEVELOPMENT', 'STAGING', 'PRODUCTION'],
            description: 'Select target environment.'
        )
        password(
            name: 'API_KEY',
            defaultValue: '123ABC',
            description: 'Enter API key'
        )
        text(
            name: 'CHANGELOG',
            description: 'Enter the filename without expression',
            defaultValue: ''
        )
    }
    stages {
        stage('Test') {
            steps {
                echo "Testing ${params.ENVIRONMENT} env."
            }
        }
        stage('Deploy') {
            when {
                expression { params.ENVIRONMENT == 'PRODUCTION' }
            }
            steps {
                echo "Deploying to:"
                echo "   Environment = ${params.ENVIRONMENT}"
                echo "   API Key = ****"
                echo "   Log File = ${params.CHANGELOG}.log"
            }
        }
        stage('Report') {
            environment {
                REPORT_FILE = "${params.ENVIRONMENT}.log"
                CHANGELOG= "${params.CHANGELOG}"
            }
            steps {
                sh '''
                    echo "System Report - $(date)$" >> "$REPORT_FILE"
                    echo "${CHANGELOG}" >> "$REPORT_FILE"
                '''
                archiveArtifacts allowEmptyArchive: true, artifacts: '*.log', fingerprint: true, followSymlinks: false, onlyIfSuccessful: true
            }
        }
    }
}
```

### GitHub Webhook

- The webhook is used to automatically deploy the your repo
- [Github Webhook](https://github.com/Roger-Takeshita/jenkins/settings/hooks)
  - Payload URL: `http://localhost:8181/github-webhook/`
  - Content type: `application/json`
  - Secret: `` (empty)
  - Which events would you like to trigger this webhook?: `Just push event`
  - Active: ✅

> After adding a webhook, github will ping the jenkins server to check connection

### Scripts

- Supporting files and scripts can be stored in the repo with Jenkinsfile
- Jenkins can run build commands and scripts from the pipeline
- Jenkins has two build steps
  - `sh(...)`: Run shell commands on Linux, macOS
  - `bat(...)`: Run shell commands no Windows

**Relative Path**

- `sh('./scripts/build.sh')`
- `bat('..\scripts\build.bat')`

**Absolute Path**

- `sh('/bin/build.sh')`
- `bat('C:\bin\build.bat')`

**Change directory**

```bash
dir("${env.WORKSPACE}/environments/test")
sh('''
  terraform init
  terraform plan
''')
```

### Distribute Builds with Agents

- Best practice is to limit jobs that are run on the controller and free up resources
- `Node`: a server or system connected to a Jenkins controller
- `Agent`: a process running on a node that manages jobs and reports status to the Jenkins controller

```json
pipeline {
    agent { label 'linux' }
    tools {
      maven 'Maven-3.8.4'
    }
    stages {
        stage('Source') {
            steps {
                sh 'mvn --version'
                sh 'git --version'
                git branch: 'main',
                    url: 'https://github.com/LinkedInLearning/essential-jenkins-2468076.git'
            }
        }
        stage('Clean') {
            steps {
                dir("${env.WORKSPACE}/Ch04/04_02-ssh-agent"){
                    sh 'mvn clean'
                }
            }
        }
        stage('Test') {
            steps {
                dir("${env.WORKSPACE}/Ch04/04_02-ssh-agent"){
                    sh 'mvn test'
                }
            }
        }
        stage('Package') {
            steps {
                dir("${env.WORKSPACE}/Ch04/04_02-ssh-agent"){
                    sh 'mvn package -DskipTests'
                }
            }
        }
    }
}
```

```json
pipeline {
    agent {
        docker { image 'public.ecr.aws/docker/library/maven:3.9-sapmachine' }
    }
    stages {
        stage('Source') {
            steps {
                sh 'mvn --version'
                sh 'git --version'
                git branch: 'main',
                    url: 'https://github.com/LinkedInLearning/essential-jenkins-2468076.git'
            }
        }
        stage('Clean') {
            steps {
                dir("${env.WORKSPACE}/Ch04/04_03-docker-agent"){
                    sh 'mvn clean'
                }
            }
        }
        stage('Test') {
            steps {
                dir("${env.WORKSPACE}/Ch04/04_03-docker-agent"){
                    sh 'mvn test'
                }
            }
        }
        stage('Package') {
            steps {
                dir("${env.WORKSPACE}/Ch04/04_03-docker-agent"){
                    sh 'mvn package -DskipTests'
                }
            }
        }
    }
}
```

#### Node Types

- **SSH nodes:**
  - Connect to server using SSH keys
  - System must accept SSH connections
  - A user and key must be in place for Jenkins to use
  - Java must be installed

- **Docker nodes:**
  - Run jobs in new containers on each build
  - Docker process must be running on the node

- Agent configuration

  ```json
  agent {
    label 'linux'
  }
  ```

  ```json
  agent {
    docker ...
  }
  ```

- Tool configuration

  ```json
  tools {
    maven 'Maven-3.8.4'
  }
  ```

### Artifacts

Install Docker on the Jenkins server

- Docker images
- Zip files
- Reports

```json
post {
  always {
    archiveArtifacts
      allowEmptyArchive: true,
      artifacts: 'report.txt',
      fingerprint: true,
      followSymlinks: false,
      onlyIfSuccessful: true
  }
}
```

the `post` section runs after all steps of the pipeline

- `Copy Artifact plugin`
  - [Copy Artifact Plugin](https://plugins.jenkins.io/copyartifact/)
  - Build step for pulling artifacts from another job
  - Pipeline option for granting permision to copy artifacts

  ```json
  copyArtifacts projectName: 'create-artifact',
    filter: 'report.txt',
    fingerprintArtifacts: true,
    selector: lastSuccessful()

  options {
    copyArtifactPermission 'read-artifact'
  }
  ```

#### Fingerprinting

- Jenkins generates an `MD5 checksum` created using the artifact contents
  - This checksum and the job where it was created are tracked in an internal database. This becomes the file's fingerprint
- Jenkins can then can use the fingerprint to determine what jobs either created or accessed a file

```json
pipeline {
    agent any
    options {
        copyArtifactPermission 'read-artifact'
    }
    stages {
        stage('Create-Artifact') {
            steps {
                // the `set` command is a built-in shell command that
                // prints the name and values of all variables visible
                // to the shell's environment.
                // https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html
                //
                // The following uses the `sh` build step to run the
                // `set` command on the local system.  Note that if this
                // pipeline is run on a system that does not have a
                // built-in `set` command, any builds of the pipeline
                // will fail.  This may be the case on systems running
                // Windows OS with Powershell.
                sh "set > report.txt"
            }
        }
    }
    post {
        always {
            archiveArtifacts allowEmptyArchive: true,
                artifacts: 'report.txt',
                fingerprint: true,
                followSymlinks: false,
                onlyIfSuccessful: true
        }
    }
}
```

```json
pipeline {
    agent any
    stages {
        stage('Read-Artifact') {
            steps {
                copyArtifacts projectName: 'create-artifact',
                    filter: 'report.txt',
                    fingerprintArtifacts: true,
                    selector: lastSuccessful()
            }
        }
    }
}
```

#### Tests

**JUnit**

- Originally developed for Java test reports
- Has become a standard format for test reports

**JUnit plugin**

- Collects and publishes test reports as graphs
- Tracks trends in test results

**Cored coverage**

- Measures the code covered during testing

**Code Coverage API plugin**

- Collects and publishes code coverage reports

**Popular report formats**

- JaCoCo
- Cobertura
