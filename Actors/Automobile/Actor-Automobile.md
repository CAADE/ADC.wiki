This is a automobile that has been registered to a Automotive Data Center. It will send
telemetry from the car to the ADC every minute. The size of the telemetry package can
vary but should be around 200K Bytes per message.

## Use Cases

* [Register Car](UseCase-Register-Car)
* [Deregister Car](UseCase-Deregister-Car)
* [Switch Data Center](UseCase-Switch-Data-Center)
* [Transmit Telemetry](Transmit Telemetry)

![Image](./Actors/Automobile/UseCases.png)

## Activities

The Car registers itself to the Data Center so it can send the data center telemetry.
When a Car changes geography or because of data center outages, the Car may switch to 
a different data center to transmit its telemetry.

![Image](./Actors/Automobile/Activity.png)

## Workflow

When a car is driving it will send telemetry about the conditions of the car's sensors once
every minute. The estimated packet size is about 200K. There are times when the car will
have to switch from one data center to another. This may include moving across geographical 
boarders, downtime or congestion in a data center etc... This should be handled from 
data transport layer of the system.

![Image](./Actors/Automobile/Workflow.png)

## User Interface

TBD

## Command Line Interface

TBD
