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

# Applying to the EMSI website and Admin Portal

In the EMSI website and Admin Portal, we will be using Jenkins and Docker for our development pipeline. 

We will primarily be using Docker to create images from a commit, upload images to a private registry, pulling those a specific tagged image from a Jenkins build step, and running those as Docker containers. In production, we would like to leverage Docker orchestration technologies to scale up our servers. 

We will be using Jenkins to automate the steps and implement CI/CD development. Details for the pipeline and jobs can be found below.

## Jenkins Pipeline

sd

## Jenkins Jobs

### s

asd

### a

asd
