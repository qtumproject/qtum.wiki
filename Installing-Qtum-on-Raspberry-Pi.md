Just like we did on Debian, we need to download and install Qtum's public key

```wget -qO - http://repo.qtum.info/apt/public.key | sudo apt-key add - ```

This downloads and installs the Qtum public key

### Adding repository to your APT sources.

`sudo su` - Sudo to root first

` echo "deb http://repo.qtum.info/apt/raspbian/ jessie main" >> /etc/apt/sources.list`

This will add the repository to your APT sources file. 

### Refreshing APT sources and installing Qtum

`sudo apt update && sudo apt install qtum`

By doing this, we'll update our sources and install Qtum on our raspberry Box, which can act now as a staking server/node. All we need to do to launch the Qtum daemon is type:
`qtumd -daemon` 

