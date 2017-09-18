NTumbleBit server and client uses Bitcoin Core wallet feature for: Monitoring transactions (watch-only), and as a wallet.
The client will drain the coins from the bitcoin core wallet, one cycle at a time to an output wallet.

The output wallet can be a [hdpubkey given by your mobile or hardware wallet](https://github.com/NTumbleBit/NTumbleBit/wiki/How-to-Run#the-client) or another [bitcoin wallet](https://github.com/NTumbleBit/NTumbleBit/wiki/How-to-Run#bitcoin-core-wallet-over-rpc).