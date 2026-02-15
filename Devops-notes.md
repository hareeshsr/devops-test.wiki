Welcome to the devops-test wiki!

Jenkins:

sudo docker image ls
Lists all Docker images on the system (with sudo to run with admin privileges).

sudo docker run -p 8080:8080 --name startup-jenkins jenkins/jenkins:lts
Starts a new Docker container named startup-jenkins from the jenkins/jenkins:lts image, mapping container port 8080 to host port 8080 so Jenkins is accessible on localhost:8080.


sudo docker run --name jenkins-docker -v /home/pslearner/jenkins-lab:/var/jenkins_home -p 8081:8080 --restart always jenkins/jenkins:lts
Runs a Jenkins container named jenkins-docker, mounting /home/pslearner/jenkins-lab as Jenkins home, mapping host port 8081 to container port 8080, and configuring the container to always restart automatically.

sudo docker run --name jenkins-docker -v /home/pslearner/jenkins-lab:/var/jenkins_home -p 8081:8080 --restart unless-stopped jenkins/jenkins:lts
Starts a Jenkins container named jenkins-docker with persistent volume, exposing it on port 8081, and set to restart unless explicitly stopped.

sudo docker stop jenkins-docker
Gracefully stops the running jenkins-docker container.

sudo docker start jenkins-docker
Starts the previously created (but stopped) jenkins-docker container.

ssh cloud_user@<Jenkins Server Public IP>
Connects via SSH to the remote Jenkins server as user cloud_user.

ls
Lists files and directories in the current directory (used here to confirm server readiness).

sudo cat /var/lib/jenkins/secrets/initialAdminPassword
Prints the Jenkins initial admin password file content with elevated privileges.

ssh-keygen
Generates a new SSH key pair (public/private) for the current user.

cat .ssh/id_rsa.pub
Displays the contents of the generated SSH public key file.

ssh -l admin -p 53801 localhost help
Uses SSH to connect as admin on port 53801 to the local Jenkins SSH server and runs the help command (listing available CLI commands).

ssh -l admin -p 53801 localhost who-am-i
Uses SSH to connect as admin on port 53801 to the local Jenkins SSH server and runs the who-am-i Jenkins CLI command to show the authenticated user.





