# Overview

## Jenkins 

Jenkins is a tool that helps run automated tasks or jobs. Often it is used to support Continuous Integration/Continuous Delivery (CI/CD). In a Jenkins Delivery Pipeline, the pipeline often includes builds, tests, deploy, and promotion jobs where a specific build of a project moves up different environments. Eventually the change is pushed to production and distributed to end users.

## Docker

Docker is a tool that enables the bundling of code into containers. These containers are separated from the host system in such a way that they can be run on other machines with minimal configuration. Additionally, they can be orchestrated to be deployed in swarms across multiple machines.

## Using Jenkins and Docker Together

Both tools serve different purposes. However, combining them together, you can create highly scalable applications that are continuously deployed via an automated development pipeline. We may choose to build docker images for each commit and push them to a docker registry. We can even automatically deploy a specific docker image in different environments and rollback production releases by specifying the previous build number.

## Notable Jenkins Plugins

[GitHub Plugin](https://wiki.jenkins.io/display/JENKINS/GitHub+Plugin) helps us watch any commits we make to a specific branch on a Github repo and execute a Jenkins Job following a change.

[Delivery Pipeline Plugin](https://wiki.jenkins.io/display/JENKINS/Delivery+Pipeline+Plugin) helps display an aggregated view of a delivery pipeline so we can track the progress of a build in different environments. 

[Promoted Builds Plugin](https://wiki.jenkins.io/display/JENKINS/Promoted+Builds+Plugin) helps us create manual steps to promote certain builds up the environment chain and permission which Jenkins users can execute the promotion.

[Version Number Plugin](https://wiki.jenkins.io/display/JENKINS/Version+Number+Plugin) helps us customize the format of the build number rather than displaying a single number. For example, if I wanted to know the year, month, date, and number of builds done that day in a single build number string, I could customize the build number to appear as follows: 19.3.1.5 (yy.mm.dd.b).

# Applying to the EMSI website and Admin Portal

In the EMSI website and Admin Portal, we will be using Jenkins and Docker for our development pipeline. The pipeline will be Continuous Integration and Continuous Delivery. We will have 3 environments (DEV, STAGE, and PROD), each with their own firebase projects, API keys, and deployed URL (port number).

We will be primarily using Docker to develop on our local machines and deploy to our Digital Oceans droplets. The Dockerfile will be located in the source code and will generate a NodeJS image for the EMSI project containing the package.json and all dependencies. During development, we will manually

We will primarily be using Docker to create images from a commit, upload images to a private registry, pulling those a specific tagged image from a Jenkins build step, and running those as Docker containers.

In production, we would like to leverage Docker orchestration technologies to scale up our servers. 

Details for the pipeline and jobs can be found below.

## Jenkins Pipeline

**DEV**
1. DEV:Build
2. DEV:Test
3. DEV:Deploy

**STAGE Promotion**
1. STAGE:Promotion

**STAGE**
1. STAGE:Build
2. STAGE:Test
3. STAGE:Deploy

**PROD Promotion**
1. PROD:Promotion

**PROD**
1. PROD:Build
2. PROD:Test
3. PROD:Deploy

## Jenkins Jobs

Note that each environment should have their own preconfigured build parameters such as api keys and JSON config data.

Each environment also has its own port number to deploy the application as well as a test port number to run e2e tests without impacting the deployed application.

For e2e tests, because this is running on a server, we'd need to use a base docker image that supports headless chrome.

Each job should send email to admin whenever a job finishes for both success and failed states.

### DEV:Build
This job is the first one on the delivery pipeline. It is automatically executed by watching the "dev" branch and can optionally manually be triggered by passing in a branch name. 

Given the branch, this job will tag the latest commit on the branch with an incrementing number referred to as the build number. 

It will then use a Docker file to create a docker image with the build number and changes associated via git check out and npm install.

Afterwards, it should push this tagged image to the private docker registry and clean up the docker child images on the machine resulting from the build.

It should then automatically trigger the DEV:Test job on success and pass in the current build number.

If anything failed, it should clean up the docker child images.

### DEV:Test

This job should take in the build number from DEV:Build.

Using the build number, this job should retrieve the docker image from the registry associated with this build number.

Afterwards, it should run the container, pass in all build params as env variables, and expose the DEV TEST PORT number.

Given the bash shell, it should then run unit tests and e2e tests in parallel.

When successful, it should stop the container and clean up as well as trigger the DEV:Deploy job with the current build number.

Otherwise, it should fail the job and clean up.

### DEV:Deploy

This job should stop the current container for this environment and then start the container with the current build number and the DEV port number.

On successful deploy, it should trigger STAGE:Promotion with the current build number.

### STAGE:Promotion

This job should use the promoted builds plugin to create a permissioned promote button.

On pressing the promote button, it should trigger STAGE:Build with the build number.

### STAGE:Build

Ideally, the build number should already exist. So this job will just verify that the docker image with the build number exists, and then clean up.

### STAGE:Test

Should follow DEV:Test, except with stage build parameters.

### STAGE:Deploy

Should follow STAGE:Deploy, except with stage parameters.

### PROD:Promotion

Should follow STAGE:Promotion, except trigger PROD:Build on promote.

### PROD:Build

Should follow STAGE:Build.

### PROD:Test

Should follow STAGE:Test, except with prod build parameters.

### PROD:Deploy

Should follow STAGE:Deploy, except with prod build parameters.

