following https://abh.ai/blog/how-set-jenkins-and-dev-servers-home-using-raspberry-pi with my linux box sitting on a old macbook
* also following https://dev.to/zduey/how-to-set-up-an-ssh-server-on-a-home-computer to just verify I can call from one PC to another via SSH
  * while trying to prove I could ssh in, I found that this page said to look for wlan, but it was not that, it was wlp3s0

## Install openssh-sever
hit a problem with it not being able to find stuff
ran apt-get update

had to do this answer for the particular PUB KEY it said was missing https://stackoverflow.com/questions/49877401/apt-get-update-error-related-with-kubeadm

After doing that, switched to this guide as it seems more complete https://www.gdcorner.com/2019/12/27/JenkinsHomeLab-P1-MasterSetup.html
* ran using docker https://batmat.net/2018/09/07/how-to-run-and-upgrade-jenkins-using-the-official-docker-image/. 
  * Specified Jenkins version 2.277.4 since that was the latest stable release right now (05/20/2021). 
  * Also, called it jenkins-master instead of jenkins-production
  * had to `sudo mkdir /var/jenkins_home`
