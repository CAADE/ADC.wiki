Telematics gathers telemetry from the cars and stores them in the data center so 
applications can harvest valuable information from the data.

## Actors

* [Alert Systems](Actor-Alert-Systems)
* [Automobile](Actor-Automobile)
* [External Systems](Actor-External-Systems)

## Activities

![Image](UseCases/Telematics/Activities.png)

* _Activities_

## Detail Scenarios

* Car Moving between Data Centers

### Car Moving between Data Centers
As cars move between geographical boundries the cars connectivity move between data centers.
The system needs to be able to keep data in specific geos according to different lawws 
and regulations on where the data was collected. Aggregation between the data centers
is important but keeping the data in specific data centers is important as well.

![Image](UseCases/Telematics/Car moving between DC.png)


## Systems Involved

* [Connected Car Cloud](SubSystem-Connected-Car-Cloud)
* [Connection Services](SubSystem-Connection-Services)


