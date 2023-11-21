# Quality Management

In this section we identify Quality Characteristics.

## Index

- [Non-repudation](#non-repudation)
- [Fault-tolerance](#fault-tolerance)

## NON-REPUDIATION 

Non-repudiation is part of the Security Characteristic in the Quality Model for Software Product ISO/IEC 25010. It is defined as the capability to demonstrate the actions or events that have taken place, so that such actions or events cannot be subsequently repudiated. 

This could be applied in our system when someone registers for a given event, which demonstrates that the attendee has confirmed that they attended to that event, registering their user and then the organizer can perform a query to see who has attended, or when a certificate is generated, and these must be signed digitally, which proves that the certificate is valid. 

Adding this functional requirement would not change anything as it is already part of the system and the use cases. 

## FAULT TOLERANCE 

Fault tolerance is part of the Reliability Characteristic in the Quality Model for Software Product ISO/IEC 25010. It is defined as the degree to which a system, product or component operates as intended despite the presence of hardware or software faults. 

This could be applied in our system when accessing the database which contains the events, which can fail, so we would have a backup database to connect to in case this happens. 

Adding this functional requirement implies adding another use case which will be another iteration. It involves creating the new database and adding methods to the program so that when the original database is modified, we will backup a copy to the new one and also, this will imply modifying the code that we could have implemented so far so that we meet the new requirements. 