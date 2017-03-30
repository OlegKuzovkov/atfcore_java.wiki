# Jenkins host configuration (Ubuntu 16.04)

## General installations

sudo apt-get update
sudo apt-get install git

### Jenkins Installation and configuration

1. Follow instruction using [link](https://tecadmin.net/install-jenkins-in-ubuntu/#) to install Jenkins on Ubuntu 16.04
2. Add Jenkins user to sudo group and specify nopass execution for it using instruction:
execute "sudo visudo", put "jenkins ALL=(ALL) NOPASSWD: ALL" in the end of the file and save the changes

## Allure installation and configuration

1. Install 'Allure Jenkins Plugin' in Jenkins
2. Configure it using [link](http://wiki.qatools.ru/display/AL/Allure+Jenkins+Plugin)
3. Add `JAVA_ARGS="\"-Dhudson.model.DirectoryBrowserSupport.CSP=default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline';\""` to the /etc/default/jenkins config file
4. Restart jenkins: `sudo service jenkins stop`, `sudo service jenkins start`

## JAVA 8 installation

Use [link](https://www.atlantic.net/community/howto/install-java-jre-jdk-on-ubuntu-16-04/) instuctions to install JAVA

## Install Docker

Use [link](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04) to install docker

## Using Selenium Docker

All the instructions can be found [here](https://github.com/SeleniumHQ/docker-selenium)