# 1. Bitcoin Core
NTumbleBit depends on Bitcoin Core, it works in pruned mode, too. I will show you how to run and configure it on the testnet.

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
NTumbleBit is built upon .NET Core. Go ahead and [get it](https://www.microsoft.com/net/core).

# 3. Clone & Restore
```
git clone https://github.com/NTumbleBit/NTumbleBit/
cd NTumbleBit/
dotnet restore
```
## Optional: UnitTest

```
cd NTumbleBit.Tests/
dotnet test
```
Your results should be something like this: 
```
=== TEST EXECUTION SUMMARY ===
   NTumbleBit.Tests  Total: 12, Errors: 0, Failed: 0, Skipped: 0, Time: 15.637s
SUMMARY: Total: 1 targets, Passed: 1, Failed: 0.
```
If a few fails, (they should not, though) don't get stucked, just continue on.

#4. Run
## The Server
```
cd NTumbleBit.TumblerServer
dotnet run -testnet
```
It will promt you the location of the `server.config` file, edit it:
```
rpc.url=http://localhost:18332/
rpc.user=user
rpc.password=password
```
Then run the server again:
```
dotnet run -testnet
```
## The Client
```
cd NTumbleBit.CLI
dotnet run -testnet
```
It will promt you the location of the `client.config` file, edit it:
Then run the server again:
```
dotnet run -testnet
```
The client connects to your running bitcoin core and send funds from it (through the TumblerServer) into your output wallet, that you defined in the `client.config` file.

**Warning!**  
Do NOT lose connection during the process, you may lose money. You can see if money is still being tumbled by checking bitcoin core's watch only addresses.  
If the process is over, there should be no money on watch only addresses.  
By pressing `Enter` you can stop the NTumbleBit.CLI process and running it again with `dotnet run -testnet -onlymonitor` command it will tell the CLI not to start Tumbling more coins, but finish those what are in process.