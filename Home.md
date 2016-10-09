# Getting Started

Welcome to the KOALA Cloud Manager. These Wiki-Pages can help you with your first steps while using KOALA to work with various cloud services.

- [First steps with EC2 and KOALA](https://github.com/christianbaun/koalacloud/wiki/KOALA-and-EC2)
- [First steps with S3 and KOALA](https://github.com/christianbaun/koalacloud/wiki/KOALA-and-S3)
- [First steps with EBS and KOALA](https://github.com/christianbaun/koalacloud/wiki/KOALA-and-ELB)
- [KOALA inside AppScale 1.4](https://github.com/christianbaun/koalacloud/wiki/KOALA-inside-AppScale-1.4)
- [KOALA inside AppScale 1.3](https://github.com/christianbaun/koalacloud/wiki/KOALA-inside-AppScale-1.3)
- [KOALA inside typhoonAE 0.1.5](https://github.com/christianbaun/koalacloud/wiki/KOALA-inside-typhoonAE-0.1.5)

**Attention: This documentation is mainly from the years 2010/2011. It is in many aspects out of date.** 

## Some Facts

KOALA...

- is a software service that helps you working with your [Amazon Web Services](http://aws.amazon.com) (AWS) compatible cloud services. The AWS public cloud and private cloud services based on [Eucalyptus](https://github.com/eucalyptus/eucalyptus), [Nimbus](https://github.com/nimbusproject/nimbus) or [OpenNebula](https://github.com/OpenNebula/one) are supported. The storage services [Google Storage](https://cloud.google.com/storage/) and Host Europe Cloud Storage (that offering is now defunct!) can be used with KOALA too.
- runs inside the [Google App Engine](https://cloud.google.com/appengine/), [AppScale](https://github.com/AppScale/appscale) and [typhoonAE](http://code.google.com/p/typhoonae/)
- is not a marketplace for cloud resources but it helps you working with cloud resources you have already access to
- is Open Source and licensed according to the Apache License, Version 2.0
- uses [boto](https://github.com/boto/boto), a Python interface to Amazon Web Services
- uses icons from the Basic Set package from [PixelMixer](http://www.pixel-mixer.com)
- is successfully checked with the [W3C Markup Validation Service](http://validator.w3.org) as HTML 4.01 Transitional

## What KOALA stands for

KOALA stands for **K**arlsruhe **O**pen **A**pplication (for) c**L**oud **A**dministration.

But the main reason for the name [KOALA](http://en.wikipedia.org/wiki/Koala) is, that it's easy to memorize. Furthermore Koalas like Eucalyptus.

Implemented features:

- import credentials for [Amazon AWS](http://aws.amazon.com), [Eucalyptus](https://github.com/eucalyptus/eucalyptus), [Nimbus](https://github.com/nimbusproject/nimbus) and [OpenNebula](https://github.com/OpenNebula/one) services and infrastructures
- switch active region
- check availability zones
- create and erase security groups and create and erase rules inside security groups
- create, attach, detach and erase EBS volumes
- create and erase snapshots from EBS volumes
- create EBS volumes from snapshots
- create and erase keypairs
- check images
- start, reboot, stop and terminate instances
- show console output of instances
- allocate, attach, detach and release elastic IP addresses
- erase all personal data from the datastore
- create image favourites (for AWS)
- create and erase S3 buckets
- pure S3 mode and S3 mode with more comfort
- upload and download S3 keys and change their Access Control List
- modify and delete elastic load balancers (ELB)

## Advantages of KOALA compared to other solutions

- No local installation needed. Lokal Installation is against the cloud paradigma
- All browsers (not only Firefox) are supported
- Open Source
- Support all AWS compatible Public Cloud AND Private Clouds
- KOALA can run inside Public Clouds and Private Clouds itself

## Drawbacks of KOALA compared to other solutions

- Not all features of AWS supported
- No support from the provider of the cloud services