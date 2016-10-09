# First steps with the KOALA Cloud Manager and ELB

This tutorial is from August 2010.

Before you start with KOALA using Amazon Elastic Load Balancing ([ELB](http://aws.amazon.com/elb/)) it is highly appreciated that you consult [this](https://github.com/christianbaun/koalacloud/wiki/Getting-Started) document that tells what you need to use KOALA at all and how to get your credentials inserted.

For using KOALA to interact with ELB you need access to the Amazon Web Services ([AWS](http://aws.amazon.com)) because up to now, no Private Cloud solution exists, that is API compatible with the ELB.

If you have already created an AWS account and inserted your Access Key and Secret Access Key inside the **Regions** window, you can start working with ELB when you switch to one of the four AWS regions with the pull-down menu in the center of the header.

## Elastic Load Balancing

With ELB, incoming traffic can be distribute across your Amazon EC2 instances that run inside a single Availability Zone or multiple Availability Zones. The instances need to run inside the same region.

You can create, alter and erase elastic load balancers at any time. It is easy to add and remove instances and rules.

## Create an Elastic Load Balancer

When you work the fist time with elastic load balancers, the **ELB** window will be empty. Click the button to create a new elastic load balancer inside the aktive region.

![No elastic load balancers yet](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial_elb_1_no_elb_yet.png)

In the next windows you need to type in a name of the new load balancer and what availability zones inside this region shall the load balancer work for.

You also need to type in the values for the one rule. This means the internal and external port (80, 443 or 1024-65535), and the protocol (TCP or HTTP) as well.

![Create a new elastic load balancer](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial_elb_3_create_elb2.png)

The next windows shows, that the load balancer was created successfully. Now, we have a load balancer that distributes incoming traffic from port 80 via HTTP to that instances attached. There are no instances attached yet. So, we have to alter the load balancer. The screw-wrench icon leads to the next window.

![An ELB has been created](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial_elb_4_elb_created.png)

In this window you can add/remove instances and availability zones to/from your load balancer.

![Modify the ELB](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial_elb_5_alter_elb.png)

Two instaces are asigned to the load balancer now.

![Two instaces are asigned to the load balancer](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial_elb_6_instances_asigned.png)

Let's check the **ELB** window again.

![Two instaces are asigned to the load balancer](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial_elb_7_instances_asigned2.png)

You can add more elastic load balancers and remove existing ones at any time.

