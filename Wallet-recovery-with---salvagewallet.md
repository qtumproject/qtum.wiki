This is an advanced and very useful way to recover your wallet, it can solve a number of issues:

 * Balance incorrectly displayed 
 * Fix a broken wallet
 * Fixes wallet startup issues

### PLEASE MAKE SURE TO BACKUP YOUR WALLET BEFORE USING --salvagewallet. It is very likely to corrupt your wallet!

***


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

