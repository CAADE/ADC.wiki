# Architectural Overview

The Automotive Data Center is developed to handle new and existing use cases of the automotive 
industry include but not limited to Autonomous Driving (ADAS), Telemetry, Alert Systems, and 
new usage models that have not been yet developed to monetize data.

## [Users](Actors)

 * [Alert System](Actor-Alert-Systems)
 * [Application Developer](Actor-Application-Developer)
 * [Automobile](Actor-Automobile)
 * [External Systems](Actor-External-Systems)
 * [Operation Manager](Actor-Operation-Manager)
 * [Stack Developer](Actor-Stack-Developer)

## High level Use Cases

* [ADAS](UsesCases-ADAS)
* [Dynamic Mapping](UseCases-Dynamic-Mapping)
* [Telematics](UseCases-Telematics)
* [In Vehicle Informations](UseCases-In-Vehicle-Infomatics)
* [Manage Applications](UseCases-Manage-Applications)
* [Manage Infrastructure](UseCases-Manage-Infrastructure)
* [Manage Services](UseCases-Manage-Services)

![Image](UseCases/UseCases.png)

## High Level Overview 

![Image](Overview.png)

### [Service Stack](SubSystem-Service-Stack)

* Cloud Connected Car (Ingestion, Annotation, Streaming, Data Storage)
* Specialized Applications (ADAS, Telematics, IVI, Dynamic Mapping)
* Analytics, AI and Deep Learning
* Connectivity to External Applications and data sources

### [Cloud Stack](SubSystem-Cloud-Stack)

* Cloudlet (Multi-cloud) connectivity
* Hybrid Cloud for connectivity between private and public Clouds.
* Software Define Infrastructure (Compute, Storage and Network)
* Data Lake (Hot, Warm and Cold Storage)

### [Hardware Stack](SubSystem-Hardware-Stack)

* Cloud Scalable Units (Scale Out General Cloud Racks)
* High Performance Scalable Units ( Specialized HPC hardware)
* Data Scalable Units (Scalable for Hot, Warm and Cold Storage)
* RSD Composible Architecture

## Logical Architecture

_Description_

![Image](./Solution/Logical.png)

_Systems_

## Process Architecture

![Image](./Solution/Process.png)

## Deployment model

_Description_

![Image](./Solution/Deployment.png)

## Physical Architecture

_Description_

![Image](./Solution/Physical.png)

_Systems_

