<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### [Version 1.0.5](https://www.npmjs.com/package/bali-hsm-proxy/v/1.0.5)
 * Updated the dependencies to version `1.15.0` of the `bali-component-framework`.
 * 

### [Version 1.0.4](https://www.npmjs.com/package/bali-hsm-proxy/v/1.0.4)
 * Fixed a problem in the `README.md` file.

### [Version 1.0.3](https://www.npmjs.com/package/bali-hsm-proxy/v/1.0.3)
 * Updated the dependencies to version `1.14.0` of the `bali-component-framework`.
 * Added a description of the HSM state machine and remote protocol to the `README.md` file.

### [Version 1.0.2](https://www.npmjs.com/package/bali-hsm-proxy/v/1.0.2)
 * Updated the dependencies to the latest version of the `bali-component-framework`.

### [Version 1.0.1](https://www.npmjs.com/package/bali-hsm-proxy/v/1.0.1)
 * Updated the testing dependencies on the latest version of the `bali-digital-notary`.

### [Version 1.0.0](https://www.npmjs.com/package/bali-hsm-proxy/v/1.0.0)
 * This is the initial release of this package. It contains a `bali-digital-notary/v1` compatible hardware security module (HSM) proxy that can discover and communicate with an BLE enabled HSM that uses the Bali Nebula™ security module protocol:
 * `digestBytes(bytes)` => `digest`
 * `generateKeys()` => `publicKey`
 * `signBytes(bytes)` => `signature`
 * `validSignature(aPublicKey, signature, bytes)` => `isValid`
 * `rotateKeys()` => `newPublicKey`
 * `eraseKeys()` => `wasSuccessful`
