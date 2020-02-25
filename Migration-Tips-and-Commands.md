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

Tips for installing Jenkins https://jenkins.io/doc/book/installing/
Tips for changing cleaning cached password of github - https://help.github.com/en/github/using-git/updating-credentials-from-the-osx-keychain


DB Migration for Postgres on Cloud
You have the production data available. It is asked to transfer it to the new environment with the same data as in the production database. Follow the below tips:

Copy the production database and create a dump file for populating in the new database image
Create an empty local database
Import the production dump file to the local database
Cleanup the data in the local database e.g. remove the user accounts and add test users for running automation tests
Create a dump file from the local database
#!/bin/bash// 1. create a dump file from production db
> /usr/local/bin/pg_dump "$PROD_DATABASE_URL" > "$DIR/raw_dump.sql"// 2. URL of the newly created local database is 
// postgres://{user}:{password}@{server}:{port}/{db_name}
// e.g. 
LOCAL_DATABASE_URL=postgres://postgres@localhost:5432/postgres// 3. Import production dump file into local db
> psql "$LOCAL_DATABASE_URL" < "$DIR/raw_dump.sql"// 4. Cleanup the data in local db
> psql "$LOCAL_DATABASE_URL" < "$DIR/clean.sql"// 5. Create dump file from local db
> /usr/local/bin/pg_dump \    
  --no-acl \    
  --no-owner \    
  "$TO_DATABASE_URL" > "$DIR/../seed.sql"
6. Dockerfile: copy the seed.sql to /docker-entrypoint-initdb.d/ as all the sql scripts will be automatically run during container startup

FROM postgres:9.6.6-alpine 
COPY *.sql /docker-entrypoint-initdb.d/
RUN chmod a+r /docker-entrypoint-initdb.d/*
7. Create docker image

docker build -t "$IMAGE_NAME:$NEW_TAG" . 
docker login -u "$DOCKER_USER" -p "$DOCKER_PASS" 
docker push "$IMAGE_NAME:$NEW_TAG"
Hurrah! Everyone in the team can pull down the docker image and run production like database locally for development!

Now, the magic single line of code to run to spin up a production-like database locally is: docker run -p 9999:5432 “$IMAGE_NAME:$NEW_TAG”

// start container from the image, mapping port number from default 5432 to 9999. port mapping can avoid port conflict
> docker run -p 9999:5432 "$IMAGE_NAME:$NEW_TAG"// to connect, using the original local db URL, with port 9999
URL: postgres://postgres@localhost:9999/postgres
One line to spin up multiple databases
There are times where you would want to spin up different databases, e.g. a redis database for caching, a postgresql database for express server…etc. Instead of running docker run… multiple times, we have a quicker way..

Docker Compose
version: '3'services:
  pgdb_dev:
    image: myrepo/my-postgres:1049
    environment:
      POSTGRES_USER: db1
      POSTGRES_PASSWORD: password123
    ports:
      - "9999:5432"
    volumes:
        - ./pgdata:/var/lib/postgresql/data

  redis_dev:
    image: redis:4
    ports:
      - "6379:6379"
In the above docker-compose.yml, we define 2 database services to start: pgdb_dev and redis_dev. pgdb_dev uses the image we created before. Also, we passed in the environment variables to define the user and password of the database. According to the documentation of our base postgres image, in the absence of POSTGRES_DB environment variable, POSTGRES_USER will be used. Therefore the connection URL to this pgdb_dev is: postgres://db1:password123@localhost:9999/db1

To save the state of the docker compose, we use volumes, which saves the docker postgres data onto our local desktop ./pgdata folder. To avoid port conflict, we can map the default 5432 to a different port in 9999.

This time, the magic one line code to run is: docker-compose up and both of the defined services, pgdata_dev and redis_dev will be up and running!

