1. what happens when an instance stops running?
what are the cost involved?

Cost:
Archiving an EBS Snapshot

$0.0125 per GB-month

Storing it in S3 as an AMI

$0.023 per GB

Reinstating AMI

$0.03 per GB

Duplicating

$0.020 per GB

Total:
$0.0855 per GB

2. what happens when reboot instance& what can you do?
What are your options if you want to publish the URL to the public?  what are the fees incurred?

When an instance is launched using a default VPC, it is assigned a public IPv4 address by default, however you can choose to disable this feature. You can assign a public IPv6 address if an IPv6 CIDR block is associated with the VPC and subnet. This can be done in the learner lab.

Cost 

For in-use Public IPv4 Address $0.005 per hour

For idle Public IPv4 Address $0.005 per hour

For using an Amazon-provided IPv4 block $0.008 per hour


**For Mac:**

Special Issue 1 – What happens when an instance stops running?

Data Loss on Stop

**Key Issue:**
When you stop an EC2 instance, the data on the root volume (Ephemeral Storage) may be lost if it's an instance store volume.

**Solution - Create AMI Backup:**
* Before stopping, create an Amazon Machine Image (AMI).
* AMI captures:
1. System configuration
2. Installed software
3. Data on the root volume (if using EBS, data is retained)

**Steps to Create AMI**
1. Go to EC2 Console → Instances.
2. Select the instance.
3. Actions → Create Image.
4. Name your AMI and configure storage options.
5. Create the AMI.

**Reinstating Instance**
* When you want to restore, launch a new EC2 instance using the saved AMI.
* It will be an exact copy of the original system.

**Cost Considerations**
* Storing AMIs incurs S3 storage costs.
* Standard storage rates apply (around $0.023/GB per month).
* Additional snapshot storage costs apply for incremental backups.

**Special Issue 2 – What happens when you reboot the instance?**

**Key Issue:**
* When you reboot an EC2 instance, the public IP address changes.
* This breaks any previously shared URLs.

**Solution 1 - Use Elastic IP (EIP)**

* Elastic IP is a static IPv4 address you can assign to an instance.
* Even after reboot or stop/start cycles, the Elastic IP remains the same.

**Steps to Assign Elastic IP**

1. Go to EC2 Console → Elastic IPs.
2. Allocate a new Elastic IP.
3. Associate it with your EC2 instance.

**Cost Considerations**
* Elastic IP is free if assigned to a running instance.
* If you reserve but do not associate it, AWS charges approximately $0.005 per hour.


**Solution 2 - Use Domain Name + Dynamic DNS**

* Another option is to link your EC2 instance to a custom domain name using Route 53.
* When IP changes, you can manually update the DNS record to point to the new IP.
* Less convenient than Elastic IP, but a valid approach if you want to use your own domain.
