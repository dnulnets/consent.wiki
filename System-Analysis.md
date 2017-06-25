# System Analysis
This is a very high level system analysis and requirements gathering for the prototype.
## Information model
![Information model](https://github.com/dnulnets/consent/blob/master/doc/information.png)

A consent form contains a title, a textual description, the purpose of the consent, who requested it and its state, i.e. accepted, denied, requested and withdrawn. The consent form is stored in the consent file related to the user. A consent form is generated when the company want to use the information gathered for a specific service for another purpose than initially stated. A consent form can be used for the initial purpose also, but is usually seen as an agreement that is done when initially signing up for the service. This solution support both use cases and is a decision the company has to make.

A consent file is a container for the consents a company has requested from the user. A consent file is created by the company for a user when the user signs up for a service at the company. A consent form for the initial purpose can be generated as well during the creation of the file but is not necessary. This is a decision the company has to make.

A consent template contains the generic textual representation of a consent and is used when creating a consent form. It has a purpose, title, textual description and locale.

An IT-service is any kind of service a company wants to provide to the user. The registration by the user for this service is the starting point for consent handling. By signing up for the service a user is seen to agree to the information gathering and use specific for the service itself but if the company wants to perform other types of information handling that is in excess to the service provided the company has to ask for consent. A consent form for the purpose of the IT-service can be generated but not enforced. This is a decision the company has to make.

## Use cases
This list contains a set of use cases supported in the prototype. They are by no means complete or final.

1. [Company use cases](https://github.com/dnulnets/consent2/wiki/Use-Case-Company)
2. [User use cases](https://github.com/dnulnets/consent2/wiki/Use-Case-User)
