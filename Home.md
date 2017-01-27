skype installation steps :

sudo add-apt-repository "deb http://archive.canonical.com/ $(lsb_release -sc) partner"
sudo apt-get update 
sudo apt-get install skype


firefox installation steps :

sudo apt-get update
sudo apt-get install firefox -y
wget https://ftp.mozilla.org/pub/firefox/releases/45.0/linux-x86_64/en-US/firefox-45.0.tar.bz2
tar -xjf firefox-45.0.tar.bz2
sudo rm -rf  /opt/firefox
sudo mv firefox /opt/firefox45
sudo mv /usr/bin/firefox /usr/bin/firefoxold
sudo ln -s /opt/firefox45/firefox /usr/bin/firefox
sudo apt-get install xvfb -y


Java installation steps: 

Java 1.7 steps :

http://stackoverflow.com/questions/16263556/installing-java-7-on-ubuntu

sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java7-installer
sudo apt-get install oracle-java7-set-default
java -version

o/p : java version "1.7.0_80"
Java(TM) SE Runtime Environment (build 1.7.0_80-b15)
Java HotSpot(TM) 64-Bit Server VM (build 24.80-b11, mixed mode)

Maven installation steps :

https://www.mkyong.com/maven/how-to-install-maven-in-ubuntu/

apt-cache search maven
sudo apt-get install maven
mvn -version
ls -ls /usr/share/maven
ls -ls /etc/maven

java 1.8 steps :

sudo add-apt-repository ppa:webupd8team/java -y
sudo apt-get update
sudo apt-get install oracle-java8-installer
sudo apt-get install oracle-java8-set-default
java -version

sikuli installtion steps: 


sudo apt-get update
sudo apt-get install sikuli-ide -y
sudo ln /dev/null /dev/raw1394