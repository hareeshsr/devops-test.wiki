Welcome to the devops-test wiki!

Docker:

sudo docker image ls
Lists all Docker images on the system (with sudo to run with admin privileges).

sudo docker run -p 8080:8080 --name startup-jenkins jenkins/jenkins:lts
Starts a new Docker container named startup-jenkins from the jenkins/jenkins:lts image, mapping container port 8080 to host port 8080 so Jenkins is accessible on localhost:8080.


sudo docker run --name jenkins-docker -v /home/pslearner/jenkins-lab:/var/jenkins_home -p 8081:8080 --restart always jenkins/jenkins:lts
Runs a Jenkins container named jenkins-docker, mounting /home/pslearner/jenkins-lab as Jenkins home, mapping host port 8081 to container port 8080, and configuring the container to always restart automatically.

