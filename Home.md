# Getting Started with Zippie for DApp Developers
Using Zippie with your Web3 DApp will allow you to quickly on-board customers to using your DApp without a clunky install process of setting up MetaMask or a local ethereum node, all in their favourite web browser!

The Zippie Vault takes care of all the hard key management stuff so you can focus on making your DApp experience the best you can, things like Creating, Transferring, Backup, and Recovery of Cryptographic Keys all come as standard.

## Vault Overview
The Vault is the main entry point for a Zippie based DApp, and it runs as a Service Worker inside the web browser. Using the Zippie Vault you can easily generate DApp specific Cryptographic Keys for signing transactions or encryption of data.



Each Vault has its own unique master seed, and from that all the application keys are deteministically generated. This means we can keep the master seed secure by only allowing application keys to be accessed externally

## Vault Web3 Provider
The Web3 provider is how you can access the ethereum network, similar to Metamask this accesses a hosted service to relay messages to the network.

## On-boarding
Initialising the Vault and  web3 provider is all you have to do,

customers enrolled with our PayMyGas service can start using your DApp right away even before they own any Ether.


## Show me the code

1. Include the Vault API
2. Init the Vault
3. Init the Web3 Provider

