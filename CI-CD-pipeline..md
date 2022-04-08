## Goal:
The goal was to implement continuous integration and continuous deployment (CI-CD) for the application.

## Steps:
We created CI-CD for our project using Jenkins. The steps involved are as follows:
1. Jenkins will poll any changes pushed in the git repository of the specific branches.
2. If it finds a push, it builds the image locally.
3. It then logins to the docker hub and pushes the newly built image.
4. It then login's to Kubernetes master and restarts the service which was recently updated.
5. It logs out of the Kubernetes master.
6. It logs out of the docker hub.

## About the JenkinsFile:
The JenkinsFile is functional and is monitored for each branch in the application. All the JenkinsFile can be found in branch ``` ci-cd-setup ```
### Stages in JenkinsFile:
```
stage('Initialize') {
            steps {
                script {
                    properties([pipelineTriggers([pollSCM('* * * * *')])])
                }
                git branch: 'ci-cd-setup' , url: 'https://github.com/airavata-courses/terra.git'
            }
        }
```
This stage is the initializing stage. The Git repository will be monitored on the branch, ``` ci-cs-setup ```. The JenkinsFile will scan for the recent pushes.
