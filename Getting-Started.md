**Content:**
* [Installation](#installation)
* [Verify correct installation](#verify-correct-installation)
* [Usage](#usage)
* [Advanced Topics](#advanced-topics)

# Installation

## Manual Installation
The standard-way of installing KeePass plugins is to place them in KeePass's Plugin folder under `C:\Program Files (x86)\KeePass Password Safe 2\plugins`. [Download the PLGX-File](https://github.com/Kyrodan/KeeAnywhere/releases/latest) and copy it to that folder.

_Remarks:_ The preferred distribution is the PLGX-File. The ZIP-File is only needed for special cases. If you have demand for it you have to unpack the downloaded file in the plugins folder under `C:\Program Files (x86)\KeePass Password Safe 2\plugins` first.

## Automatic Installation using Chocolatey
[Chocolatey](http://chocolatey.org/) is a package manager for Windows. To install KeeAnywhere (and KeePass, if not present) just type `choco install keepass-plugin-keeanywhere` in a command shell. 


# Verify correct installation
After installation please start KeePass. It now compiles KeeAnywhere. If it fails, an error occurs. In this case please follow [Troubleshooting](Troubleshooting). 

Verify that all conditions are met:
* Under `Tools - Plugins...` and entry for KeeAnywhere exists
* The menu entry `Tools - KeeAnywhere Settings...` exists
* The menu entry `File - Open - Open from Cloud Drive...` exists


# Usage

## Add Account
The first time you use the plugin you will be asked to add your cloud account. Go to `Tools - KeeAnywhere Settings...`. In this dialog click on `Add...` and chose your Cloud Provider from the drop-down list. Follow the instructions on the screen until the creation dialog closes automatically. A new Account should now have been created in the accounts list.

## Open Database from Cloud Drive
After adding your first account, you can choose your Database from your cloud storage: click on `File - Open from Cloud Drive...`. In this dialog browse through your cloud drives and select your database to open. 

# Advanced topics
## Which Account Storage Location should I choose?
KeeAnywhere has several options where to store account details. These details **do not** contain your password. But it contains an user specific authorization key (secret) that is created when you allow KeeAnywhere to access your cloud storage. 

Options:
* `Local User Secure Store` (_default_) stores account details in `%LOCALAPPDATA%\KeePass\KeeAnywhere.Accounts.json`. All secrets are encrypted and can only be accessed by the currently logged in user (like in `Windows Credential Manager` but without limitations in length).
* `KeePass Configuration` stores account details in `KeePass.config.xml` file. This option is dedicated to "portable solutions" (= without the need to install KeeAnywhere on your computer). If you connect KeeAnywhere to a cloud provider, a token (a kind of secret) is issued by the cloud provider which - in conjunction with a secret App-ID is used to access your cloud storage. This secret is **not** your password. But: **All tokens are stored in clear text (unencrypted). Keep this in mind if you share your `KeePass.config.xml`.** This is a trade-off-decision between simple usability and lower security.
* `Windows Credential Manager` (_deprecated_) stores account details in the credential manager of your current computer. Secrets are encrypted and can only be accessed by the currently logged in user. This option is deprecated since Version 1.3.0 and cannot be used anymore: It has limitations in the length of stored secrets which gets exceeded by some providers.

## Open Database by URL
All accessible databases can be opened by its special URL. This URL can be determined e.g. via `Open from Cloud Drive...` dialog. It can be used widely in KeePass for e.g. Synchronisation, Triggers, Open URL, etc. You do not need to provide Username and Password if possible - just leave these fields blank.

Details of this URL-Schema can be found [here](URL Specification).

## Rename an Account
Steps to rename an account:

1. go to `Tools - KeeAnywhere Settings...`

2. select an account by single-click

3. single-click this selected account again (like in Windows Explorer). Be not too fast - it should not be recorgnized as double-click.

4. The account name changes to an input field

5. Type your changes

6. Press <Enter> to save changes; Press <Esc> to cancel changes.

## Using a Proxy
KeeAnywhere supports KeePass's Proxy settings. Go to `Tools - Options...`, select `Advanced` tab und click on `Proxy...` in the lower right corner. Here you can set your proxy settings which are also used by KeeAnywhere.

## Synchronization
If you like to synchonize two databases in different locations, you can synchronize these two databases. This works with KeePass built-in functions and is described in details [here](http://keepass.info/help/v2/sync.html)