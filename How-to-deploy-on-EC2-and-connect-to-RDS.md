1. Create an RDS instance following its tutorial. Import your schema and data if necessary(can use MySQLWorkbench). In the security group, you need to change the inbound SSH traffic from your IP address to anyone:
   MySQL TCP 3306 0.0.0.0/0

2. Create an EC2 instance. Leave data tier blank. Choose default VPC and the security group associated with your RDS instance. You also setup the security group inbound traffic as following:
   HTTP TCP 80 0.0.0.0/0
   Custom TCP Rule TCP 8080 0.0.0.0/0
   SSH TCP 22 0.0.0.0/0

3. Use the chmod command to make sure that your private key file isn't publicly viewable:
   "chmod 400 /path/your-key-pair.pem"

4. Use the ssh command to connect to the instance:
   "ssh -i /path/your-key-pair.pem ec2-user@ec2-34-216-193-55.us-west-2.compute.amazonaws.com"
   or 
   "sudo ssh -i /path/your-key-pair.pem ec2-34-216-193-55.us-west-2.compute.amazonaws.com -l ec2-user"
   Then enter "yes".

5. Check Java version. Install Java if it doesn't exist: "sudo yum install java-1.8.0-openjdk". Then type "exit" to logout.

6. Use the scp command to transfer your .jar file(usually in .../build/libs) to the instance:
   "scp -i /path/your-key-pair.pem /path/LogpieShoppingTool-1.0.jar ec2-user@ec2-34-216-193-55.us-west-2.compute.amazonaws.com:~"

7. Connect to the instance again. Use the nohup to run your service in background.  
   "sudo nohup java -jar LogpieShoppingTool-1.0.jar --server.port=80 &"
_*On linux ports below 1024 can be opened only by root, so the port 80 is restricted by default. If you want your service on port 80, you need use "sudo" and "--server.port=80" to specify. _

8. After everything is done, you could use DNSPOD to add A record(EC2 instance end point) to your unique domain.

Complete.
    

