

# Translation process overview

## For developer 
 - translate and update Weblate
 - Follow the steps in Example of translation process for developer
 - Push the changes
 - When changes are in master, login to Weblate and at https://translate.zippie.org/projects/zippie/home/#repository do a Pull to get the latest

## For translator
 - Login to Weblate
 - Translate strings at https://translate.zippie.org/projects/zippie/home/#translations
 - Click Translate
 - Update/Add a translation
 - Click Save
 - Hint: To see translations for the current string to other languages, click “Other languages”
 - For step-by-step instructions, see Translate strings in WebLate

## For developer/manager 
 - push to GitHub
 - After translations have been made
 - Login to Weblate
 - Open https://translate.zippie.org/projects/zippie/home/en/#repository
 - Commit
 - Rebase
 - Push
 - After build, check that the new translations show up correctly in UI
 - Translate strings in WebLate
 - Press the Translate button, at the far right, for the language in question 
 - Fill in the translation 

## Translation string id naming convention
Instructions for developers when adding translatable strings to source code.

## Recommendations
 - Use screen names as prefix after removing “Screen”/“View”
 - Use small letters
 - Separate words by dot, except for words that are treated as one unit, like receiveAccount, which is camelCased
 - Generic strings like “OK”, “Cancel”, “Previous” or strings that likely aren’t very specific to one screen have the word itself as id (easiest way to check which ones exist is to look in src/locales/en/messages.po or search for <Trans in source code)
 - Do not use component types (label, button etc) as part of name, rather focus on the context/action

 ## Examples
 ### General
screen.context/action
Eg. wallet.title, wallet.subtitle, redeemCheck.redeem

### Settings
screen.submenu.title
Eg. settings.general.title, settings.id.security.title

### Forms
screen.field.context
Eg. send.amount.required, send.currency.must.select

### Exceptions
Like general but suffixed with .error
Eg. wallet.update.error, redeemCheck.redeem.error, readCard.createCheck.error, transaction.cancel.error








Example pictures from UI before strings are translated








(without modifying Source), in this case in Finnish and press Save. Hint: Below, when selecting “Other languages” you can see their translations which might help you out.
 
When you are done, inform your project leader

## Add a new language (for developer)
 - `yarn add-locale languageCode`, eg. `fr` for French, refer to manual for more info
 - Add it to Git
 - Login to Weblate and pull


## Example of translation process for developer
```xml
<Trans id="wallet.title"/>
```
```bash
yarn extract # add --clean to remove old one if you updated id
# If refreshing now it should look like
```

src/locales/en/messages.po 
#: src/views/WalletView.jsx:183
msgid "wallet.title"
msgstr "wallet.title"

Change “wallet.title” to "My accounts"
```
yarn compile
```

If refreshing now it should look like
 
Once pushed it can be retrieved by Weblate and translator can update English translations as well as adding translations for the other languages we support

Translation string id naming convention
Instructions for developers when adding translatable strings to source code.

## Recommendations
Use screen names as prefix after removing “Screen”/“View”
Use small letters
Separate words by dot, except for words that are treated as one unit, like receiveAccount, which is camelCased
Generic strings like “OK”, “Cancel”, “Previous” or strings that likely aren’t very specific to one screen have the word itself as id (easiest way to check which ones exist is to look in src/locales/en/messages.po or search for <Trans in source code)
Do not use component types (label, button etc) as part of name, rather focus on the context/action

Examples
General
screen.context/action
Eg. wallet.title, wallet.subtitle, redeemCheck.redeem

Settings
screen.submenu.title
Eg. settings.general.title, settings.id.security.title

Forms
screen.field.context
Eg. send.amount.required, send.currency.must.select

Exceptions
Like general but suffixed with .error
Eg. wallet.update.error, redeemCheck.redeem.error, readCard.createCheck.error, transaction.cancel.error








Example pictures from UI before strings are translated








