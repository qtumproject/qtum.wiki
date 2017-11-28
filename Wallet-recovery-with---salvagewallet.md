*****



### Overview

This is the Qtum wallet “**Overview**” page, it shows the following:

Balances

- Available
- Pending 
- Total




![Receive](http://92.222.69.86/images/2.png)



### Transactions

This shows any transaction that may have taken place, both incoming and outgoing transactions are displayed, this includes staked coins as well.



### Basic wallet functions

On the left side of the wallet, we can find basic wallet functionality such as:

- Send
- Receive
- Smart Contract
- Transactions (This is a more detailed and full historical set of transactions)


### Send Menu

On the send menu, we have different functions, all are quite basic to learn and use.

[Receive](http://92.222.69.86/images/5.png)

![Receive](http://92.222.69.86/images/6.png)

**Pay to:** Here we’ll enter the address we want to send Qtum to **(Only Qtum ignition addresses will work).**

**Label:**  Optional, as it’s stated, it’s just a name/tag

**Amount: **Here we enter the amount of Qtum we want to Send 

Once all fields are covered, we can click on the “Send” button and the Qtum coins will be sent to the address we entered above.



### Receive

Here we can display our Qtum wallet address and even generate new ones!

This is useful for receiving payments from more than one sender and helps you keep track of each transaction.

![Receive](http://92.222.69.86/images/1.png)







To obtain the deposit address, simply click on “Request Payment” and you’ll see a popup dialog show up with your Qtum wallet deposit address. Here you can receive coins from your exchange or from other users. For this tutorial, we’ll do a test deposit of 76 Qtum.



![Receive](http://92.222.69.86/images/4.png)



### Transactions

Here you can see both incoming and outgoing transactions, shows all historical transactions, on the screenshot we have a pending transaction with a few confirmations.



![Receive](http://92.222.69.86/images/7.png)

![Receive](http://92.222.69.86/images/8.png)

![Receive](http://92.222.69.86/images/9.png)



### Wallet Encryption

First, let’s encrypt this wallet before making the backup, this will allow the backup to be encrypted as well. Go to settings -> Encrypt wallet.    

![Receive](http://92.222.69.86/images/10.png)

Next, let’s enter the password for this wallet, **please remember this password because without it you’ll lose access to your Qtum**.



![Receive](http://92.222.69.86/images/11.png)



After the password is entered and accepted, the wallet will restart and it'll be encrypted.



### Wallet Backup



![Receive](http://92.222.69.86/images/12.png)



To access the backup option, we go into File/Backup Wallet and then we enter route and name.



![Receive](http://92.222.69.86/images/13.png)



After the backup’s name is entered and we’ve verified the route where the wallet is being saved to, we can click on save. Now we’ve successfully backed up our wallet.



### Restore wallet backup

There’s currently no option to restore a backup from the UI, we need to do it manually. Please close the wallet before doing this. 

**On Windows: **

​	Go to %appdata%/Qtum and copy the wallet.dat to that folder, here’s some screenshots showing the process *(we’re assuming the wallet is already backed up to the Documents folder)*:





![Receive](http://92.222.69.86/images/15.png)



First, we click on the search tool in Windows, and then we type %appdata%, click on the folder that shows and this will open the following:

![Receive](http://92.222.69.86/images/16.png)

Next, we open the Qtum folder and copy back our backup which in this example was located in Documents, we’ll be asked if we want to replace the file so we click on yes.

![Receive](http://92.222.69.86/images/17.png)



### On Mac:

​	Go to ~/Library/Application\ Support/Qtum/ and copy the wallet.dat to that 			folder, here’s some screenshots showing the process *(we’re assuming the wallet is already **	**backed up to** **the Documents folder)*:



![Receive](http://92.222.69.86/images/18.png)

![Receive](http://92.222.69.86/images/19.png)

![Receive](http://92.222.69.86/images/20.png)

Now we simply copy back the backed up wallet.dat to this folder, and then relaunch the Qtum Wallet, we have successfully restored from backup.



### On Linux:

​	Go to ~/.qtum/ and copy the wallet.dat and copy the wallet.dat there



![Receive](http://92.222.69.86/images/21.png)



This screenshot is taken on Lubuntu, the process will change depending on which UI/Desktop you’re using, however, the route will be the same: ~/.qtum/ 



### Staking 

In order for staking to take place we must: 

1. Have a transaction with more than 500 confirmations on the blockchain
2. Unlock our wallet prior to staking (preferably before reaching 500 confirmations on your inputs).
3. Keep our wallet open at all times, otherwise even if our coins are matured, they won’t be able to stake.

Here’s how to unlock the wallet for staking only



![Receive](http://92.222.69.86/images/22.png)



**Remember to have your wallet open 24/7, if you close it, you won’t be able to stake**

![Receive](http://92.222.69.86/images/23.png)

**Please make sure “for staking only” is selected.**



## Salvagewallet



This is an advanced and very useful way to recover your wallet, it can solve a number of issues:

 * Balance incorrectly displayed 
 * Fix a broken wallet
 * Fixes wallet startup issues



Let's begin by adding the —salvagewallet flag to the Qtum Core launcher:

![Receive](http://92.222.69.86/images/3salvagewallet.jpg)



We right-click on the launcher and go to Properties -> Shortcut. And on Target we add —salvagewallet after the closing ""

Next, we click Ok to save.

![Receive](http://92.222.69.86/images/2salvagewallet.jpg)



We can see here that the wallet's rescanning all blocks, this means we did the previous step correctly, the original wallet has been backed up and now it's re-syncing with the new copy.

![Receive](http://92.222.69.86/images/11salvagewallet.jpg)

We can go ahead and take a look at the Qtum folder by going into the search box and typing %appdata%. 

![Receive](http://92.222.69.86/images/10salvagewallet.jpg)

This will take us to the Appdata folder, just click on qtum and you'll be able to see the folder's contents. **Please be careful and don't copy/delete anything here unless you really know what you're doing.**

Our original wallet is now backed up, you can see it here, it's called "wallet.1511669390.bak", our wallet is now using the wallet.dat file which contains the same private keys as the previous one but on a new "clean" copy.

![Receive](http://92.222.69.86/images/9salvagewallet.jpg)



Now that we've successfully finished recovering our wallet, we can close, go to properties and remove —salvagewallet from the shortcut tab, next we click on "ok", otherwise we'll keep salvaging our wallet every time we open Qtum.

![Receive](http://92.222.69.86/images/12salvagewallet.png)



![Receive](http://92.222.69.86/images/13salvagewallet.png)

