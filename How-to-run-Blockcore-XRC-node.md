Primary configuration of your node

It is good to update your server to latest software:

    apt-get update
    apt-get upgrade -y
    apt-get dist-upgrade -y
    apt-get autoremove -y
    apt-get autoclean –y

Create a new user for your node. It's much safer then to run it under root.

    adduser mynode
    usermod -aG sudo mynode

For correct compilation it is necessary to install:

    apt-get install git cmake build-essential libssl-dev pkg-config libboost-all-dev libsodium-dev libzmq5 tmux libc-dev librocksdb-dev

and MS .Net Core Framework 6 SDK

https://docs.microsoft.com/en-us/dotnet/core/install/linux-ubuntu

    wget https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
    sudo dpkg -i packages-microsoft-prod.deb
    rm packages-microsoft-prod.deb

And install SDK 6

    sudo apt-get update && \
    sudo apt-get install -y dotnet-sdk-6.0

After completing these steps you can continue with a first run.
First run of blockcore node

Switch to your new user (mynode) and run new TMUX session.

     su mynode
     tmux new -s xrcnode

Later you will attach this session with command.

     tmux a –t xrcnode

Next step is cloning of master branch of actual node under your user (su mynode).

Go to \home\mynode\

And clone this git:

    git clone https://github.com/XRCPlatform/blockcore

Now go to project folder.

Go to \home\mynode\blockcore\src\Node\Blockcore.Node

then call:

    dotnet restore
    dotnet build

Run node with param -testnet.

    dotnet run –testnet --chain=XRC

Don't wait for download and stop node with CTRL+C. Configure your node

Now go to new folder under your user (can be hidden) \home\mynode\.blockcore\.. and open file xrhodium.conf:

    nano xrhodium.conf

### TestNET configuration

**Add testnet peer**

Change line:

     #addnode=ip:port

To:

     addnode=x.x.x.x (ask for some IP in community Discord)

**To allow access to API RPC-JSON**

Change line:

    #server=0

To:

    server=1

**To enable Upnp**

Change line:

    #upnp=0

To:

    upnp=1

**Configure API RPC-JSON access authentication**

If you don't need to secure access to API RPC-JSON just set server=1 only.

Change lines:

    #rpcbind=127.0.0.1
    #rpcallowip=127.0.0.1

To

    rpcbind=0.0.0.0
    rpcallowip=0.0.0.0

Add lines:

    rpcuser=youruser
    rpcport=16661 (this is default testnet rpc port)
    rpcpassword=yourpsw

Save it.

Now run node again and download whole blockchain.

Then go back to \home\mynode\blockcore\src\Node\Blockcore.Node

And run again:

    dotnet run –testnet --chain=XRC

**!!!!!!!!!!FOR TESTNET: If your node is not syncing is necessary to mine new block.**