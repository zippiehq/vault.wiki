# Sign in with Zippie
Want to unshackle your dApp from clunky onboarding solutions? Want to have a consistent experience no matter where your users are coming from?

Follow these instructions to include the 'Sign in with Zippie' button

## 1. Install the Modules
Install the zippie modules from node repostiory
```bash
npm install @zippie/vault-api
npm install @zippie/vault-web3-provider
```

## 2. Import the Modules
Import the modules into your DApp
```javascript
import Vault from '@zippie/vault-api'

import * as vaultSecp256k1 from '@zippie/vault-api/src/secp256k1.js'
import * as zippieprovider from '@zippie/vault-web3-provider'
```

## 3. Choose your Button Style
import the button graphics, you get a choice of light or dark themed buttons

<img src="./zippie-button-light-default.png" alt="zippie-light" width="200"/>
<img src="./zippie-button-dark-default.png" alt="zippie-dark" width="200"/>


```javascript
import zippieButtonDark from '@zippie/vault-api/static/img/zippie-button-dark-default.png'
import zippieButtonLight from '@zippie/vault-api/static/img/zippie-button-light-default.png'
```

you will need something like [file-loader](https://webpack.js.org/loaders/file-loader/) to make sure the graphics are packed into your deployment

## 4. Add the Button
Add a spot for the button in the HTML
```html
<div id='zippie-button' />
```

When the button is pressed, the user will be asked to onboard if they haven't already and then be returned to your dApp.

## 5. Initialise the Vault for returning customers
Check for the presence of the zippie login cookie, and automatically initialise the zippie vault and start your dApp

```javascript
const vault = new Vault({vault_uri: 'https://vault.dev.zippie.org/'})

if (localStorage.getItem('zippie-vault-cookie')) {
  vault.setup()
    .then(isSignedIn => {
      if (isSignedIn) { onSignedIn() }
    })
    .catch(e => { console.error("Failed to initialize vault:", e) })
}

function onSignedIn () {
  let ethereum = zippieprovider.init(vault, vaultSecp256k1, { network: 'kovan' })
  window.web3 = new Web3(ethereum)

  // Hide button
  zippieBtn.style.display = 'none'
}
```

Handle Zippie signin button clicks. If the user has a Zippie account already registered on the device, it will automatically signin the dapp. Otherwise it will cause a Zippie sign up process and when the user creates a new account, will redirect back to your dapp.

```javascript
const zippieBtn = document.getElementById('zippie-button')

function doZippieSignin (inhibit_signup) {
  return ev => {
    vault.setup()
      .then(_ => vault.signin({}, inhibit_signup))
      .then(onSignedIn)
      .catch(e => { console.error("Failed to signin vault:", e) })
  }
}

zippieBtn.addEventListener('click', doZippieSignin())
```

If you would like to inhibit for some reason the signin button to only do sign ins, and not automatically start a signup process. Then it is possible to do this by changing the above button handler registration to:

```javascript
zippieBtn.addEventListener('click', doZippieSignin(true))
```

## 6. Read up on how to integrate Zippie into your dApp
Check out the documentation on github at: 
 - https://github.com/zippiehq/vault
 - https://github.com/zippiehq/vault-api
 - https://github.com/zippiehq/vault-web3-provider