Check the [README page](https://github.com/NTumbleBit/NTumbleBit/blob/master/README.md).
NTumbleBit depends only on Bitcoin Core, and work in pruned mode.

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
cd NTumbleBit.Server
dotnet run [-testnet] [-onlymonitor]
```

Then follow the instructions (it will requires you to maybe edit a configuration file)

**Warning!** Be careful to NOT loose connection during the process, you may loose money. You can see if money is still being tumbled by checking BitcoinD watch only addresses. If the process is over, there should be no money in watch only addresses. You can decide to stop tumbling further funds while still processing what is currently tumbled by running with the -onlymonitor option.