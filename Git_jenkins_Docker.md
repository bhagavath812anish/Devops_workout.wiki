$ wget http://mirrors.jenkins-ci.org/war/latest/jenkins.war

$sudo cp jenkins.war /var/lib/tomcat7/webapps/

$sudo service tomcat7 restart

$cd /usr/share/tomcat7

$sudo mkdir .jenkins

$sudo chown -R tomcat7:nogroup .jenkins
------------------------------------------------------------------
