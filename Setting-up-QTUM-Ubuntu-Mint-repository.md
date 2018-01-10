# Using QTUM official Repository on Ubuntu 16.04-17.10 and Linux Mint





We've published our official Qtum repository on http://repo.qtum.info, this repository supports the following distributions:

### Ubuntu 

16.04 - 17.10

### Mint 

18.x

More distributions will be added in the future, this document will be updated to reflect those changes.

### Tutorial focus

This tutorial assumes you have a basic knowledge of linux and terminal usage, the entire process uses the linux terminal.

### Obtaining signing key

First, we need to obtain the Qtum signing key from the ubuntu keyserver, here's how:

`sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys  BF5B197D`

This will download and add the Qtum signing key to your linux install.



### Adding repository to your APT sources.

`sudo su` - Sudo to root first

` echo "deb http://repo.qtum.info/apt/ubuntu/ xenial main" >> /etc/apt/sources.list`

This will add the repository to your APT sources file. **NOTE:** Please remember to change "xenial" for your Ubuntu version codename <!--(for instance, Ubuntu 17.10 codename is artful, in this case you need to replace xenial for artful)-->

### Refreshing APT sources and installing Qtum

`sudo apt update && sudo apt install qtum`

By doing this, we'll update our sources and install Qtum on our ubuntu Box



### Launching Qtum



Launching is simple, we just go to our applications menu and scrolldown/search for qtum 

<img src="http://92.222.69.86/images/qtumrepo/1.jpg" width="800">



<img src="http://92.222.69.86/images/qtumrepo/3.jpg" width="800">



This works, we can launch our Qtum wallet and start syncing!

