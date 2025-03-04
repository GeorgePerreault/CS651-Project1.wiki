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