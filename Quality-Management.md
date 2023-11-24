# What is this section for?

In this section we identify some standard software Quality Characteristics from a Software Quality Model (In this case, ISO/IEC 25010) and analyze the impact it would have on the project development to assure each of these characteristics.

# Index

- [Non-repudation](#non-repudation)
- [Fault-tolerance](#fault-tolerance)
- [Adaptability](#adaptability)
- [Capability to be analyzed](#capability-to-be-analyzed)

# NON-REPUDIATION 

Non-repudiation is part of the Security Characteristic in the Quality Model for Software Product [ISO/IEC 25010](https://www.iso.org/obp/ui/en/#iso:std:iso-iec:25010:ed-1:v1:en). It is defined as the capability to demonstrate the actions or events that have taken place, so that such actions or events cannot be subsequently repudiated. 

This could be applied in our system when someone registers for a given event, which demonstrates that the attendee has confirmed that they attended to that event, registering their user and then the organizer can perform a query to see who has attended, or when a certificate is generated, and these must be signed digitally, which proves that the certificate is valid. 

Adding this functional requirement would not change anything as it is already part of the system and the use cases. 

# FAULT TOLERANCE 

Fault tolerance is part of the Reliability Characteristic in the Quality Model for Software Product [ISO/IEC 25010](https://www.iso.org/obp/ui/en/#iso:std:iso-iec:25010:ed-1:v1:en). It is defined as the degree to which a system, product or component operates as intended despite the presence of hardware or software faults. 

This could be applied in our system when accessing the database which contains the events, which can fail, so we would have a backup database to connect to in case this happens. 

Adding this functional requirement implies adding another use case which will be another iteration. It involves creating the new database (Which would require additional investment for additional resources) and adding methods to the program so that when the original database is modified, we will backup a copy to the new one and also, this will imply modifying the code that we could have implemented so far so that we meet the new requirements. 

# ADAPTABILITY

Adaptability is one of the different parts contributing to the Portability of the Software, according to the Quality Model for Software Product [ISO/IEC 25010](https://www.iso.org/obp/ui/en/#iso:std:iso-iec:25010:ed-1:v1:en). Adaptability refers to the degree to which a product or system can effectively and efficiently be adapted for different or evolving hardware, software or other operational or usage environments.

Adaptability can play an important role, for example, in a scenario where our project becomes legacy and our customer wants to migrate the system to a new operational environment: Using new software paradigms and with upgraded hardware support. In this case, the migration process should be performed as efficiently and effectively as possible.

The integration of this new functional requirement requires full scope changes to the life cycle goals:

* The plannification of the project shall tackle new concerns, such as the capture of the adaptability requirements for each system, working towards a Service-Oriented Design (considering the different systems' functionalities as services, so they can be easily reimplemented), emphazising the effort on producing well-designed interfaces (so that future engineers take less time to translate this services into the new environment, and designing adaptability tests to evaluate how adaptable the software is at a certain point). The following involves increasing the effort weights on every Use Case at all the disciplines, and thus increasing the project's end date around 10 days.

* The configuration management plan would also be affected, adding content such an environmental change policy, which must be defined as a guideline in case the time for adapting the software comes, and a way to address versions after such changes.

# CAPABILITY TO BE ANALYZED

Capability to be analyzed is part of the Maintainability Characteristic in the Quality Model for Software Product ISO/IEC 25010. It is defined as the ease in establishing test criteria for a system or component, as well as the ease with which tests can be carried out to determine whether the criteria are met.

Here are some aspects it can be applied to our system:
- _Test Criteria Establishment_: Each functional requirement defines specific functionalities of the system. The capability to be analyzed is crucial in defining precise test criteria for each of these functionalities. For instance, it involves establishing criteria for successful event planning, attendance collection, certificate generation, query handling, and report generation in our project.
- _Incorporating Analysis into Development Phases_: From inception to deployment phases, this capability ensures that the testing process is established in each iteration. It involves analyzing the system and ensuring that modifications or new developments meet the expected standards.
- _Quality Assurance_: It ensures that testing is structured and systematic, allowing for thorough validation of each functional requirement. For example, evaluating whether attendee queries are managed effectively, attendance is accurately registered, quality surveys are created correctly etc.

Adding this to our system ensures that testing criteria are well-established, testing procedures are comprehensive and the system's functionalities meet the defined standards and requirements.
