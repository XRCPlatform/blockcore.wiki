# About MiningCore
**Use at your own risks.**

[MiningCore](https://github.com/oliverw/miningcore) (MiningCore Pool) is an open source pool management solution.

Features
* Supports clusters of pools each running individual currencies
* Ultra-low-latency, multi-threaded Stratum implementation using asynchronous I/O
* Adaptive share difficulty ("vardiff")
* PoW validation (hashing) using native code for maximum performance
* Session management for purging DDoS/flood initiated zombie workers
* Payment processing
* Banning System
* Live Stats [API](https://github.com/oliverw/miningcore/wiki/API) on Port 4000
* WebSocket streaming of notable events like Blocks found, Blocks unlocked, Payments and more
* POW (proof-of-work) & POS (proof-of-stake) support
* Detailed per-pool logging to console & filesystem
* Runs on Linux and Windows

# Step by step for XRC
### 1. Buy/rent some server (used Ubuntu 20.04)

### 2. Get XRC Node

Use instalation from this wiki https://github.com/XRCPlatform/blockcore/wiki/How-to-run-Blockcore-XRC-node

### 3. Allow ports for XRC Node

**TestNET :**
16661 - testnet API RPC-JSON port
16665 - Node communication port

**MainNET :**
19660 - testnet API RPC-JSON port
37270 - Node communication port

### 4. Setup XRC Node

Run node for first time to create configuration folder ../home/**user**/.blockcore

There you will find config file (/home/**user**/.blockcore/.../xrhodium.conf)

Use this configuration:

    server=1
    usedeprecatedwalletrpc=1
    addnode=45.153.230.230 (testnet node !!)
    txindex=1
    rpcbind=127.0.0.1
    rpcallowip=127.0.0.1
    rpcuser=**rpcuser**
    rpcpassword=**rpcpassword**

Start the node (dotnet run -testnet in /home/**user**/xrhodiumnode/src/BRhodium).

### 5. Create wallet in XRC node

Use CRL commands:

    curl -X POST http://127.0.0.1:16661/ -H 'Authorization: Basic **base64**' -H 'Content-Type: application/json' -H 'cache-control: no-cache' -d '[{"method":"generatenewwallet", "params":["default.wallet","**mypassword**"]}]'
  
Now get addresses (use external address for pool - Example: TC4DtFqA9nnmLZj9Ky3ZnB5PLHE1g1ZFTU):
 
    curl -X POST http://127.0.0.1:16661 -H 'Authorization: Basic **base64**' -H 'Content-Type: application/json' -H 'cache-control: no-cache' -d '[{"method":"getwallet", "params":["default.wallet"] }]'
  
**Now set password for your node 
(this is temporary only for actual process - with next start you have to call it again):**

    curl -X POST http://127.0.0.1:16661 -H 'Authorization: Basic **base64**' -H 'Content-Type: application/json' -H 'cache-control: no-cache' -d '[{"method":"walletpassword", "params":["default.wallet", "**mypassword**", 1073741824] }]'

### 6. Install SDK DOTNET

https://docs.microsoft.com/en-gb/dotnet/core/install/linux-ubuntu

For our Ubuntu 20.04 we will use:

    wget https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
    sudo dpkg -i packages-microsoft-prod.deb
    rm packages-microsoft-prod.deb

    sudo apt-get update; \
    sudo apt-get install -y apt-transport-https && \
    sudo apt-get update && \
    sudo apt-get install -y dotnet-sdk-6.0

### 7. Install PSQL

https://www.postgresql.org/download/linux/ubuntu/

In our case:

    sudo apt-get update
    sudo apt-get -y install postgresql

### 8. Setup MiningCore

Create a new tmux session.

    tmux new -s miningcore

Then in your home user folder

    git clone https://github.com/oliverw/miningcore
    cd miningcore

Depending on your OS Version run either of these scripts:

    ./build-debian-11.sh

or

    ./build-ubuntu-20.04

or

    ./build-ubuntu-21.04

(bash build-ubuntu-20.04.sh)

### 9. Setup Database

Miningcore currently requires PostgreSQL 10 or higher.

Run Postgres's psql tool:

    sudo -u postgres psql

In psql execute:

    CREATE ROLE miningcore WITH LOGIN ENCRYPTED PASSWORD 'your-secure-password';
    CREATE DATABASE miningcore OWNER miningcore;

Quit psql with \q

Import the database schema:

    sudo -u postgres psql -d miningcore -f miningcore/src/Miningcore/Persistence/Postgres/Scripts/createdb.sql

### 10. Config Miningcore

You will have a new /build folder in miningcore folder. Locate coins.json and add there:

    "xRhodium": {
    "name": "xRhodium",
    "symbol": "XRC",
    "family": "bitcoin",
    "coinbaseHasher": {
      "hash": "sha256d"
    },
    "headerHasher": {
      "hash": "x11"
    },
    "blockHasher": {
      "hash": "reverse",
      "args": [{ "hash": "sha256d" }]
    },
    "explorerBlockLink": "https://explorer.xrhodium.org/xrc/blockbyheight/$height$",
    "explorerTxLink": "https://explorer.xrhodium.org/xrc/tx/{0}",
    "explorerAccountLink": "https://explorer.xrhodium.org/xrc/address/{0}"
    },

Create a new config file config.json to same folder.

Some information about configuration is there https://github.com/oliverw/miningcore/wiki/Configuration

And here is our example:

    {
    "logging": {
        "level": "info", 
        "enableConsoleLog": true,
        "enableConsoleColors": true,
        "logFile": "miningcore.log",
        "logBaseDirectory": "/home/mynode/miningcore/logs/",
        "perPoolLogFile": false
    },
    "api":{
        "listenAddress":"0.0.0.0",
        "port":4000,
	"enabled":true
    },
    "banning": {
        "manager": "Integrated",
        "banOnJunkReceive": true,
        "banOnInvalidShares": true
    },
    "notifications": {
        "enabled": true,
        "email": {
            "host": "smtp.example.com",
            "port": 587,
            "user": "user",
            "password": "password",
            "fromAddress": "info@yourpool.org",
            "fromName": "support"
        },
        "admin": {
            "enabled": false,
            "emailAddress": "user@example.com",
            "notifyBlockFound": true
        }
    },
    "persistence": {
        "postgres": {
            "host": "127.0.0.1",
            "port": 5432,
            "user": "miningcore",
            "password": "your-secure-password",
            "database": "miningcore"
        }
    },
    "paymentProcessing": {
        "enabled": true,
        "interval": 180,
        "shareRecoveryFile": "recovered-shares.txt"      

    },
    "pools": [{
        "id": "xRhodium",
        "enabled": true,
        "coin":"xRhodium",
        "address": "TMeb6VUAJP94JW56dizYDc9TUNYnn78htv",
        "rewardRecipients": [{
            "address": "TDDemPLSniXjSnJRcL2bBxbCbuaLyw4dUm",
            "percentage": 1.5
        }],
        "minimumConfirmations": 10,
        "blockRefreshInterval": 3000,
        "jobRebroadcastTimeout": 10000,
        "clientConnectionTimeout": 300,
        "banning": {
            "enabled": true,
            "time": 300,
            "invalidPercent": 50,
            "checkThreshold": 50
        },
        "ports": {
            "3061": {
                "listenAddress": "0.0.0.0",
                "difficulty":0.00001,
                "name": "CPU Mining",
                "varDiff": {
                    "minDiff":0.00001,
                    "targetTime": 1,
                    "retargetTime": 90,
                    "variancePercent": 30
                }
            },		
            "3062": {
                "listenAddress": "0.0.0.0",
                "difficulty": 0.01,
                "name": "GPU Mining",
                "varDiff": {
                    "minDiff": 0.01,
                    "targetTime": 1,
                    "retargetTime": 90,
                    "variancePercent": 30
                }
            },
            "3063": {
                "listenAddress": "0.0.0.0",
                "difficulty": 1.0,
                "name": "ASIC Mining"
            },
            "3064": {
                "listenAddress": "0.0.0.0",
                "difficulty": 10,
                "name": "NiceHash Mining",
                "varDiff": {
                    "minDiff": 10,
                    "targetTime": 5,
                    "retargetTime": 90,
                    "variancePercent": 30
                }
            }
        },
        "daemons": [{
            "host": "127.0.0.1",
            "port": 16661,
            "user": "**rpcuser**",
            "password": "**rpcpassword**"
        }],
        "paymentProcessing": {
            "enabled": true,
            "minimumPayment": 0.5,
            "payoutScheme": "PPLNS",
            "payoutSchemeConfig": {
                "factor": 2.0               
            },
            "walletPassword": "**mypassword**",
            "minersPayTxFees": true
        }
    }]
    }

### 11. Start pool

    cd build
    dotnet Miningcore.dll -c config.json

**Now DONT forget to setup firewall (PSQL, Miningcore API, Node).**

### 12. Setup UI

Install Apache

    sudo apt install apache2

And copy some of UI for miningcore to /var/www/html.

For example https://github.com/umbru/miningcore-ui etc... try find on GitHubwith google

### Tricks

For clearing PSQL you can use:

    TRUNCATE TABLE balance_changes;
    TRUNCATE TABLE balances;
    TRUNCATE TABLE blocks;
    TRUNCATE TABLE minerstats;
    TRUNCATE TABLE payments;
    TRUNCATE TABLE poolstats;
    TRUNCATE TABLE shares;