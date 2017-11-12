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

The Operations Manager uses the [Common Cloud Core](https://www.github.com/CAADE/C3/wiki) and the 
[Cloudlet](https:/www.github.com/CAADE/Cloudlet/wiki) architectures to build a base of 
the Cloud Stack.

![Image](./Solution/Cloud-Stack/UserInteraction.png)

## Interface

* CLI - Command Line Interface
* REST - 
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

When a Data Center is brought online it registers itself with the Federated CLoud architecture
using the [Cloudlet](http://www.github.com/CAADE/Cloudlet.wiki) architecture. When the 
Data Center registers to the Federation it also connects the Data Exchange Federation and
Data Coordination so Information can flow between the data Centers based on policies that
have been established at each Data Center.

![Image](./Solution/Cloud-Stack/Process.png)

## Deployment Architecture

The Automotive Data Center spans multiple data centers and needs to an architecture that
connects the data centers so they can be managed together and applications can span multiple
data centers. The [Cloudlet](http:/www.github.com/CAADE/Cloudlet/wiki) architecture is used to aid in 
the connectivity across Data Centers.

In this case each data center has some common elements which include a Data Lake, a Hybrid Cloud
Orchestrator (C3), and connectivity to public and private clouds.

![Image](./Solution/Cloud-Stack/Deployment.png)

## Physical Architecture

In this example Data Center Build out there are 3 data centers that are connected
using the Cloudlet Architecture. Details of the 
[Cloudlet](https://www.github.com/CAADE/Cloudlet/wiki) can be found 
[here](https://www.github.com/CAADE/Cloudlet/wiki). A common network interface between
the 3 Data Centers.

![Image](./Solution/Cloud-Stack/Physical.png)

