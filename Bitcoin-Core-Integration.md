NTumbleBit server and client uses Bitcoin Core wallet feature for both: Monitoring escrow, and offer transactions (watch-only), and as a wallet.
The client will drain the coins from the wallet, one cycle at a time to a Extended Public Key that you can get through your favorite mobile wallet.
You can follow and debug what is happening with labels to receive addresses.

You need to run bitcoind with RPC server. (bitcoind -server, or server=1 in bitcoin.conf)

![](https://aois.blob.core.windows.net/public/NTumbleBit/BitcoinD.png)