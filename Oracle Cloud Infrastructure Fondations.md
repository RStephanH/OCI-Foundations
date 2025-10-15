# Oracle Cloud Infrastructure Foundations

## Introduction 
The Oracle Cloud Infrastructure (OCI) Foundation course is perfect for beginners and IT professionals new to cloud computing. It covers the basics of OCI, including architecture, identity and access management (IAM), and networking. You'll also learn about compute services, container orchestration, serverless functions, storage options, database services, and security features. Moreover, the course offers invaluable insights into cost management strategies, empowering you to optimize your cloud expenditures.  Through hands-on exercises, you'll learn setting up of tenancies, manage compute instances, deploy container workloads, and implement basic security measures.

## Overview about the course 
Benefits to you
Skills you will learn:

- Fundamentals of Oracle Cloud Infrastructure (OCI): Learn the basics of OCI, its architecture, and distributed cloud model; understand compartments, authentication, and authorization within OCI, and set up a tenancy.
- Networking in OCI: Gain knowledge on VCN introduction, routing, and security; learn how to implement load balancers within your OCI environment.
- Compute Services: Understand the basics of compute instances, scaling strategies, and Oracle Container Engine for Kubernetes (OKE); explore container workloads in OCI and serverless functions using Oracle Functions.
- Storage Solutions: Get introduced to various storage options, including object storage, block volume, and file storage.
- Database Services: Learn about Autonomous Database, MySQL, and other database services in OCI.
- Security in OCI: Dive into Cloud Guard, security zones, encryption basics, and vault services.
Cost Management: Understand pricing, cost management strategies, tagging, and support rewards.
This course will give you the foundational skills to start using Oracle Cloud Infrastructure effectively and manage your cloud environment efficiently.

## 1. Course Introduction - OCI Overview
Some of the world's largest entreprises are running their  mission critical workloads on Oracle's next generation cloud plateform called Oracle Cloud Infrastructure.
To keep things simple we can break them down into seven major categories: 
1. Core Infrastructure
2. Databases Services
3. Data & AI 
4. Analytics
5. Governance & Administration 
6. Developer Services 
7. Application Services

![[Complete Cloud Infrastructure Platform.png]]

We have building blocks on top of this global footprint, the seven categories that we've been just mentioned.

#### 1. Powerful Core Infrastructure Services (Core Infrastructure / Infrastructure)
At very bottom, we have the core primitives : compute, storage and networking.
**Compute services** covers virtual machine,bare metal server, containers, a managed Kubernetes service, and a managed VMware service.
These services are primarily for perfoming calculations, executing logic, and running application 
**Cloud Storage** includes disk attached to virtual machines, file storage, object storage, archive storage, and data migration services.OCI offers a complete range of storage services for you to *Store*, *Access*, *Govern*, and *Analyze* your structured or unstructured data.
**Networking features** let you to set up software defined private networks in Oracle Cloud, OCI provides the broadest and deepest set of networking services with the highest reliability, most security features, and highest performance.

#### 2. Comprehensive Databases Services (Databases Services)
Oracle have multiple flavors of database services, both Oracle and open source, they are the only cloud that runs autonomous databases and multiples flavor of it, including OLTP, OLAP, and JSON and then you can run databases in virtual machines, bare metal servers, or even exadata in the cloud. You can also run open source databases such as mysql and nosql in the Oracle Infrastructure.

#### 3. Broad Data Management and Data Science Capabilities (Data & IA Services)
Oracle have a managed apache spark service called dataflow, a managed service for tracking data artifacts across OCI called data catalog and a managed service for data ingest and ETL called data integration.Oracle also have a managed data science platform for machine learning models and training.Oracle also have a managed apache Kafka service for event streaming use cases.

#### 4. Manage, Secure, and Operate at Scale (Governance & Administration Services)
These services includes *security*, *identity*, and *observability* and *management*, Oracle have unique features like compartments that make it operationally easier to manage large and complex environments. Security is integrated into every aspect of OCI, wether it's automatic detection or remediation, what we typically refer as cloud security posture management, robust network protection, or encryption by default.Oracle have an integrated observability and management platform with features like logging, logging analytics, and application performance management and much more.

