This tutorial from **August 2011** shows how KOALA can help you working with cloud services that are compatible to Amazons Elastic Computing Cloud ([EC2](http://aws.amazon.com/ec2/)). EC2 allows running scalable virtual server instances inside the Amazon server farms using a modified version of the Xen-Hypervisor. Several OpenSource IaaS projects provide the same functionality and implement the EC2 API too.

# First steps with the KOALA Cloud Manager and EC2

Using KOALA ist quite easy. All you need is

- a browser
- a Google account
- access to one or more cloud infrastructures
- some basic knowledge about cloud computing

The browser should be no problem. The Google account is used for the user management and authentication. Without access to one or more cloud infrastructures KOALA itself is worthless and the basic knowledge about cloud computing can be found inside this document.

## Get credentials to a cloud infrastructure

You need access to a cloud infrastructure (IaaS) that uses the API of EC2. This is essential because KOALA is a service that helps you working with cloud resources you have access to. KOALA is not a cloud marketplace, so you cannot share cloud resources to others.

The following table shows the cloud infrastructures available that are compatible to the EC2 API.

| Infrastructure (IaaS)  | Private/Public Cloud | License | Supported by KOALA (State: 2012) |
| ------------- | ------------- | ------------- | ------------- |
| Amazon EC2 | Public Cloud | proprietary | yes |
| Eucalyptus | Private Cloud | GPL v3 | yes |
| Nimbus | Private Cloud | Apache License v2.0 | yes |
| OpenNebula | Private Cloud | Apache License v2.0 | yes |
| OpenStack Nova | Private Cloud | Apache License v2.0 | no |
| Cloud.com | Private Cloud | GPL v3 | no |
| Nimbula | Public Cloud | proprietary | no |

If you don't have any Private Cloud IaaS running, the most easy way is to get access to Amazon EC2. If you don't want this because e.g. you don't have a credit card you need a Private Cloud IaaS.

This tutorial focuses on Amazon EC2 because it is the most common use case for KOALA.

## Get your credentials into KOALA

At first you need to log in with your Google account.

![Log in with your Google account](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial0_login.png)

Inside the **Regions** window you can import your credentials. It is easy to create new region data for all supported IaaS solutions. If you log in the first time into KOALA, you don't have any credentials.

![Add a region](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial1_regions_empty.png)

Import your AWS account credentials (Access Key and Secret Access Key). Both will be stored inside the Google Datastore. The Secret Access Key will be stored encrypted.

![Import your AWS account credentials](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial2_regions_create_AWS.png)

If your credentials were correct, you have can see the Amazon entry in the table at the Regions window. Now, you can start working with this IaaS.

![AWS account credentials imported](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial3_regions_AWS.png)

After you have import your credentials for at least a single IaaS, you can see that the pull-down list in the center of the header is not empty any longer. With this pull-down menu, you can choose what IaaS shall be used by KOALA. If you have cretentials for more than just a single IaaS region you can use this pull-down menu to switch over to another region.

EC2 itself has four regions (State: 2012) and with your AWS credentials you can use them all automatically.

![Available AWS regions](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial4_regions.png)

## Availability Zones

The **Zones** window gives you a table with the names and the status of the availability zones inside the region you are. For this example you can see we are using the EC2 US East region and inside this region are four (State: 2012) availability zones (**us-east-1a**, **us-east-1b**, **us-east-1c** and **us-east-1d**).

![Availability Zones](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial8_availabilty_zones.png)

## Keypairs

To log into your instances, you need a keypair. The keypair consists of a pubic and a private key. The public key is stored inside your instances by the IaaS automatically. The private key need to be stored by yourself at your computer of a portable memory device. With the private key you can log into your instances without a passwort. Using passwords to log into instances is quite unsusual in the cloud. Using keypairs to login is the common way.

If you don't already have a keypair inside the region you want to run instances, you need to create at least one.

![Create keypair](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial7_keypair1.png)

In this example a new keypair **new_key_useast** is created.

![New keypair is created](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial7_keypair2_new_key.png)

When the new keypair is created, a small window appears. Inside this window you can see the private key. You need to save this private key by yourself. Copy it into a new file and adjust the permissions for this file with **chmod 600 filename**.

![Secret key](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial7_keypair3_secret_key.png)

## Security Groups

Instances need to be assigned to a security group. You can create new security groups and erase existing groups inside the **Groups** window.

![Create new security group](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial11_security_group.png)

Inside every security group you can define what ports for which protocols shall be open. This is the configuration of your instances firewall. If you want to log into your instances via SSH, you need to open port 22 (TCP). If you want to create a web server in the cloud, you need to open at least port 80 (TCP).

![Check and modify the rules of the security group](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial12_security_group_rules.png)

## Images

When using cloud infrastructures that use [Eucalyptus](https://github.com/eucalyptus/eucalyptus), [Nimbus](https://github.com/nimbusproject/nimbus) or [OpenNebula](https://github.com/OpenNebula/one), you can use the **Images** windows to check the images available inside the active region.

When using [Amazon EC2](http://aws.amazon.com/ec2/) we are tortured here by a disadvantage of the EC2 API. Amazon provides no ability to filter the returned list of images on the server side, so you always have to get the whole list or a list of images where you already know the image IDs. The list of all images contains far more than 1000 images. Fetching and processing the whole list of images needs some seconds and this leads to a timeout of the Google App Engine.

When using a Private Cloud with [Eucalyptus](https://github.com/eucalyptus/eucalyptus), [Nimbus](https://github.com/nimbusproject/nimbus) or [OpenNebula](https://github.com/OpenNebula/one) it is no problem to fetch a list of all images because inside a Private Cloud will never be as many images as Amazon stores.

As workaround, when using [Amazon EC2](http://aws.amazon.com/ec2/), a list of favorite AMIs can be created by yourself in this window and used to check these images and start instances. This issue is annoying but not dramatic because in most use cases you work with a small choice of images you already know for most of the time.

![Create image favorites](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial5_create_favorites.png)

In this example a few images in the region EC2 US East are stored as favorites.

![Several image favorites](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial6_several_favorites.png)

With the icons in the first columns of the table, instances can be started and fravorites can be erased from this list.

## Start Instances

When one or more instances shall be started from an image, lots of information are important.

You have to decide, how many Instances shall be started and if you prefer a specific availability zone. If you don't choose an availability zone, Amazon will decide for you. At this point you need to set the keypair and the security group too. Also the instance type is important. The instance types are equiped with a different ammount of virtual CPU cores, main memory and storage. The decision of using 64-Bit or 32-Bit architecture is already defined by the image itself. Don't forget the money when using a Public Cloud like Amazon EC2. The instancey types differ in the price per hour too.

![Start instance](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial9_start_image.png)

## Instances

After you started at least a single instance, you can see inside the **Instances** window all information about your instances.

- Reservation ID
- Instance ID
- Filesystem/Kernel/Ramdisk image
- Availability Zone
- Keypair
- Public DNS
- Private DNS
- Launch Time
- ...

![Running instance](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial13_running_instance.png)

Inside this window you can also start another instance with the same key data with just a single click. You can also reboot, stop and terminate your instances. Also the console output can be checked.

![Check console output](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial14_console_output.png)

## Elastic IPs

Instances get a public (internal) and a private (external) DNS name automatically, when they are created. If an instance is terminated, the public and private DNS names both are lost.

For implementing sustainable services it is mandatory to use elastic **IPs** that can be associated to instances and disassociated at any time. The IPs window shows a table of the elastic IPs that have already been created by you. It is easy inside this windows to create more elastic IPs and to release them.


![Elastic IPs](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial10_elastic_ips.png)

In this example an elastic IP is associated to the instance we created before. In this window you can decide what instance of you inside this region shall be associated to the elastic IP.

![Associate IP with instance](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial18_attach_elastic_ip.png)

After the elastic IP is associated to the instance the **IPs** windows makes it easy to disassociate it as well.

![Disassociate IP from instance](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial19_attached_elastic_ip_to_instance.png)

## EBS Volumes

Data stored inside instances is not sustainable. After the termination of an instance, its data is lost. Therefore, important data in the cloud need to be stored inside Elastic Block Store (EBS) volumes. Inside the **Volumes** window you can create new volumes and erase existing volumes. A volume can be attached to a single instance and remapped at any time. Using a volume is equal to the work with an unformated block storage device. Volumes can be equiped with any filesystem.


![EBS volumes](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial15_EBS_volumes.png)

It is possible to attach volumes to instances and decide which device the volume shall be inside the instance. Volumes can only be attached to instances that run inside the same availability zone and region.

http://koalacloud.googlecode.com/svn/trunk/tutorial/images/smaller/_small.png

![Attach EBS volume](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial16_attach_EBS_volumes.png)

In the **Volumes** window you can check which volumes are attached to which instances and detach them. In this example, a volume with 5 GB is attached to the instance we created before. Both are inside the availability zone **us-east-1d** which is inside the region EC2 US East.

![Attached volume](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial17_attached_EBS_volume.png)

## Snapshots

Inside the **Volumes** window you can also create snapshots of your volumes.

![Crate snapshot](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial20_create_snapshot.png)

The snapshots can be checked and erased inside the **Snapshots** window.


![Created snapshots](https://github.com/christianbaun/koalacloud/blob/master/tutorial/images/tutorial21_snapshot_created.png)
