# 1. Bitcoin Core
NTumbleBit depends on Bitcoin Core, it works in pruned mode, too. I will show you how to run and configure it on the testnet.

First [download Bitcoin Core](https://bitcoin.org/en/download). Then create/edit your bitcoin.conf:
```
# Run on the test network instead of the real bitcoin network.
testnet=1

# server=1 tells Bitcoin-Qt and bitcoind to accept JSON-RPC commands
server=1

# Optional: pruning can reduce the disk usage from currently around 120GB (or 8GB testnet) to around 2 GB.
prune=2000
```
Finally run it.  

# 2. .NET Core
NTumbleBit is built upon .NET Core.
You will need:

1. [NET Core Runtime 1.1.1](https://github.com/dotnet/core/blob/master/release-notes/download-archives/1.1.1-download.md)
2. [NET Core SDK 1.1.0 Preview 2.1](https://github.com/dotnet/core/blob/master/release-notes/download-archives/1.1-preview2.1-download.md) (see below)

You can easily install the SDK on ubuntu systems after having installed the runtime by running
```
sudo apt-get install dotnet-dev-1.0.0-preview2.1-003177
```
If you have any issue, please check the [FAQ](https://github.com/NTumbleBit/NTumbleBit/wiki/FAQ), before posting an issue.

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
## The Client
### Configure The Client
```
cd NTumbleBit.CLI
dotnet run -testnet
```
It will prompt you the location of the `client.config` file, edit it:  
```
tumbler.server=http://localhost:5000
outputwallet.extpubkey=
outputwallet.keypath=
```
The `outputwallet.extpubkey` and `outputwallet.keypath` defines the wallet where you will mix out your bitcoins from your bitcoin core. Probably every major Bitcoin wallet provides a way to acquire their extpubkey and keypath.  

Note that you can't use bitcoin core as the extpubkey is hashed.

You can use Copay or [HiddenWallet](https://github.com/nopara73/HiddenWallet) to get the extpubkey, or use another Bitcoin Core RPC interface:
#### Copay
Create a new Testnet Wallet:
Click on the top left button to open the menu, and click on `Add new wallet`.

![](https://aois.blob.core.windows.net/public/NTumbleBit/1.png)

Click on `Create new Wallet`.

![](https://aois.blob.core.windows.net/public/NTumbleBit/2.png)

Click on `Advanced options`, activate `Testnet`.

![](https://aois.blob.core.windows.net/public/NTumbleBit/3.png)

You have now your new wallet on testnet which should be empty (contrary to the following screen).
Select the top right settings:

![](https://aois.blob.core.windows.net/public/NTumbleBit/4.png)

Click on `Advanced`:

![](https://aois.blob.core.windows.net/public/NTumbleBit/5.png)

Click on `Wallet information`:

![](https://aois.blob.core.windows.net/public/NTumbleBit/6.png)

Now you can copy the extpubkey by clicking on it.

![](https://aois.blob.core.windows.net/public/NTumbleBit/7.png)

Use it in your `Client.config` file.
```
outputwallet.extpubkey=tpubDCv6h3AqFXzjQpLnubExzkdyHsngEicFHDsHaGgTMtiSbBXcqN3XuzGPW6hv85R7F8DuQcnJGSXV9knSoG54auiDfzSRsVFvb9QtDBwnukp
outputwallet.keypath=0
```
After running the NTumbleBit.Client, after each cycle, your output wallet will receive some coins. It can takes a while depending how much long the cycle is. (on testnet, it will take 24 blocks to get your first coins in the output wallet, followed by one coin every 2 blocks)
![](https://aois.blob.core.windows.net/public/NTumbleBit/8.png)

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

#### Bitcoin Core
If you want to use another bitcoin core as output wallet, you need to configure rpc settings:
```
outputwallet.rpc.url=...
# Then one method of authentication, either user/password or cookiefile:
outputwallet.rpc.user=...
outputwallet.rpc.password=...
outputwallet.rpc.cookiefile=...
```

### Run The Client
Then run the client again:
```
cd NTumbleBit.CLI
dotnet run -testnet
```
The client connects to your running bitcoin core and send funds from it (through the TumblerServer) into your output wallet, that you defined in the `client.config` file.

# WARNING  
Do NOT lose connection during the process, you may lose money. You can see if money is still being tumbled by checking bitcoin core's watch only addresses.  
If the process is over, there should be no money on watch only addresses.  
By pressing `Enter` you can stop the NTumbleBit.CLI process and running it again with `dotnet run -testnet -onlymonitor` command it will tell the CLI not to start Tumbling more coins, but finish those that are in process.