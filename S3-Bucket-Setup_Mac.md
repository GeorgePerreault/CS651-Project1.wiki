AWS S3 Setup for Mac:

YouTube Link = https://www.youtube.com/watch?v=ZgD3jEvvef8

1. Create an S3 Bucket:

![Screenshot 2025-03-05 at 3 38 21 PM](https://github.com/user-attachments/assets/2ef84b31-9afd-40cc-ac84-3c961447a808)


2. Upload Website Files

![Screenshot 2025-03-05 at 3 43 15 PM](https://github.com/user-attachments/assets/496c0623-6d7a-41d6-8ace-6660fc481863)

3. Enable Static Website Hosting

![Screenshot 2025-03-05 at 3 46 31 PM](https://github.com/user-attachments/assets/e5a68030-12ba-45ef-824c-10d4035ffdc0)

![Screenshot 2025-03-05 at 3 47 38 PM](https://github.com/user-attachments/assets/ed8d5c81-2f5e-4da4-8634-ed87f24a8ff0)

4. Set Bucket Policy (Public Access)

![Screenshot 2025-03-05 at 6 32 21 PM](https://github.com/user-attachments/assets/883233de-ec98-4588-b35b-15ea2c09a010)

5. Test Your Website

![Screenshot 2025-03-05 at 6 34 18 PM](https://github.com/user-attachments/assets/fadc227b-e987-4229-8a1a-56c61f770454)

![Screenshot 2025-03-05 at 6 34 52 PM](https://github.com/user-attachments/assets/4eeed3c2-3c46-4398-8b95-650c15f1f358)



Special Issue 1 – What happens when an instance stops running?

Data Loss on Stop

Key Issue:
When you stop an EC2 instance, the data on the root volume (Ephemeral Storage) may be lost if it's an instance store volume.

Solution - Create AMI Backup:
Before stopping, create an Amazon Machine Image (AMI).
AMI captures:
System configuration
Installed software
Data on the root volume (if using EBS, data is retained)
Steps to Create AMI
Go to EC2 Console → Instances.
Select the instance.
Actions → Create Image.
Name your AMI and configure storage options.
Create the AMI.
Reinstating Instance
When you want to restore, launch a new EC2 instance using the saved AMI.
It will be an exact copy of the original system.
Cost Considerations
Storing AMIs incurs S3 storage costs.
Standard storage rates apply (around $0.023/GB per month).
Additional snapshot storage costs apply for incremental backups.
Special Issue 2 – What happens when you reboot the instance?
Key Issue:
When you reboot an EC2 instance, the public IP address changes.
This breaks any previously shared URLs.
Solution 1 - Use Elastic IP (EIP)
Elastic IP is a static IPv4 address you can assign to an instance.
Even after reboot or stop/start cycles, the Elastic IP remains the same.
Steps to Assign Elastic IP
Go to EC2 Console → Elastic IPs.
Allocate a new Elastic IP.
Associate it with your EC2 instance.
Cost Considerations
Elastic IP is free if assigned to a running instance.
If you reserve but do not associate it, AWS charges approximately $0.005 per hour.
Solution 2 - Use Domain Name + Dynamic DNS
Another option is to link your EC2 instance to a custom domain name using Route 53.
When IP changes, you can manually update the DNS record to point to the new IP.
Less convenient than Elastic IP, but a valid approach if you want to use your own domain.


