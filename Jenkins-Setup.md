**Pre-requisites:**
* AWS Development Account
* Basic knowledge with AWS cloud services (EC2 and VPC)
* Comfortable working with terminal
***
1. Launch EC2 instance with the following details
* Instance TypeL: t2.medium
* Region: Oregon (Follow instruction how to connect to created instance via SSH)
***
2. Install Jenkins and the following Jenkins Plugins (Check this Link for video tutorial setting up jenkins in Amazon Ec2)
* Google Login (Config Here)
* Multiple SCMs
* Blue Ocean
* Build Pipeline
* Slack
* Startup Trigger
* SSH Slaves
* Workspace Cleanup
* Cucumber Reports
* Copy Artifact
* Build User Vars Plugin
***
3. Create 5 amazon ec2 instances for jenkins slave.
***
4. Setup ssh config in jenkins master to connect in created ec2 slaves.
* ssh jenkins master and set user as jenkins
* set the values of each EC2 Slaves Public DNS (IPv4), user and IdentityFile ins ssh config.
***
5. Prepare EC2 slave instance.
* connect to each instance and create "bin" and "jenkins" folder in home directory
* set the folder permission and user to each folder by executing below command
* * sudo chmod 775 jenkins
* * sudo chmod 775 bin
* * sudo chown ubuntu:ubuntu jenkins
* * sudo chown ubuntu:ubuntu bin
* go to "bin" folder and download the agent for jenkins slave
* * execute "sudo wget https://<URL of CI>/jnlpJars/slave.jar"
* * execute "sudo apt-get install default-jre"
***
6. Configure jenkins master to connect in slaves
* a. go to Jenkins > Manage Jenkins > Manage Nodes > New Nodes
* * Node Name: reg-server01
* * Permanent Agent: Selected radio button
* * * Remote root directory: /home/ubuntu/jenkins
* * * Labels:reg-server01
* * * Launch Method: Launch agen via execution of command on the master
* * * Launch command: ssh -o StrictHostKeyChecking=no reg01 java -jar /home/ubuntu/bin/slave.jar