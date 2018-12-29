# Get Started with Sync
## Download & Install Sync
### Install Sync on Windows
1. [Download the installation file](https://github.com/vechain/thor-sync.electron/releases)
2. If prompted, click **Run** or **Save**.
3. Open the file called "Sync.exe"
4. Follow the steps to install

### Install Sync on Mac
1. [Download the installation file](https://github.com/vechain/thor-sync.electron/releases)
2. Open the file called "Sync.dmg"
3. Drag Sync to the application folder 

### Install Sync on Linux
1. [Download the installation file](https://github.com/vechain/thor-sync.electron/releases)
2. Open the package, click **OK**
3. Click **install package** 

## System Requirement 
To use Sync, your system will need:
* Windows: Windows 7 and later version
* Mac: Mac OS 10.9 and later version
* Linux: TBD


# Wallet
TBD

## Create  Wallet
1. On your computer, open Sync
2. At top right in home page , click <img src="Images/wallets.png" width = "16px" height = "16px" align=center /> , it will direct to wallet app
3. At the top, click **New** 
4. Fill in fields to personalize your wallet 
5. Write down the mnemonic words
6. Verify the mnemonic words 


## Import Wallet 
1. On your computer, open Sync
2. At top right in home page , click <img src="Images/wallets.png" width = "16px" height = "16px" align=center /> , it will direct to wallet app
3. At the top, click **Import** 
4. Choose the method of import and fill in fields
5. Once the information verified, you can fill in fields to import your wallet 

# Wallet Security 
## Keep Your Wallet Safe
The mnemonic phrases/keystore stores all the information that is needed at any point in time to recover your wallet. The mnemonic phrases/keystore should be stored in a secure place. It ensures you have had a back-up in a scenario where your computer breaks down or becomes unusable due to any reason. In such cases, all you need is your mnemonic phrase/keystore to recover your wallet.

## Export Keystore
1. On your computer, open Sync
2. At top right in home page , click <img src="Images/wallets.png" width = "16px" height = "16px" align=center />  , it will direct to wallet app
3. Click the wallet you which needs to export the key store
4. Click **Backup**
5. Input the wallet password to verify 
6. You can copy the key store or export to the path where you want to store.

## Reset Password 
You can change your wallet's name and password after wallet's password verified. 
1. On your computer, open Sync
2. At top right in home page , click <img src="Images/wallets.png" width = "16px" height = "16px" align=center />  , it will direct to wallet app
3. Click the wallet you which needs to change the password
4. Click **Reset Password**
5. Verify the password



# Browse the DApps/Web
Sync is not an ordinary browser. With sync, it's easy to get to websites but also decentralize application (DApps). Once the Sync is opened, it will automatically connect to the built-in node.  

## Choose the Network and Node 
### Connect to Built-in Node
1. Click on the network ,at left of the address bar(it shown the network MAINNET /TESTNET /DEVNET/UNKNOWN)
![addressBa](Images/addressBar.png)

2. Choose the network and node you would like to connect

### Add  Custom Node 
1. At top right in home page, click  <img src="Images/settings.png" width = "16px" height = "16px" align=center />
2. Click <img src="Images/add.png" width = "16px" height = "16px" align=center /> on Nodes section
3. Input the name which can help you to identity the node 
4. Input the URL with port (ex:http://localhost:8669)
5. Wait for a sec ,it will automatically identity the network (MAINNET /TESTNET /DEVNET /UNKNOWN) and add the node to the list.
6. At the left of the address bar,clock on the network, 
7. Choose the network and node you would like to connect
    

    
### Edit  Custom Node's Name
    
1. At top right in home page, click  <img src="Images/settings.png" width = "16px" height = "16px" align=center />
2. Click <img src="Images/add.png" width = "16px" height = "16px" align=center /> on Nodes section
3. Click **EDIT** 
4. Change the node's name
5. Click **SAVE**
    
### Delete  Custom Node
    
1. At top right in home page, click <img src="Images/settings.png" width = "16px" height = "16px" align=center />
2. Click  <img src="Images/add.png" width = "16px" height = "16px" align=center /> on Nodes section
3. Click **EDIT** 
4. Click **DELETE**

 
##  Network's Name
 There is a tag shown before the node's name and network status . it show the network  
*   **MAINNET**  /  **TESTNET** / **DEVNET** / **UNKNOWN**

>DEVNET is [standalone mode](https://github.com/vechain/thor#sub-commands)
>UNKNOWN is a network which is not official listed 

## Network Status 
 There are three colors show the network status : 
 1.  **Green** <img src="Images/synced.png"  height = "16px" align=center /> :  The node is synced
 2.   **Orange** <img src="Images/syncing.png"  height = "16px" align=center />: The node is  syncing 
 3. **Red** <img src="Images/outOfSync.png"  height = "16px" align=center />:  The node is out of sync 

## Go to APPs or Websites
1. At the top center, input the website/DAppS name or URL in the address bar
![addressBa](Images/addressBar.png)
2. Pick a suggestion/recently visited, or press Return/Enter to go directly to the address you typed.

## APPs Shortcuts  
*  Add new shortcut 
    1. At right of the address bar , Click <img src="Images/addShortcut.png"  height = "20px" align=center />

    2. Click <img src="Images/addShortcut.png"  height = "20px" align=center />**Add shortcut**" to confirm.If you want to dismiss the action, you can click anywhere to cancel the action

* Remove shortcut
    1. In DApp/website
        1. At right of the address bar , Click <img src="Images/removeShortcut.png"  height = "20px" align=center />
        2. Click <img src="Images/removeShortcut.png"  height = "20px" align=center />**Remove shortcut**" to confirm.If you want to cancel, you can click anywhere to cancel the action

    2. In homepage
        1. Move-over your pointer to the shortcut which you want to remove and wait for a second.
        2. Click the <img src="Images/edit.png"  height = "20px" align=center /> at top right 
        3. Click **REMOVE**

* Edit shortcut's name
     1. Move-over your pointer to the shortcut which you want to edit
     2. Click the <img src="Images/edit.png"  height = "20px" align=center /> at top right 
     3. Input the name which you would like to name the shortcut
     4. Click **SAVE** to finished the editing.
    
#  Interact with DApps 
When you are going to interact with a DApp,  Once the DApp sends the signing request to sync, it will automatically pop-up a signing window and request you to sign the transaction/content. when the signing details are popped-up, it will show clauses/contents which you need to sign. 


Summary - it summarize the purpose of  transaction
Description - it describe the purpose of  clauses

There are two different type of interaction :
1. blockchain-wise action:  once the transaction is signed , it will be broadcast to blockchain 
2. signing-wise  : it will not show on blockchain , therefore, i does not cost any token . 


>**1.** All the signed transaction/certificate are stored in local, therefore, it only shows the transaction/content which is the same computer as you signed the transaction.

>**2.** Before signing a transaction or signing a certificate, you need to create or import a wallet first

## Signing a Transaction
For signing a transaction ,on the left column, it will show the transaction summary ;number of clauses; the description of each clause. For the right column ,you can choose which wallet is going to sign the transaction and also  transaction priority.

1. Review the content which is send by DApp
2. Choose a wallet to sign the transaction
3. Modify the priority if needed 
4. Input wallet's password
5. Click **SIGN**

## Signing a Certificate
The certificate is a message signing based mechanism which can easily provide  your identification or you to agree to your terms or agreements  to the app.

1. Check the type of certificate(<img src="Images/cer-identification.png"  height = "20px" align=center /> / <img src="Images/cer-agreement.png"  height = "20px" align=center />)
2. Review the content which is send by DApp
3. Choose a wallet to sign the certificate
4. Input wallet's password
5. Click **SIGN**

# Activity 
You can view all signed activity for your transactions and certificates, you can also reveal the transaction in an DApp or built-in explorer(Insight).

##  Activity Overview
1. At top right ,click  <img src="Images/activity.png"  height = "20px" align=center /> or <img src="Images/activity-sending.png"  height = "20px" align=center />
2. The list will show all the signed transaction and certificates


## Reverted Transaction  
 When the transaction is reverted , it will be shown <img src="Images/reverted.png"  height = "20px" align=center /> next to transaction status.  There are many reasons may cause the transaction reverted. if the reverted is shown, please check the transaction you sent.
 
## Transaction Status 
There are 4 status of transaction :
1. **Sending** <img src="Images/sending.png"  height = "20px" align=center />
  : After signing a transaction , sync will send the signed transaction to node. if the transaction can not be send , you can click  <img src="Images/retry.png"  height = "20px" align=center /> to resend. 
2. **Confirming** <img src="Images/confirming.png"  height = "20px" align=center /> : The transaction is confirming. stage.
3. **Confirmed** <img src="Images/confirmed.png"  height = "20px" align=center /> : The transaction is confirmed.
4. **Error** <img src="Images/error.png"  height = "20px" align=center />  :  The transaction is expired, can not be resend. 


##  Reveal Transaction 
1. **In DApp** 
    1. At top right ,click  <img src="Images/activity.png"  height = "20px" align=center /> or <img src="Images/activity-sending.png"  height = "20px" align=center />
    2. Click the transaction which you would like to overview
    3. Click  <img src="Images/link.png"  height = "20px" align=center />  to reveal transaction

> Only if the DApp provides the link to check the transaction, otherwise,  you can check it in insight.

2. **In Insight**
    1. At top right ,click  <img src="Images/activity.png"  height = "20px" align=center /> or <img src="Images/activity-sending.png"  height = "20px" align=center />
    2. Click the transaction which you would like to overview
    3. Click  <img src="Images/content-copy.png"  height = "20px" align=center /> ,It will open the insight to query the transaction

# Update Sync
Sync releases updates from time to time. Install the update version for feature, security fixes and improved software  stability.Sync can automatically update when a new version is release. 

## Update Manually ****
1. At top right in home page, click setting
2. Find the row named **Check update** , Click **CHECK**  on the right side.

# Privacy
Before signing any transaction, Sync will not provide wallet list to any DApps , only provide the address which is confirmed by you.

when the transaction is signed , You are sharing your identity which allows the app to see any public information relate to your Address, including balance connected to it . 

# Report an Issue 
Whether you've found an issue in with sync , here's how to report an issue.Thanks a ton for helping make Sync better!

## Go to our issue tracker on GitHub ******
1. At top right in home page, click setting
2. Find the row named **Report an issue** , Click **Open**  on the right side.
3. It will be redirect to Github login page
4. Login to Github / register an account
5. Filled-in the issue template 
6. Click  **Submit new issue**




#  Keyboard Shortcuts
## Open a New Tab
Windows : **Ctrl + T**
MacOS : **⌘ + T**
## Close Tab
Windows : **Ctrl + W**
 MacOS : **⌘ + W**
