Welcome to the refactoring-ms wiki!
Install Jenkins on Docker
Assumption: Docker CE is installed.
Step1: docker network create jenkins
Step2: docker volume create jenkins-docker-certs
Step3: docker volume create jenkins-data

Step4: Jenkins Setup on Mac using Docker
docker container run \
  --name jenkins-blueocean \
  --rm \
  --detach \
  --network jenkins \
  --env DOCKER_HOST=tcp://docker:2376 \
  --env DOCKER_CERT_PATH=/certs/client \
  --env DOCKER_TLS_VERIFY=1 \
  --publish 49000:8080 \
  --publish 50000:50000 \
  --volume jenkins-data:/var/jenkins_home \
  --volume jenkins-docker-certs:/certs/client:ro \
  jenkinsci/blueocean

Step5: docker exec Jenkins-blueocean cat /var/jenkins_home/secrets/initialAdminPassword

Clean the cache for github.com for the password change into mackbook
$git credential-osxkeychain erase
host=github.com
protocol=https
Press Enter