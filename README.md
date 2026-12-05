# CLOUD-STORAGE-CREATION-S3-AND-LAUNCHING-AN-EC2-INSTANCE-IN-AWS-
## Name :Mohamed Muzammil
## Reg no:212225100027
# AIM :
To create an AWS account, set up a root user, and create an IAM user with specified permissions.

# PROBLEM STATEMENT :
This experiment involves creating an AWS account, configuring security settings for the root user, and setting up an IAM user. IAM users allow for secure, managed access to AWS resources without exposing the main account's root credentials.

# Procedure:
Sign in to the AWS Management Console:    
• Go to the AWS Management Console and log in with your AWS credentials.   
Navigate to the EC2 Dashboard:   
• Once logged in, locate and click on the "EC2" service in the AWS Management Console.   
Launch an Instance:    
• On the EC2 dashboard, click the "Launch Instance" button.   
Choose an AMI (Amazon Machine Image):   
• Select the operating system and software you want to use for your instance (e.g., Amazon Linux, Ubuntu, Windows).    
• Click "Select" to choose the AMI.   
Choose an Instance Type:    
• Select the type of instance you need (e.g., t2.micro, m5.large) based on your workload requirements.    
• Click "Next: Configure Instance Details".   
Configure Instance Details:    
• Set the number of instances to launch, the availability zone, and other optional settings like networking and security.    
• Click "Next: Add Storage".   
Configure Storage:    
• Specify the size and type of storage for your instance.    
• Click "Next: Add Tags".   
Add Tags (Optional):    
• Add tags to your instance for easier identification and management.    
• Click "Next: Configure Security Group".    
Configure Security Group:    
• Choose or create a security group to control inbound and outbound traffic to your instance.     
• Click "Review and Launch".    
Review and Launch:    
• Review all the configurations and click "Launch".    
Create a Key Pair (if you haven't already):     
• You'll be prompted to create a new key pair or choose an existing one.     
• Download the key pair (.pem file) and store it securely.    
Launch the Instance:     
• Click "Launch Instance" to start the instance creation process.    
Connect to your Instance:    
• Once the instance is running, you can connect to it using SSH (for Linux) or RDP (for Windows).     
• Use the key pair you downloaded earlier to connect.    

# output

<img width="1916" height="1075" alt="Screenshot 2026-10-31 082352" src="https://github.com/user-attachments/assets/da9950d7-e952-43f1-9046-7bcd45deed3d" />

<img width="1901" height="1073" alt="Screenshot 2026-10-31 083427" src="https://github.com/user-attachments/assets/fc25ef15-7cc5-4b78-a93f-a63ecef842ff" />

<img width="1906" height="1072" alt="Screenshot 2026-10-31 084104" src="https://github.com/user-attachments/assets/5af7a77e-fa7b-4e2f-baba-a0e4a7aa0039" />

<img width="1783" height="612" alt="image" src="https://github.com/user-attachments/assets/8eccdb37-b4a0-42e0-9d51-e9483017ba4b" />

<img width="1910" height="1042" alt="Screenshot 2026-10-31 085249" src="https://github.com/user-attachments/assets/6b2584f5-6818-4a1f-b6ed-12e23bc54c59" />

# RESULT
The AWS account was successfully created, with set up for the root user . Additionally, an IAM user was created with specified permissions, allowing for secure, controlled access to AWS resources without the use of the root account.
