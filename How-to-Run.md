# 1. Bitcoin Core
NTumbleBit depends only on Bitcoin Core, it works in pruned mode, too. I will show you how to run it on the testnet and how to configure it.

First [download Bitcoin Core](https://bitcoin.org/en/download). Then create/edit your bitcoin.conf:
```
# Run on the test network instead of the real bitcoin network.
testnet=1

# server=1 tells Bitcoin-Qt and bitcoind to accept JSON-RPC commands
server=1

# You must set rpcuser and rpcpassword to secure the JSON-RPC api
rpcuser=user
rpcpassword=password

# Optional: pruning can reduce the disk usage from currently around 120GB (or 8GB testnet) to around 2 GB.
prune=2000
```
Finally run it.  

# 2. .NET Core
NTumbleBit is built upon .NET Core.  
Get .NET Core from [here](https://www.microsoft.com/net/core).
And the current version from [here](https://www.microsoft.com/net/download/core#/current).  

# 3. Build

For the server:
```
git clone https://github.com/NTumbleBit/NTumbleBit/
cd NTumbleBit
dotnet restore
cd NTumbleBit.TumblerServer
dotnet run [-testnet]
```

The client will connect to your bitcoind instance and send funds in it through the tumbler into a Extended Public Key of your choice. (All major wallet allows you to get the extended public key they are using)

For the client:
```
git clone https://github.com/NTumbleBit/NTumbleBit/
cd NTumbleBit
dotnet restore
cd NTumbleBit.CLI
dotnet run [-testnet] [-onlymonitor]
```

Then follow the instructions (it will requires you to maybe edit a configuration file)

**Warning!** Be careful to NOT loose connection during the process, you may loose money. You can see if money is still being tumbled by checking BitcoinD watch only addresses. If the process is over, there should be no money in watch only addresses. You can decide to stop tumbling further funds while still processing what is currently tumbled by running with the -onlymonitor option.