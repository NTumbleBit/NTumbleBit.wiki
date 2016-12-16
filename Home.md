# Welcome to the NTumbleBit wiki!

TumbleBit is [An Untrusted Bitcoin-Compatible Anonymous Payment Hub](https://eprint.iacr.org/2016/575.pdf), which can work in two different modes:

* Tumbler mode
* Payment hub mode

The tumbler mode help users to send money from one address to another address and break the link between both, with even the tumbler non capable of guessing it. Also the Tumbler has no way to cheat and steal money from its users. The tremendously increase fungibility of Bitcoin.

NTumbleBit is a C# implementation and contains for now a working (not production ready) implementation of the Tumbler mode.

## How to run

Check the [README page](https://github.com/NTumbleBit/NTumbleBit/blob/master/README.md).
NTumbleBit depends only on Bitcoin Core, and work in pruned mode.

For the server:
```
git clone https://github.com/NTumbleBit
cd NTumbleBit
dotnet restore
cd NTumbleBit.Server
dotnet run [-testnet]
```

The client will connect to your bitcoind instance and send funds in it through the tumbler into a Extended Public Key of your choice. (All major wallet allows you to get the extended public key they are using)

For the client:
```
git clone https://github.com/NTumbleBit
cd NTumbleBit
dotnet restore
cd NTumbleBit.Server
dotnet run [-testnet] [-onlymonitor]
```

Then follow the instructions (it will requires you to maybe edit a configuration file)

**Warning!** Be careful to NOT loose connection during the process, you may loose money. You can see if money is still being tumbled by checking BitcoinD watch only addresses. If the process is over, there should be no money in watch only addresses. You can decide to stop tumbling further funds while still processing what is currently tumbled by running with the -onlymonitor option.

## Under the hood (Tumbler mode)

When the client connects to a Tumbler for the first time it static information about it: RSA keys, tumbling internal settings, and more importantly, the definition of a cycle. All users share those same settings. (Class ClassicTumblerParameters)

One user should make one payment per cycle, to maximize his privacy, whose amount is fixed by the tumbler parameters.
One payment in tumbler mode sends money from one address of the user to another, unlinked address owned by him. (called "client cashout address")

This is done by creating two time locked escrow. (User Source => Tumbler and Tumbler => User Destination)
TumbleBit, through crypto magic detailed in the white paper, allows the user to hide where the money goes.
As far as the tumbler is concerned, "User source" is called Alice, and "User Destination" is called Bob.

In the following part, I will refer to the User as Alice and Bob for making a difference between the "Sender" and "Receiver" part of the tumbling.

In order to prevent the Tumbler to guess which Alice maps to which Bob by timing when the escrows are created, all users of the tumbler will create their escrows, pay and cashout at the same time period.
Making a payment through the tumbler will thus take a fixed number of blocks, we call that a *cycle*. Each synchronized actions during a cycle are called *phases*.

A cycle is divided into several phases:
[Phases]

1. First the the client registers for the cycle and get a voucher, which, later signed will serve him later as a proof of escrow,
2. The client creates an time locked escrow with the tumbler notice that the timeout at the end of the cycle.
3. The tumbler creates a time locked escrow, with the user, which will be used for sending money back to the output destination.

