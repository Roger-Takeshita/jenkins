# JENKINS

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
