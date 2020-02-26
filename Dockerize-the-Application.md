Let's assume, you have a nodejs app and you want to create a docker image and run it into Docker container.
Here is the Dockerfile for that
FROM node:4.6
WORKDIR /app
ADD ./app
RUN npm install
EXPOSE 3000
CMD npm start
-----------------------
Reference: https://codefresh.io/docker-tutorial/java_docker_pipeline/
Dockerize the Java based application.
What you need? JRE (OpenJDK without any license restriction to use into production), App jar, 3rd party lib
How to choose base Docker Image for Java Application?
To respond the above question, you would have to answer the following?
* What native packages do you need for your Java application?
* Should you choose Ubuntu or Debian (or even Alpine) as your base image?
* What is your strategy for patching security holes, including packages you are not using at all?
* Do you mind paying extra (money and time) for network traffic and storage of unused files?

Docker Image size plays very import role in the following
n/w latency
storage
service availability and elasticity
security
development agility

## Choose the Alpine Linux Image which is official and around 5MB
## Choose the right Application Server