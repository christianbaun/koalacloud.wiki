This tutorial shows how KOALA can help you working with cloud services that are compatible to Amazons Elastic Computing Cloud ([EC2](http://aws.amazon.com/ec2/)). EC2 allows running scalable virtual server instances inside the Amazon server farms using a modified version of the Xen-Hypervisor. Several OpenSource IaaS projects provide the same functionality and implement the EC2 API too.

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


