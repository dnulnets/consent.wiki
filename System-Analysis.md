# System Analysis
This is a very high level system analysis and requirements gathering for the prototype.
## Information model
![Information model](https://github.com/dnulnets/consent/blob/master/doc/information.png)

A **Consent Form** contains a title, a textual description, the purpose of the consent, who requested it and its state, i.e. accepted, denied, requested and withdrawn. The consent form is stored in the consent file related to the user. A consent form is generated when the company want to use the information gathered for a specific service for another purpose than initially stated. A consent form can be used for the initial purpose also, but is usually seen as an agreement that is done when initially signing up for the service. This solution support both use cases and is a decision the company has to make.

A **Consent File** is a container for the consents a company has requested from the user. A consent file is created by the company for a user when the user signs up for a service at the company. A consent form for the initial purpose can be generated as well during the creation of the file but is not necessary. This is a decision the company has to make.

A **Consent Template** contains the generic textual representation of a consent and is used when creating a consent form. It has a purpose, title, textual description and locale.

An **IT-service** is any kind of service a company, internal or external to the consortium, wants to provide to the user. The registration by the user for this service is the starting point for the consent handling. By signing up for the IT-service a user is seen to agree to the information gathering and use specific for the IT-service itself. If the company wants to perform other types of information handling that is in addition to or for another purpose than the initial IT-service the company has to ask for consent. A consent form for the initial purpose of the IT-service can be generated if needed but is not enforced, however if the user do not accept the information handling for the initial IT-Service then the company can no longer provide the IT-Service to the user.

The **Consent Service** is the service provided by the consortium for the user to view, accept or deny the consents and for the companies, external or internal to the consortium, to administrate, request or check consents.

## Use cases
This list contains a set of use cases supported in the prototype. They are by no means complete or final.

1. [Company use cases](https://github.com/dnulnets/consent2/wiki/Use-Case-Company)
2. [User use cases](https://github.com/dnulnets/consent2/wiki/Use-Case-User)
