# My CI/CD Assignment Report

Name: _______ruba safsaf_____________

GitHub username: _______rubasaf_____________

Repository URL: _____________https://github.com/rubasaf/cicd-flask-lab_______

Use short sentences. Add the answers requested in the assignment.
Keep passwords, tokens, and private keys out of this report.

## Mission 1 - Meet the Starter Project

Commands used:
git clone
cd cicd-flask-lab
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
python app.py
sudo apt update && sudo apt install -y python3.12-venv
rm -rf .venv
____________________

What happened:
I ran a Python application by setting up the environment on my system.
____________________

What I learned:
How to set up and run the environment
____________________

Problem I faced:
I did not have the python3.12-venv package installed.
____________________

How I fixed it:
I installed it
____________________

What does the Flask application show in your browser?
Ci/cd flask lab 
Hello from ci/cd flask-lab....
____________________

Which files in the repository are related to Jenkins?
jenkinsfile-jenkins
____________________

Why is the application code intentionally simple?
this lab is about CI/CD (Git -> Jenkins -> Test -> Docker),
not about Python programming.
____________________

## Mission 2 - Start Jenkins with Docker

Commands used:
cd jenkins
docker compose up -d
docker compose ps
docker compose exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword

____________________

What happened:
I created a container to run Jenkins
____________________

What I learned:
Jenkins Sections and Settings
____________________

Problem I faced:
no proplem
____________________

How I fixed it:

____________________

Where can you see the full output of a Jenkins build?
consol output
____________________

Where can Jenkins store passwords or tokens safely?
Credentials
____________________

What is the difference between a Job and one Build of that Job?
A Job is the blueprint or configuration defining what to run, while a Build is a single, numbered execution instance of that job at a specific moment in time
____________________

## Mission 3 - Your First Jenkins Pipeline

Commands used:
I didn't use any commands because I created it from the browser
____________________

What happened:
Creating the first pipeline
____________________

What I learned:

____________________

Problem I faced:

____________________

How I fixed it:

____________________

What was the build result?
SUCCESS (Finished: SUCCESS), and the console output printed Hello from Jenkins!
____________________

Which part of the pipeline was the Stage?
Stage Hello
____________________

## Mission 4 - Work Like a Developer

Commands used:
git switch main
git pull
git switch -c feature/first-cicd-change
pytest -q
git add .
git commit -m "Update Flask home page and test"
git push -u origin feature/first-cicd-change


____________________

What happened:
I modified the code in my files, created a new branch and tested running the application Then I pushed my changes to GitHub and opened a Pull Request to merge my branch into the main branch
____________________

What I learned:
Well these are the same steps we repeat for every task  so there’s nothing new here
____________________

Problem I faced:
no proplem 
____________________

How I fixed it:

____________________

## Mission 5 - Complete the Jenkinsfile TODOs

Commands used:
nano Jenkinsfile 
In order to edit the file :
 python3 -m venv .venv
 . .venv/bin/activate
 pip install -r requirements-dev.txt
 pytest -q 
 docker build -t ${IMAGE_TAG} .
 echo "${IMAGE_TAG}" > last-image.txt
 archiveArtifacts artifacts: 'last-image.txt
____________________

What happened:
I have finished writing the Jenkinsfile and completing the pipeline
____________________

What I learned:
How to write pipelines and archive files
____________________

Problem I faced:

____________________

How I fixed it:

____________________

## Mission 6 - Connect Jenkins to Your main Branch

Commands used:
git add . 
git commit 
git push 
____________________

What happened:
Building in Jenkins and viewing the success of the job
____________________

What I learned:
Using the cron syntax with the Poll SCM feature
____________________

Problem I faced:

____________________

How I fixed it:

____________________

## Mission 7 - Watch the Automatic Pipeline

Commands used:
no commandes used 
____________________

What happened:
Pipeline Success
____________________

What I learned:

____________________

Problem I faced:

____________________

How I fixed it:

____________________

Image name in last-image.txt:
devops-flask-app:1
____________________

What event caused Jenkins to start the real pipeline?
Using cron syntax with poll SCM
____________________

Why did we not use a GitHub webhook in this local lab?
Because my computer is running locally on localhost:8080 it is not published to the public internet
____________________

Why is the Docker image tag different between Jenkins builds?
Because we linked the tag to the automated build process such that every build operation receives a new number
____________________

What did Jenkins automate that you previously did manually?
Monitoring the GitHub repository and fetching the code Running automated tests Building a Docker image with a new version number Saving and archiving information about the built image
____________________

## Mission 8 - Broken Pipeline Challenge

Commands used:
git switch main
git pull
git switch -c challenge/failing-test
git add .
git commit -m "Create failing CI test challenge"
git push -u origin challenge/failing-test

____________________

What happened:
Jenkins fetched the code from GitHub but the build failed.
____________________

What I learned:

____________________

Problem I faced:
Jenkins did not recognize the new branch.
____________________

How I fixed it:
Jenkins did not recognize the new branch
____________________

Was a new Docker image created?
No no new Docker image was created
____________________

Why did the later stages not run?
Because the Test stage failed, causing Jenkins to abort the pipeline and skip all subsequent stages
____________________

Which stage protected you from building the broken application?
The Test stage which runs pytest
____________________

## Mission 9 - Final CI/CD Challenge

Commands used:
 git switch -c 
 nano app.py
nano tests/test_app.py
python3 -m venv .venv
source .venv/bin/activate
python app.py
git add
git commit 
git push
____________________

What happened:
Jenkins pulls changes from GitHub and performs a new build process.
____________________

What I learned:

____________________


Problem I faced:
no poplem
____________________

How I fixed it:

____________________

## Final Questions

In one sentence, what is CI in this lab?
CI is automatically pulling code from GitHub running pytest tests and building the app to verify changes
____________________

In one sentence, what part of this workflow feels like CD?
The CD-like part is packaging a release-ready, versioned Docker image and archiving its tag 
____________________

If Test fails, why should Build not continue?
o prevent packaging or deploying broken code
____________________

If Jenkins is local, what would need to change before GitHub could send it a real webhook?
Jenkins must be exposed to the public internet via a public URL/IP or a tunneling tool like ngrok so GitHub can reach it 
____________________

## Optional Extension - Docker Hub

Commands used:

____________________

What happened:

____________________

What I learned:

____________________

Problem I faced:

____________________

How I fixed it:

____________________

## Screenshots

Save 5-6 useful screenshots in `screenshots/` (not one per command):

- The automatic successful pipeline after a merge to `main`
- `docker images` showing the image created by Jenkins
- The final Flask page running from the Jenkins-built image
- The Test stage failed and the later stages skipped
