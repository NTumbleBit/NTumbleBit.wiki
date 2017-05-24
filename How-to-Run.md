# 1. Bitcoin Core
NTumbleBit depends on Bitcoin Core and it works with pruned mode, too. [Download](https://bitcoin.org/bin/bitcoin-core-0.13.2/) Bitcoin Core 0.13.2 (a newer version may work as well) and configure it to work on testnet.

Then create/edit your bitcoin.conf:

```
# Run on the test network instead of the real bitcoin network.
testnet=1

# server=1 tells Bitcoin-Qt and bitcoind to accept JSON-RPC commands
server=1

# RPC user and password may be used if you aren't using the newer 'cookie' authentication
rpcuser=bitcoinuser
rpcpassword=bitcoinuser

# Optional: pruning can reduce the disk usage from currently around 120GB (or 8GB testnet) to around 2 GB.
prune=2000
```

Finally, execute bitcoind or bitcoin-qt, allow it catch up with the network and send like 10+ testnet coins to it.

# 2. .NET Core
NTumbleBit is built upon .NET Core. 

You will need:

1. [NET Core Runtime 1.1.1](https://github.com/dotnet/core/blob/master/release-notes/download-archives/1.1.1-download.md) - if possible download "Runtime installer" and install with `sudo dpkg -i` followed by `sudo apt-get -f install`.
2. [NET Core SDK 1.1.0 Preview 2.1](https://github.com/dotnet/core/blob/master/release-notes/download-archives/1.1-preview2.1-download.md) - if possible download "SDK Binaries" the second column or you can install the SDK on Ubuntu Linux after having installed the runtime like this:

```
sudo sh -c 'echo "deb [arch=amd64] https://apt-mo.trafficmanager.net/repos/dotnet-release/ xenial main" > /etc/apt/sources.list.d/dotnetdev.list'
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 417A0893
sudo apt-get update
sudo apt-get install dotnet-dev-1.0.0-preview2.1-003177
```

By default these two packages are installed under `/usr/share/dotnet/` (subdirectories `dotnet` and `sdk`, respectively). If you encounter problems related to this ensure that you have the correct versions (especially of the SDK). Useful information related to NET Core Runtime can be obtained with `dotnet --info` and `dotnet --version`. 

Please check these details and read the [FAQ](https://github.com/NTumbleBit/NTumbleBit/wiki/FAQ) before creating a new issue.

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

# 4. Configure & Run

## Notes before you start

- Your wallet is as secure as your configuration files, so apply appropriate permissions.  
- We'll are working on the testnet from here on.  

## The Server

First run the server and it will generate the configuration files for you:
```
cd NTumbleBit.TumblerServer
dotnet run -testnet
```
The server's configuration file can be found in the user's home directory at `.ntumblebitserver/TestNet/server.config`. (`%appdata%\NTumbleBitServer\TestNet\server.config` on Windows)  
  
Sample configuration file:

```
rpc.url=http://localhost:18332/  # assumes Bitcoin Core is on localhost  
rpc.user=bitcoinuser         # use the credentials from your bitcoin.conf
rpc.password=bitcoinuser     # use the credentials from your bitcoin.conf
```

Run the server agian: `dotnet run -testnet`, and keep it running.

## The Client
Run the client, just like you did with the server to generate your configuration files:
```
cd NTumbleBit.CLI
dotnet run -testnet
```
It will prompt you the location of the `client.config` file (normally `~/.ntumblebit/TestNet/client.config`).  
```
# Bitcoin Core
rpc.url=http://localhost:18332/      # assumes Bitcoin Core is on localhost
rpc.user=bitcoinuser                 # use the credentials from your bitcoin.conf
rpc.password=bitcoinuser             # use the credentials from your bitcoin.conf
# Tumbler Server 
tumbler.server=http://localhost:37123 # assumes Tumbler Server is on localhost
# Wallet
outputwallet.extpubkey=              # obtain from wallet (refer to Copay example)
outputwallet.keypath=                # obtain from wallet  (refer to Copay example)
```

The `outputwallet.extpubkey` and `outputwallet.keypath` define the wallet where you will mix out your bitcoins from your Bitcoin Core. Probably every major Bitcoin wallet provides a way to acquire their extpubkey and keypath. Note that you *cannot* use extpubkey from Bitcoin Core because it is hashed.

You can use Copay or HiddenWallet as your output wallet to get the extpubkey, or use RPC interface on another instance of Bitcoin Core.  
While for testing TumbleBit it does not matter which wallet you choose to be your output wallet, to protect your privacy you should choose HiddenWallet, since it's a [full block downloading SPV wallet](https://medium.com/@nopara73/bitcoin-privacy-landscape-in-2017-zero-to-hero-guidelines-and-research-a10d30f1e034), what basically means third parties are not able to link together all your Bitcoin addresses through network analysis.  
Of course you could use a full node, like Bitcoin Core (which is, as stated above not possible) or other full block downloading SPV wallets. At the time of writing there are no other this type of wallet released, but HiddenWallet only in the works, which are Stratis: Breeze wallet and Jonas Schnelli's SPV mode extension to Bitcoin Core.  

### Copay

[Download](https://copay.io/) and install Copay.  
Create a testnet wallet and acquire the extpubkey: [Copay setup for NTumbleBit Tutorial](http://imgur.com/a/V5LNt)  
  
![](http://i.imgur.com/Qlgi9ec.png)

Use the extpubkey in your `client.config` file:
```
outputwallet.extpubkey=tpubDCv6h3AqFXzjQpLnubExzkdyHsngEicFHDsHaGgTMtiSbBXcqN3XuzGPW6hv85R7F8DuQcnJGSXV9knSoG54auiDfzSRsVFvb9QtDBwnukp
outputwallet.keypath=0
```

After running NTumbleBit.Client, after each cycle, your output wallet will receive some coins. It can takes a while depending how much long the cycle is. (On testnet, it will take 24 blocks to get your first coins in the output wallet, followed by one coin every 2 blocks.)

![](https://aois.blob.core.windows.net/public/NTumbleBit/8.png)

### HiddenWallet

Note that until [issue #41](https://github.com/NTumbleBit/NTumbleBit/issues/41) is resolved, HiddenWallet and NTumbleBit cannot use the same version of NET Core, which means you can use another approach for time being (such as run HiddenWallet on another system or use another wallet). Advanced users may also try the [standalone](https://docs.microsoft.com/en-us/dotnet/articles/core/deploying/index#portable-applications) approach.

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

Copypaste the extpubkey to `outputwallet.extpubkey=` in NTumbleBit's `client.config`.  

And for the path specify simply `3`, what is the path of the non hardened keys in HiddenWallet, what NTumbleBit's CLI requires:  
`outputwallet.keypath=3`  

Miscellaneous:  

`dotnet run receive`  
`dotnet run show-balances`  
`dotnet run send btc=0.1 address=mmSpEv8onq4oPMd5fb7Z6wLf49a4Ss7UPL`  
`dotnet run send btc=all address=mmSpEv8onq4oPMd5fb7Z6wLf49a4Ss7UPL`  

#### Bitcoin Core wallet over RPC

If you want to use another Bitcoin Core as output wallet, you need to configure additional RPC settings in your `client.config`:

```
outputwallet.rpc.url=...        # Bitcoin Core instance running on a secure host
# Then one method of authentication, either user/password or cookie file:
outputwallet.rpc.user=...
outputwallet.rpc.password=...
outputwallet.rpc.cookiefile=...
```

Note that RPC calls to and from Bitcoin Core are not encrypted. You can separately encrypt the link between Client and Bitcoin Core Wallet by using OpenVPN or creating an SSH tunnel.

### Run The Client

Then run the client again:

```
cd NTumbleBit.CLI
dotnet run -testnet
```

The client connects to your running bitcoin core and send funds from it (through the TumblerServer) into your output wallet, that you defined in the `client.config` file.

# WARNING  

Do NOT lose connection during the process or you may lose money. You can see if money is still being tumbled by checking Bitcoin Core's watch only addresses.  

Once the process is over, there should be no money on watch only addresses.  

By pressing `Enter` you can stop the NTumbleBit.CLI process and running it again with `dotnet run -testnet -onlymonitor` command it will tell the CLI not to start Tumbling more coins, but finish those that are in process.