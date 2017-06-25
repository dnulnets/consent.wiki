# System overview
The system consists of a private blockchain with a proof of authority for mining, a set of contracts, an example IT-Service and a Consent Handling Service (for the prototype they are provided by the same physical express node). It also uses the users ethereum account, from the mainnet e.g., for signature when accepting or denying a consent form. The users ethereum account has to be verified to belong to the user by some mechanism outside this prototype. If the user do not have one or choose to not use it they have to sign by entering the password again for their account on the Consent Handling Service.

![Solution overview](https://github.com/dnulnets/consent/blob/master/doc/system.png)

**Company A**, either internal or external to the consortium, can administrate their consent factory on the blockchain through the consortiums web portal and request new consent forms for users of the IT-Service they are responsible for.

**Company B** are an external to the consortium and can only check the status of a consent form by using the external REST interface to the consortium and provide a hash to the consent form. The system will check that Company B are the requestor of the consent form before replying. They are considered a **Company A** when administrating their consent factory.

**Company C** are internal to the consortium and can perform any operations on the blockchain. They do not have to use the administrators interface for consent handling but can go towards the contracts directly.

**Company D:s** are internal to the consortium and performs the mining of the blocks in the blockchain. They are the authorities of the consortium and can perform any operation on the blockchain.

## The Consent Handler Service
## The Example IT-Service
## The External System Consent Check Interface
