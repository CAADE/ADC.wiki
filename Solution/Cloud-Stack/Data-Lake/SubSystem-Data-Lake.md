Data Lake is a subsystem Cloud Stack and the Automotive Data Center. The Data Lake consists
of multiple tiers of storage. Hot->Warm->Cold. Price is the primary reason to have tiers of
storage. If price/performance can be neutralized then fewer tiers are needed.

The Data Lake should serve all of the needs of the Service Stack. Including Raw Storage,
Primary and Secondary Storage.

The Operations Manager is responsible for configuring the Data Lake and the connectivity of 
the Data Lake to the Data Coordinator.

## Use Cases

* TBD

![Image](./Solution/Cloud-Stack/Data-Lake/UseCases.png)

## Actors

### Users 

* [Operations Manager](Actor-Operations-Manager)

![Image](./Solution/Cloud-Stack/Data-Lake/UserInteraction.png)

### Uses

* [SubSystem](./Solution/Cloud-Stack/Data-Lake/SubSystem-Data-Lake.md)
* 

## Interface

* CLI - Command Line Interface
* REST-API - 
* Portal - Web Portal

## Logical Artifacts

*

![Image](./Solution/Cloud-Stack/Data-Lake/Logical.png)

## Activities and Flows 

![Image](./Solution/Cloud-Stack/Data-Lake/Process.png)

## Deployment Architecture

![Image](./Solution/Cloud-Stack/Data-Lake/Deployment.png)

## Physical Architecture

![Image](./Solution/Cloud-Stack/Data-Lake/Physical.png)

