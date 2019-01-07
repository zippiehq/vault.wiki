# Zippie Wallet API

The wallet API allows dapp developers to take full advantage of the Zippie Wallet infrastructure to easily 
leverage crypto tokens in their web app.

One of the main features is the sending and receiving of meta-transactions or 'blank checks', this is an incomplete transaction without a specified recipient address, this allows the recipient to specify their own accounts for receipt of the transaction.

## Get Started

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

You can easily check for current token balances and receive addresses for a specific token
```javascript
vaultWallet.getAddressForToken(vault, 'TOKEN_CONTRACT_ADDRESS').then((address) => {
    console.info('Wallet Address for Token is ' + address)
})

vaultWallet.getTokenBalance(vault, 'TOKEN_CONTRACT_ADDRESS').then((balance) => {
    console.info('Current Token Balance is ' + balance)
})
```

You can also decode the information of a Zippie Meta Transaction
```javascript
vaultWallet.fetchBlankCheck(vault, 'ENCODED_BLANK_CHECK_INFO').then((check_info) => {
    console.log(check_info)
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
    vaultWallet.claimBlankCheck(vault, check_info).then(() => {
        // TODO: check what this sends back
    })
```