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
### Configure The Client
```
cd NTumbleBit.CLI
dotnet run -testnet
```
It will promt you the location of the `client.config` file, edit it:  
```
rpc.url=http://localhost:18332/
rpc.user=user
rpc.password=password
tumbler.server=http://localhost:5000
outputwallet.extpubkey=
outputwallet.keypath=
```
The `outputwallet.extpubkey` and `outputwallet.keypath` defines the wallet where you will mix out your bitcoins from your bitcoin core. Probably every major Bitcoin wallet provides a way to acquire their extpubkey and keypath.  

Note that you can't use bitcoin core as the extpubkey is hashed.

You may use [Copay](https://copay.io/) for both testnet and main net.

Alternatively do it with [HiddenWallet](https://github.com/nopara73/HiddenWallet):
#### HiddenWallet

```
git clone https://github.com/nopara73/HiddenWallet/
cd HiddenWallet/
git checkout NTumbleBitTest
cd src/HiddenWallet/
dotnet restore
dotnet run
```
Edit the `Config.json` of HiddenWallet like this:
```
{
  "DefaultWalletFileName": "Wallet.json",
  "Network": "TestNet",
  "ConnectionType": "Http",
  "CanSpendUnconfirmed": "True",
  "UseTor": "False",
  "TorHost": "127.0.0.1",
  "TorSocksPort": "9050",
  "TorControlPort": "9051",
  "TorControlPortPassword": "ILoveBitcoin21"
}
```
Generate wallet and get the extpubkey
```
dotnet run generate-wallet
dotnet run show-extpubkey
```
Copypaste the extpubkey to NTumbleBit's `client.config`:  
`outputwallet.extpubkey=`  
And for the path specify simply `3`, what is the path of the non hardened keys in HiddenWallet, what NTumbleBit's CLI requires:  
`outputwallet.keypath=3`  
Miscellaneous:  
`dotnet run receive`  
`dotnet run show-balances`  
`dotnet run send btc=0.1 address=mmSpEv8onq4oPMd5fb7Z6wLf49a4Ss7UPL`  
`dotnet run send btc=all address=mmSpEv8onq4oPMd5fb7Z6wLf49a4Ss7UPL`  

### Run The Client
Then run the client again:
```
dotnet run -testnet
```
The client connects to your running bitcoin core and send funds from it (through the TumblerServer) into your output wallet, that you defined in the `client.config` file.

#WARNING  
Do NOT lose connection during the process, you may lose money. You can see if money is still being tumbled by checking bitcoin core's watch only addresses.  
If the process is over, there should be no money on watch only addresses.  
By pressing `Enter` you can stop the NTumbleBit.CLI process and running it again with `dotnet run -testnet -onlymonitor` command it will tell the CLI not to start Tumbling more coins, but finish those what are in process.