
This tutorial covers how to compile and create a Smart Contract on the QTUM blockchain platform, the sample code is a basic "Hello World" contract.

### Development environment

Any advanced editor will suffice for developing Smart Contracts for Qtum. I've personally used [**Atom Editor**](https://atom.io/) and **[Intellij Idea Community Edition](https://www.jetbrains.com/idea/)**

### Installing the solidity compiler

We need this installed to compile our smart contracts and obtain the bytecode and abi used on the QTUM wallet app.



## Linux



### Ubuntu: 

On ubuntu we can install solidity from the official Ethereum repository, here are the steps:

`sudo add-apt-repository ppa:ethereum/ethereum `

`sudo apt-get update `

`sudo apt-get install solc` 

### Arch: 

Archlinux has solidity on their official repository, it's very easy to install:

`sudo pacman -Sy solidity`

### Mac

On homebrew:  We need to have Xcode installed and setup before installing homebrew and doing. Please check out homebrew's site if you haven't installed it before: https://brew.sh/

Once you have homebrew up and ready:

```
brew update
brew upgrade
brew tap ethereum/ethereum
brew install solidity

brew linkapps solidity
```



### Building and Compiling our first Smart Contract

As stated earlier, we recommend using an IDE like Atom which has plugins to help with solidty development. However, there's many options as to which editor to choose. For this tutorial, we'll go with the helloworld example from here:  

**pragma solidity ^0.4.21;** 

**contract helloWorld {**

**function renderHelloWorld() returns (string) {**

**return 'helloWorld';**

 **}**
**}**

#### Compiling: 

`solc -o /Users/mike/Qtum/documentation/contracts/ --bin --abi helloworld.sol`

The above will give us two new files : 

- helloWorld.abi
- helloWorld.bin

We can open these two files on a text editor and copy their contents so we can paste on the QTUM wallet and create the contract we just compiled.



Now, before we go any further, we need to make sure we have some funds on our wallet before we proceed, otherwise the process will fail.



![Receive](http://92.222.69.86/images/contracts/1.png)



### Creating contract on QTUM



We have to go to Smart Contracts -> Create and enter the bytecode and ABI data on these boxes. 



![Receive](http://92.222.69.86/images/contracts/2.png)





![Receive](http://92.222.69.86/images/contracts/3.png)



![Receive](http://92.222.69.86/images/contracts/4.png)

Now, we need to make sure that the address we select as "Sender Address" actually has some funds in it. 

Once we're done, we just need to click on "Create Contract"



![Receive](http://92.222.69.86/images/contracts/5.png)



We've succesfully created a contract on the QTUM blockchain! 

We can actually look up  this contract address on our block explorer by going to 



https://testnet.qtum.org/address/b72ebceda507da5de627b08ea64197ec974c4ed6

Notice how we entered the contract address b72ebceda507da5de627b08ea64197ec974c4ed6 here



![Receive](http://92.222.69.86/images/contracts/6.png)

We can see here the contract send which was created a few seconds ago 

![Receive](http://92.222.69.86/images/contracts/7.png)



![Receive](http://92.222.69.86/images/contracts/8.png)





