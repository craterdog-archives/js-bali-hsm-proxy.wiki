<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Welcome
You have arrived at version 2 of the _Bali HSM Proxy™_ project. This project implements the client
side of the [low energy bluetooth](https://www.bluetooth.com/bluetooth-technology/radio-versions/)
based protocol used to communicate with a _Crater Dog Technologies™_
[hardware security module](https://en.wikipedia.org/wiki/Hardware_security_module) (HSM) code named
ArmorD™. To learn about a prototype implementation of an ArmorD device click
[here](https://github.com/craterdog-bali/cpp-bali-hsm-prototype/wiki).

The following diagram shows how both components fit into the larger
[Bali Nebula™](https://github.com/craterdog-bali/js-bali-nebula-api) architecture.
![Architecture](docs/images/BaliNebulaArchitecture.png)

The HSM proxy implements the _Bali Crypto Interface_ and can be plugged into the
[Bali Digital Notary™](https://github.com/craterdog-bali/js-bali-digital-notary/wiki) component of
the architecture.

### Overview
[Public key cryptography](https://en.wikipedia.org/wiki/Public-key_cryptography) is used by
computer systems everywhere to ensure that they are "who" they claim to be and to keep the
communications with those systems confidential.  But the security of this approach depends on
preventing the private key from being stolen.  For systems that are running in a physically secure
environment like the cloud, this is no problem.  But what about mobile devices which may be lost or
stolen and with them their private keys?

The ArmorD™ device provides a [patented](https://patents.google.com/patent/US9853813) mechanism to
protect a private key in a way that permits a mobile device using the HSM proxy to digitally sign
any reasonably sized byte stream (<10K bytes).  This allows the user of an application running on
the mobile device to safely perform a multitude of security related tasks including:
 * _Automatically unlocking their mobile device or laptop computer_
 * _Logging the user into a website without the use of a password or two factor authentication_
 * _Authorizing a business transaction with a merchant either at a brick and mortar store or online_
 * _Signing a legal document in a way that cannot be forged or tampered with_

What makes this approach special is the fact that neither the ArmorD™ nor the mobile device
maintains the private key, so if either one of them is lost or stolen, the private key cannot be
compromised.  In fact, **the private key is never actually stored anywhere**.  And yet, the
**public** key is available to anyone and can be used to validate the digital signature that was
created using the private key.

### Cryptographic Interface
The Bali HSM Proxy™ communicates with the remote ArmorD™ device to provide the following simple low
level cryptographic operations that can be used to construct a multitude of higher level security
applications:
 * _generateKeys_ - generates a new public-private key pair and returns the public key
 * _rotateKeys_ - replaces the existing public-private key pair with a new one and returns the
new public key
 * _eraseKeys_ - erases any existing key pair
 * _digestBytes_ - returns a SHA512 digital digest for a specified array of bytes
 * _signBytes_ - uses the private key to generate a digital signature for a specified array of
bytes and returns the signature
 * _validSignature?_ - checks to see whether or not a specified array of bytes and a digital
signature of those bytes was generated using the private key associated with a specified public
key

### In Summary
A user carrying both a mobile device containing the Bali HSM Proxy™ and a wearable device
containing the ArmorD™ HSM with them can use applications running on their mobile
device to perform many security related tasks without worrying about whether or not the private key
that is being used by the applications to digitally sign things is safe.  The private key does not
reside anywhere and therefore cannot be stolen or compromised.

To dive in deeper on the parts of the HSM proxy that interest you most, click on links listed in
the side bar in the upper right corner [↗️](Home) of this page.
