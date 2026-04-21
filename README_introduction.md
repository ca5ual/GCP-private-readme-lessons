01 Introducing GCP
==================

This page provides an overview of Google Cloud Platform (GCP) ([official docs](https://cloud.google.com/docs)).

GCP is a public cloud vendor that offers a suite of cloud computing services: Computing and hosting, Storage and database, Networking, Big Data and Machine learning, etc.

Content
-------

- [01 Introducing GCP](#01-introducing-gcp)
  - [Content](#content)
  - [Cloud Computing overview](#cloud-computing-overview)
    - [Cloud computing service models](#cloud-computing-service-models)
    - [Cloud computing deployment models](#cloud-computing-deployment-models)
    - [Cloud computing benefits](#cloud-computing-benefits)
    - [GCP computing architecture](#gcp-computing-architecture)
  - [GCP network organization](#gcp-network-organization)
  - [GCP features](#gcp-features)
  - [Practice (mandatory)](#practice-mandatory)
  - [References](#references)

Cloud Computing overview
------------------------

[**Cloud computing**](https://cloud.google.com/learn/what-is-cloud-computing) is the on-demand availability of computing resources as services over the internet. It eliminates the need for enterprises to procure, configure, or manage resources themselves, and they only pay for what they use.

![Cloud computing overview](images/cloud-computing.png "Cloud computing overview")

### Cloud computing service models

Cloud-computing providers offer their "services" according to different models, of which the three standard models are Infrastructure as a Service (IaaS), Platform as a Service (PaaS), and Software as a Service (SaaS).

"**Infrastructure as a service**" (IaaS) refers to online services that provide high-level [APIs](https://en.wikipedia.org/wiki/Api) used to [dereference](https://en.wikipedia.org/wiki/Indirection) various low-level details of underlying network infrastructure like physical computing resources, location, data partitioning, scaling, security, backup etc.

"**Platform as a Service**" - the capability provided to the consumer is to deploy onto the cloud infrastructure consumer-created or acquired applications created using programming languages, libraries, services, and tools supported by the provider. The consumer does not manage or control the underlying cloud infrastructure including network, servers, operating systems, or storage, but has control over the deployed applications and possibly configuration settings for the application-hosting environment

"**Software as a Service**" - the capability provided to the consumer is to use the provider's applications running on a cloud infrastructure. The applications are accessible from various client devices through either a thin client interface, such as a web browser (e.g., web-based email), or a program interface. The consumer does not manage or control the underlying cloud infrastructure including network, servers, operating systems, storage, or even individual application capabilities, with the possible exception of limited user-specific application configuration settings.

![Service models of cloud computing](images/service-models-of-cloud-computing.png "Service models of cloud computing")

![Service models managing](images/service-models-managing.png "Service models managing")

### Cloud computing deployment models

There are four main types of cloud computing: private clouds, public clouds, hybrid clouds, and multiclouds.

**Private** cloud is cloud infrastructure operated solely for a single organization, whether managed internally or by a third party, and hosted either internally or externally. Security is a benefit of this approach.

**Public cloud** - for a comparison of cloud-computing software and providers, Cloud services are considered "public" when they are delivered over the public Internet, and they may be offered as a paid subscription, or free of charge.

**Hybrid cloud** is a composition of a public cloud and a private environment, such as a private cloud or on-premises resources.

**Multicloud** is the use of multiple cloud computing services in a single architecture to reduce reliance on single vendors.

![Deployment models](images/deployment-models.png "Deployment models")

### Cloud computing benefits

There are a lot of benefits of using cloud computing:

- **It’s flexible** Due to the architecture of cloud computing, enterprises and their users can get cloud resources without any human intervention from cloud side and access from anywhere with an internet connection, scaling services up or down as needed.

- **It’s efficient** Enterprises can develop new applications and rapidly get them into production—without worrying about the underlying infrastructure.

- **It offers strategic value** Because cloud providers stay on top of the latest innovations and offer them as services to customers, enterprises can get more competitive advantages—and a higher return on investment—than if they’d invested in soon-to-be obsolete technologies.

- **It’s cost-effective** Whatever cloud computing service model is used, enterprises only pay for the computing resources they use. They don’t need to overbuild data center capacity to handle unexpected spikes in demand or business growth, and they can deploy IT staff to work on more strategic initiatives.

![Cloud computing benefits](images/cloud-computing-benefits.png "Cloud computing benefits")

Cloud computing development: How did we get here? Where are we going?

![Cloud computing process](images/cloud-computing-process.png "Cloud computing process")

### GCP computing architecture

The Cloud computing concept is also represented in GCP.

![GCP computing architecture](images/gcp-computing-architecture.png "GCP computing architecture")

GCP network organization
------------------------

Google Cloud consists of a set of physical assets, such as computers and hard disk drives, and virtual resources, such as virtual machines (VMs), that are contained in Google's data centers around the globe. Each data center location is in a **region**. Regions are available in Asia, Australia, Europe, North America, and South America. Each region is a collection of **zones**, which are isolated from each other within the region. Each zone is identified by a name that combines a letter identifier with the name of the region. For example, `zone a` in the East Asia region is named `asia-east1-a`.

This distribution of resources provides several benefits, including redundancy in case of failure and reduced latency by locating resources closer to clients. This distribution also introduces some rules about how resources can be used together.

![GCP network](images/gcp-network.png "GCP network")

Google Cloud Platform’s regions and zones around the world:

![GCP regions](images/gcp-regions.png "GCP regions")

Google Cloud Platform is organized into regions and zones:

![GCP regions and zones](images/gcp-regions-and-zones.png "GCP regiones and zones")

GCP features
------------

AWS vs Azure vs GCP - Cloud Services Comparison:

![GCP pricing](images/cloud-services-comparison.png "Cloud Services Comparison")

GCP offers customer-friendly pricing:

![GCP pricing](images/gcp-pricing.png "GCP pricing")

Open APIs and open sources features:

![Openapi feature](images/openapi-feature.png "Openapi feature")

Security is designed into Google’s technical infrastructure:

![Security feature](images/security-feature.png "Security feature")

Google Cloud Platform offers a range of services:

![GCP services](images/gcp-services1.png "GCP services")

![GCP services](images/gcp-services2.png "GCP services")

[Why choosing GCP](https://cloud.google.com/why-google-cloud/):

Google Cloud Platform enables developers to **build**, **test** and **deploy** applications on Google's **high secure**, **reliable** and **scalable** infrastructure.

Digital transformation is more than “lifting and shifting” old IT infrastructure to the cloud for cost saving and convenience. True transformation spans the entire business and enables every person to transform. Google Cloud Platform understand today's technology requirements and the need to continuously innovate. That's why organizations build their transformation cloud and solve their biggest challenges with Google Cloud.

Practice (mandatory)
------------------

Follow the link to get your first tasks, good luck!

- [Tasks](../../tasks/01_Introducing_Google_Cloud)

References
-----------

- [GCP official docs](https://cloud.google.com/docs).
