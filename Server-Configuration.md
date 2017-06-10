# Server Configuration

The server can be configured via the command line or via the configuration file.

##  Command line

**-testnet**: runs the server on testnet if specified

 Default: ?

 Example : 

```
dotnet run -testnet 
```

**-port**: port on which the server will listen 

 Default : 37123

 Example : 
```
dotnet run -port=37125
```

**-listen**: address on which the server will listen

 Default : 0.0.0.0 (bind all interfaces)

 Example : 

```
dotnet run -listen=0.0.0.0
# or 
dotnet run -listen=localhost
```

**-conf**: configuration file name. This MUST be used in combination with **-datadir**.

 Default : server.conf

 Example : 

```
dotnet run -conf=MyServer.conf -datadir=/home/tumble/.mydatadir/
```

**-datadir**: nTumbleBit data directory. This MUST be used in combination with **-conf**.

 Default : server.conf

 Example : 

```
dotnet run -conf=MyServer.conf -datadir=/home/tumble/.mydatadir/
```


# Configuration File

By default you will be prompted to provide it you when you run the server for the first time if not overridden by **-conf** and **-datadir** this file will be used.

By default it should look like this (remember to change the port if running on Bitcoin Mainnet (8332) or Testnet (18332)) : 

```
#rpc.url=http://localhost:18332/
#rpc.user=bitcoinuser
#rpc.password=bitcoinpassword
#rpc.cookiefile=yourbitcoinfolder/.cookie
```

The sharp symbol (**#**) at the beginning of a line denotes a comment. You need to remove it from each line you want to change and restart nTumbleBit in order for settings to take effect.

### RPC-BITCOIN : 

Configuration to connect to the RPC server interface of Bitcoin Core wallet used for the server.

As every Bitcoin configuration varies (and it should!) "Default" settings are only a suggestion that are written automatically in the configuration file. They must be configured manually and the server won't run if not.

**rpc.url=**: Bitcoin Core RPC server URL

 Default : http://localhost:18332/ on testnet or http://localhost:8332/ on mainnet

 Example :

```
rpc.url=http://localhost:18332/
```

**rpc.user=**: RPC user for authentication against Bitcoin Core RPC server

 Default : bitcoinuser

 Example : 

```
rpc.user=bitcoinUS3R
```

**rpc.password=**: password for RPC server authentication

 Default : bitcoinuser

 Example : 

```
rpc.password=bitcoinp@ssw0rd
```

**rpc.cookiefile=**: path to RPC cookie file for authentication (this option is available newer Bitcoin Core releases) :

 Default : yourbitcoinfolder/.cookie

 Example : 

```
rpc.cookiefile=yourbitcoinfolder/.cookie
```

### Networking : 

**port**: port on which the server will listen

 Default : 37123

 Example : 

```
port=37125
```

**listen**: address on which the server will listen

Default : 0.0.0.0

Example : 

```
listen=0.0.0.0 # bind to all interfaces
# or
listen=localhost # bind only to 127.0.0.1
```