#### 5. Build and Run Cloud Native Application and Extend Existing Apps (Developer Services)
Oracle have a managed low code service called APEX, several other developer services, and a managed Terraform service called resource manager.

#### 6. Robust Oracle Analytics and Third-Party Support (Analytics Services)
Oracle have a managed analytics service called Oracle analytic Cloud that integrates with various third party solutions.

#### 7. Comprehensive Horizontal and Industry SaaS Portfolio (Application Services)
Under application service, Oracle have a managed severless offering called *functions*, and API gateway, and an event service to help you create micro-services and event-driven architectures. Oracle have a comprehensive connected SaaS suite across your entire business, finance, human resources, supply chain, manufacturing, advertising, sales, customer service, and marketing, all running on OCI 

![[All blocks on the top of the seven blueprints.png]]

## 2. OCI Architecture
In this lesson, we will cover the core constructs of OCI's physical architecture, starting with regions.

- **Regions** is a localized geographic area comprising of one or more availability domains.
- **Availability Domains** are one or more fault-tolerant data centers located within a region but connected to each other by low-latency, high-bandwidth network.
- **Fault Domains** is a grouping of hardware and infrastructure within availability domain to provide anti- affinity, so think about like as logical data centers 

### 1. OCI Cloud Regions 

Today OCI have massive footprint geographic on the world with multiple regions across the world and they also have a multi-cloud partnership  with Microsoft azure and they differentiated hybrid cloud offering called Dedicated region cloud at customer.

But before we dive into the physical architecture, let's look out how do you choose a region :

- **Location** : First thing of choosing a region is choose a region that closest to your user for lowest latency  and highest performance.
- **Data Residency & Compliance** : The second criteria is data residency and compliance requirements, many countries have strict data residency requirements and to have to compliance to them  and so you choose a region based on this compliance  requirements.
- **Service Availability** : The third key criteria is service availability, new cloud services are made available based on regional demand at times, regulatory compliance reasons, and resource availability and several other factors.

### 2. Availability Domains

Availability Domains are isolated from each other, fault tolerant , and very unlikely to fall simultaneously because Availability Domains **do not share physical infrastructure** such as power, cooling or the internal network. A failure that will impacts one Availability Domain is unlikely to impact the availability of others

### 3. Fault Domains

Think about each Availability Domain has three fault domains. So think about fault domains as logical data centers within availability domain. Let's take an example of each availability domain have three fault domains. So idea is you put the resources in different fault domains, and they don't share single point of hardware failure, like physical servers, physical  rack, top of rack switches, or power distribution units , you can get high availability by leveraging fault domains.

OCI also leverage fault domains for their own services. So in any region, resources in at most one fault domain are being actively changed at any point in time. This means that availability problems caused by change procedures are isolated at the default domain level and moreover, you can control the placement of your compute or database instances to fault domain at instance "launch" time. So you can specify which fault domain you want to use. 

>[!question]
>So what the general guidance? 

The general guidance is OCI have these constructs like fault domains and availability domains to help you avoid single point of failure. OCI do that on their own. So they make sure that the servers, the top-of-rack switch, all are redundant, so client will not have hardware failures or they try to minize those hardware failure as much possible. The client need to do the same when you designing  their own architecture.

#### Avoid Single Point of Failure 

You need to do the same when you designing  your own architecture. In this example you have a region, you have an availability domain. As we said on AD has three fault domains, so you see the fault domain here. So first thing you do is when you create an application, you create this software-defined virtual network. And let's say it's very simple application. You have an application tier. You have database tier. So first thing you could do is you could run  multiple copies of your application. So you have an application tier, which is replicated across fault domains. And then you have a database, which is also replicated across fault domains. Why do you do that ? Well, it gives you that extra layer of redundancy. So something happens to a fault domain, you application is still up running. Now to take it in next step you could replicate the same design in another availability domain. So you could have two copies of your application running and you can have two copies of your database running. Now, one thing which will come up is how do you make sure your data is synchronized between these copies? -> And so you could use various technologies like Oracle Data Guard to make sure that your primary and standby, the data is kept in sync here. And so you can design your application, your architectures like these to avoid single points of failure. Even for regions  where we have single availability domain, you could still leverage fault domain construct to achieve high availability and avoid single points of failure.   


