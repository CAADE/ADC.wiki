# Cloud-Stack

Cloud-Stack is a subsystem of Automotive Data Center connects multiple data centers and public cloud
together. This abstracts the hardware away from the application and service layer. The Cloud 
Stack utilizes the [C3 Architecture](http://github.com/CAADE/C3/wiki) and the 
[Cloudlet Architecture](http://github.com/CAADE/Cloudlet/wiki) to give a federated hybrid cloud
layer for the Applications in the Data Center.

## Use Cases

* [Add Cloudlet](UseCase-Manage-Cloudlets)
* [Manage Cloudlets](UseCase-Manage-Cloudlets)
* [Manage Policies](UseCase-Manage-Policies)
* [Manage Data Exchange](UseCase-Manage-Data-Exchange)
* [Manage Data Coordination](UseCase-Manage-Data-Coordination)


![Image](./Solution/Cloud-Stack/UseCases.png)

## Actors

### Users 

* [Operation Manager](Actor-Operation-Manager)

![Image](./Solution/Cloud-Stack/UserInteraction.png)

## Interface

* CLI - Command Line Interface
* REST-API - 
* Portal - Web Portal

## Logical Artifacts

* [Cloudlet](https://github.com/CAADE/Cloudlet/wiki)
* [Common Cloud Core](https://github.com/CAADE/C3/wiki)
* [Data Coordinator](SubSystem-Data-Coordinator)
* [Data Fabric](SubSystem-Data-Fabric)
* [Data Exchange](SubSystem-DataExchange)
* [Data Lake](SubSystem-Data-Lake)

![Image](./Solution/Cloud-Stack/Logical.png)

## Activities and Flows 

![Image](./Solution/Cloud-Stack/Process.png)

## Deployment Architecture

![Image](./Solution/Cloud-Stack/Deployment.png)

## Physical Architecture

![Image](./Solution/Cloud-Stack/Physical.png)

