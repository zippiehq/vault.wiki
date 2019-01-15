# Zippie Wallet API

The wallet API allows DApp developers to take full advantage of the Zippie Wallet infrastructure to easily 
leverage crypto tokens in their web app. Integration with the Zippie Wallet gives users a single point of entry to keep track of all their Crypto Tokens, and allows app developers to focus on what is important about their app.

One of the main features is the sending and receiving of meta-transactions or 'Payment Links', these are signed transactions without a specified recipient address, and this means the recipient can specify their own account for receipt of the transaction. All the required information is encoded into a sharable URL Link which can be sent easily over instant messaging, email, or another ad-hoc communications.

Any created accounts and received tokens will appear in the Zippie Wallet where the user can keep track of them

## Get Started
You will need to include the [vault-api](https://github.com/zippiehq/vault-api) in your project, follow the [getting started guide here](https://github.com/zippiehq/vault/wiki) for more details

## Imports 
```javascript
import * as vault from 'vault-api'
import * as vaultWallet from 'vault-api/src/wallet-api.js'
```

To get started you will initialise the Vault and Wallet API, this will check and prompt the user for permissions to connect your dapp to their wallet

```javascript
var vaultInitialised = false

vault.init().then(() => {
    vaultWallet.init().then(() => {
        vaultInitialised = true
    })
})
```

Create a personal multisig account for your DApp to use, this will give your user an address for your DApps native ERC20/ERC721 token
```javascript
vaultWallet.createAccountForToken(vault, TOKEN_CONTRACT_ADDRESS)
.then((account) => {
  console.info('Wallet Account ' + account)
})
```

You can easily create Payment Links for your Token, only Tokens registered with your DApp can be transferred from in this way
```javascript
vaultWallet.createPaymentLink(vault, TOKEN_CONTRACT_ADDRESS, 10, 'test message')
.then((link_hash) => {
  console.info('Payment Link Hash ' + link_hash)
})
```

You can easily check for current token balances and receive account addresses for a specific token
```javascript
vaultWallet.getAccountForToken(vault, TOKEN_CONTRACT_ADDRESS)
.then((account) => {
    console.info('Wallet Account for Token is ' + account)
})

vaultWallet.getTokenBalance(vault, TOKEN_CONTRACT_ADDRESS)
.then((balance) => {
    console.info('Current Token Balance is ' + balance)
})
```

You can also decode the information of a Zippie Payment Link
```javascript
vaultWallet.getPaymentLink(vault, ENCODED_PAYMENT_LINK_INFO)
.then((payment_info) => {
    console.log(payment_info)
/*
check_info {
    "multisigAccount": { 
        "accountAddress", "contractAddress", "tokenAddress", 
        "approveTx", "signerAddress" 
    },
    "check":{
        "amount","message",
        "verificationKey":{"address", "pk"},
        "v1", "r1", "s1"
    }
}
*/
})
```

... and then claim the value into your zippie wallet account
```javascript
    vaultWallet.claimPaymentLink(vault, payment_info)
    .then(() => {
        console.info('payment claimed')
    })
```
