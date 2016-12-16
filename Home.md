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

When the client connects to a Tumbler for the first time it static information about it: RSA keys, tumbling internal settings, the tumbling fees, the payment denomination, the definition of a cycle. All users share those same settings. (Class ClassicTumblerParameters)

One user should make one payment per cycle, to maximize his privacy, whose amount is fixed by the tumbler parameters (next called Denomination).
One payment in tumbler mode sends money from one address of the user to another, unlinked address owned by him. (called "client cashout address")

This is done by creating two time locked escrow. (User Source => Tumbler and Tumbler => User Destination)
TumbleBit, through crypto magic detailed in the white paper, allows the user to hide where the money goes.
As far as the tumbler is concerned, "User source" is called Alice, and "User Destination" is called Bob.

In the following part, I will refer to the User as Alice and Bob for making a difference between the "Sender" and "Receiver" part of the tumbling.

In order to prevent the Tumbler to guess which Alice maps to which Bob by timing when the escrows are created, all users of the tumbler will create their escrows, pay and cashout at the same time period.
Making a payment through the tumbler will thus take a fixed number of blocks, we call that a *cycle*. Each synchronized actions during a cycle are called *phases*.

A cycle is divided into several phases:

![](https://aois.blob.core.windows.net/public/NTumbleBit/Phases.png)

1. *At registration phase*, Bob registers for the cycle and get an unsigned voucher, which, later signed will serve him later as a proof of escrow,
2. *At client channel establishment phase*, Alice creates an time locked escrow with the tumbler of amount Denomination + TumblingFee, blind the voucher received in the Registration phase, and ask to Tumbler to sign the voucher.
3. *At tumbler channel establishment phase*, Bob unblinds the signed voucher and give it to the tumbler, the tumbler now knows that some Alice made a corresponding escrow. Tumbler can now create a time locked escrow of amount Denomination, with the Bob. Bob ask the tumbler a puzzle to solve against the bitcoin escrowed by the tumbler, as explained in the tumblebit white paper.

This voucher protocol makes sure that a user has to escrow bitcoins first in order to ask the Tumbler to locks his coin in an escrow. Now the escrow is done.

4. *At payment phase*, Alice sends money to the tumbler through the puzzle solver protocol. Simultaneously, the tumbler cashout by claiming the escrowed coin of Alice. (This transaction is called "Tumbler Cashout")
5. *At the client cashout phase*, Bob, armed with the solved puzzle can cashout the coins escrowed by the tumbler with the "Client cashout" transaction.

Several of such cycle are overlapped and running concurrently.

![](https://aois.blob.core.windows.net/public/NTumbleBit/OverlappedPhases.png)

Let's dive in the Payment phase: at one point, Alice is convinced that if she knows the preimage of some hash, then she will be able to solve a puzzle that Bob can use to unlock his coins. She can thus create a transaction, signed by her, spending the coins in her escrow to an output which can be spend in exchange of the pre-image. We call this transaction the "offer transaction".
The Tumbler, knowing the pre-image Alice wants, can create a "fullfill transaction" which reveal the preimages in the scriptSig, and sends to an output of his choice.

This is a sort of [Zero Knowledge Contingent Payment](https://bitcoincore.org/en/2016/02/26/zero-knowledge-contingent-payments-announcement/), if the Tumbler cashout, he need to reveal a secret he owns at the same time. (in this case, the preimage Alice wants)

You can see such fullfillment transaction [here](http://n.bitcoin.ninja/checktx?txid=3887c2c3b57a14edb9d2164de5ac46b59b72e040a3a721460642aec3b0b3b105).

Here is a summary of all transactions involved for Alice => Tumbler:

![](https://aois.blob.core.windows.net/public/NTumbleBit/AliceTumbler.png)

On the other hand, Tumbler => Bob channel is easier as it does not involved the exchange of a secret through a payment:

![](https://aois.blob.core.windows.net/public/NTumbleBit/TumblerBob.png)

## Integration to Bitcoin Core

NTumbleBit server and client uses Bitcoin Core wallet feature for both: Monitoring escrow, and offer transactions (watch-only), and as a wallet.
The client will drain the coins from the wallet, one cycle at a time to a Extended Public Key that you can get through your favorite mobile wallet.
You can follow and debug what is happening with labels to receive addresses.

![](https://aois.blob.core.windows.net/public/NTumbleBit/BitcoinD.png)

## Risks

TODO: Explain why it is dangerous to disconnect on the middle of a tumbler cycle, and how segwit would solve the issue.