# First steps with the KOALA Cloud Manager and ELB

Before you start with KOALA using Amazon Elastic Load Balancing ([ELB](http://aws.amazon.com/elb/)) it is highly appreciated that you consult this document that tells what you need to use KOALA at all and how to get your credentials inserted.

For using KOALA to interact with ELB you need access to the Amazon Web Services ([AWS](http://aws.amazon.com)) because up to now, no Private Cloud solution exists, that is API compatible with the ELB.

If you have already created an AWS account and inserted your Access Key and Secret Access Key inside the **Regions** window, you can start working with ELB when you switch to one of the four AWS regions with the pull-down menu in the center of the header.

## Elastic Load Balancing

With ELB, incoming traffic can be distribute across your Amazon EC2 instances that run inside a single Availability Zone or multiple Availability Zones. The instances need to run inside the same region.

You can create, alter and erase elastic load balancers at any time. It is easy to add and remove instances and rules.

## Create an Elastic Load Balancer

When you work the fist time with elastic load balancers, the **ELB** window will be empty. Click the button to create a new elastic load balancer inside the aktive region.