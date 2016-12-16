# Welcome to the NTumbleBit wiki!

TumbleBit is [An Untrusted Bitcoin-Compatible Anonymous Payment Hub](https://eprint.iacr.org/2016/575.pdf), which can work in two different modes:

* Tumbler mode
* Payment hub mode

The tumbler mode help users to send money from one address to another address and break the link between both, with even the tumbler non capable of guessing it. Also the Tumbler has no way to cheat and steal money from its users. The tremendously increase fungibility of Bitcoin.

NTumbleBit is a C# implementation and contains for now a working (not production ready) implementation of the Tumbler mode.

##Requirements
This implementation is compatible with .NETCore 1.1 (as of today counter intuitively named dotnet-dev-1.0.0-preview2.1-003177) and works on [Windows](https://www.microsoft.com/net/core#windowsvs2015), [Linux](https://www.microsoft.com/net/core#linuxredhat), [Mac](https://www.microsoft.com/net/core#macos) or [Docker](https://www.microsoft.com/net/core#dockercmd).

You need to install dotnet core on your system as instructed on [.NET Core installation guide](https://www.microsoft.com/net/core).

You will also need a synchronized Bitcoin Full node (pruned nodes also work), with the RPC server running.