![[./images/Avoid Single Points Of Failure.png]]

### High Availability Design 

Fault domain provide protection against failure within an availability domain. 
Availability domain themselves provide protection from entire availability domain failures, particularly in the multi-AD region.
And then you have this concept of region pair, where in every country OCI operate or most of the countries OCI operate, OCI have at least two data centers. So you could use the second data center for disaster recovery or backup, or it also helps you to comply with data residency and compliance requirements. And then not only this, OCI also have SLAs on availability, management, and performance 

## Demo: Console Walkthrough 
In this demo, let us do a quick walkthrough of the OCI Console 

> [!NOTE]
> Watch the video

## Identity and Access Management

### IAM Introduction 
In this particular lesson, we are going to look at very high level of overview of OCI IAM 
- What is OCI IAM 
IAM stands for Identity and Access Management service. It's also sometimes referred to as **fine-grained access control**  or **role based control service**.
There are two key aspects of to this service. The first one is called **authentication** or also referred to as **AuthN**.
- **AuthN** - Who are you ? 
And the second aspect is referred to as authorization or also referred to as **AuthZ**.
- **AuthZ** - What permissions do you have ?

> [!NOTE]
> Authentication has to deal with identity or who someone is, while authorization has to deal with permission or what someone is allowed to do 

So basically what the service ensures is making sure that a person is who they claim to be. And as far as authorization is concerned, what the service does is it allows a user to be assigned one or more pre-determined roles, and each roles comes with a set of permissions. And that's basically what is shown on the screen here for authorization, as what kind of permissions do yu have.
> [!NOTE]
> - Allow User to be Assigned One or More Pre-determined Roles
> - Each Roles comes with a Set of Permissions

 Now there are various concepts which are part of this service or various features wich are part of this service, starting with Identity Domain, Principals, Groups, Dynamic Groups, Compartments, etc. And in subsequent lesson, we are going to cover these in more details.

> [!NOTE]
> OCI Identity Concept:
> - Identity Domain 
> - Users
> - Principals
> - Groups 
> - Dynamic Groups
> - Policies 
> - Compartments
> - Federation 
> - Resources 
> - Network Sources

### Identity Domains 

Now Identity Domains is basically as you see on the picture here, it's a container for user and groups. So think about this as a construct wich represents a user population in OCI and the associated configurations and security settings. 

So how doe this work in practice? 

Well, what we do first is we create an identity domain, and then we create users and groups within that identity domain. And then we write policies against those groups and policies are scoped to tenancy, an account, or a compartment. And of course, the resources are available within compartment. And again, compartment is kind of a logical isolation for resources. 
So this how the whole service works.The part which in the box here is identity domain. And users and the groups, authentication is done by common mechanism like username and passwords, and policies is basically where you provide this role-based access control. So you put these groups in one of the pre-determined roles and then you assign some permissions against those roles
So this how the service works in nutshell 
![[./images/Identity Domain Concepts.png]] 

> [!Note] Identity Domain 
> An Identity Domain represents a user population in OCI and associated configuration and security setting.

### Resources Cloud objects
Anything you create in the Cloud, all these objects, wether it's a block storage, it's a compute instance, it's file storage, it's a database, these are all resources. And if these things are resources, theres has to be a unique identifier for these resources.
> [!attention] 
> How to identify an OCI resource ?

OCI provides its own assigned identifier, which called **Oracle Cloud ID(OCID)**, you don't have to provide this. OCI does this automatically for all the resources. And the syntax is as shown on the screen here.
![[./images/OCID syntax.png]] 
#### Example OCIDs 
Well, your account also has an OCID, so you see that here tenancy and you can see the syntax here starting with ocid1. Now of course, account is across multiple regions. So you don't have a region identifier here. Its realm is ocid1, and then there is the unique identifier.
![tenancy OCID](./images/Tenancy OCID.png) 
In case of block volume you see the region, because block volume is specific to a particular region. So you see the region key here, and then the unique identifier.
![[./images/Block Volume OCID.png]] 

> [!WARNING]
> If you are working on a management console, you're not going to interact with the OCIDs. But if you are using the CLI or or the SDK, you would be using these OCIDs.
