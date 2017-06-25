# System overview
The system consists of a dapp that handles most of the use cases and an example IT-Service given as an example of a company providing some service to a user but want to have consent of using the data for other purposes.

![System Architecture](https://github.com/dnulnets/consent2/blob/master/doc/overview.gif)

The user uses the dapp to accept, deny or defer the consent. The company uses the dapp to create new consents, templates, consent files for users and manage their entry into the company directory for consent handling.
The authority uses the dapp for supervising the company directory and blockchain. The authority also mines the blockchain and ownes the company directory.

## myConsents dapp
### User view
The **dapp** shows the users consents that have been requested from a company. It also shows the consent files that the user have added to the application. The consent files needs to be added by giving the hash to the contract given to the user by the company they registered at (Examle IT-Service). In the future this will be more automatic, i.e. based on the "Example IT-Service" username->consent file hash mapping and the CompanyURL contract.

The user can then accept, deny or defer the consents.

### Company view
The **dapp** shows the consent templates from the registered consent factory and lets the user add new templates or create new requests for consents for a given consent file. For now the user has to enter the hash for consent file contract of the user they want to request the consent from. In the future this fill be more automatic, i.e. based on the "Example IT-Service" username->consent file hash mapping and the CompanyURL contract.

Ít also allows the user to register a new company with the company directory for the framework.

### Authority view
The **dapp** shows the comapny directory and the status of the block chain.

## Example IT-Service
The example IT-service is meant to make it easier to show the framework when it is fully operational. The service do not do anything meaningful, but allows the user to register a user account at the company for whatever service the company offers. The IT-service then creates a consent file for the user and adds a request for a dummy consent to the file.

The user can then pick up the consent file and consent from the myConsents dapp. The user can find out what the hash for the consent file is by logging in to the Example IT-service. In the future it will expose a REST-interface for the dapps so they can use the CompanyURL contract to find out consent files for specific users to auomate the dapps more.