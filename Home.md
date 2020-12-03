Welcome to the jenkins-master-container wiki!

1. start container with proxy and mount ssh keys for continunity

docker run \
--user root \
--env http_proxy=http://10.199.201.184:3129 \
--env https_proxy=http://10.199.201.184:3129 \
-d --restart on-failure \
-v /data01/jenkins_home:/var/jenkins_home \
-v /data01/jenkins_sshkeys:/root/.ssh \
-p 8080:8080 -p 50000:50000 \
jenkinsci/blueocean:latest
