### `dotnet restore` fails with `warning : Unable to find a project to restore!`

Microsoft made breaking changes for .NET Core SDK. If you followed instructions on microsoft website about how to install .NET Core, you probably downloaded a newer version. In order to download the SDK NTumbleBit support, follow the instructions:

On Linux, if you get the error `warning : Unable to find a project to restore!` please run:
```
sudo apt-get install dotnet-dev-1.0.0-preview2.1-003177
```

For other systems please install the necessary [SDK Binaries](https://github.com/dotnet/core/blob/master/release-notes/download-archives/1.1-preview2.1-download.md).

### `dotnet run` fails with `The specified framework 'Microsoft.NETCore.App', version '1.1.1' was not found`

NTumbleBit is using version 1.1.1 of .NET Core,
On Linux, if you get the error `The specified framework 'Microsoft.NETCore.App', version '1.1.1` please run:
```
sudo apt-get install dotnet-dev-1.0.1
```
Note: dotnet-dev-1.0.1 installs the runtime 1.1.1.

For other systems please install the necessary [Runtime Binaries](https://github.com/dotnet/core/blob/1.1.1/release-notes/download-archives/1.1.1-download.md).

### Periodic failure exception appears `System.IO.IOException: The read operation failed`:

If you have exception as the following happening:
```
System.IO.IOException: The read operation failed, see inner exception. ---> System.ObjectDisposedException: Cannot access a closed Stream.
         at System.IO.__Error.StreamIsClosed()
         at System.IO.MemoryStream.Read(Byte[] buffer, Int32 offset, Int32 count)
         at System.IO.MemoryStream.ReadAsync(Byte[] buffer, Int32 offset, Int32 count, CancellationToken cancellationToken)
      --- End of stack trace from previous location where exception was thrown ---
         at System.Runtime.ExceptionServices.ExceptionDispatchInfo.Throw()
         at System.Runtime.CompilerServices.TaskAwaiter.HandleNonSuccessAndDebuggerNotification(Task task)
         at System.Runtime.CompilerServices.TaskAwaiter`1.GetResult()
         at System.Net.Http.CurlHandler.MultiAgent.TransferDataFromRequestStream(IntPtr buffer, Int32 length, EasyRequest easy)
         at System.Net.Http.CurlHandler.MultiAgent.CurlSendCallback(IntPtr buffer, UInt64 size, UInt64 nitems, IntPtr context)
```
This exception seems to come from a bug in .NET Core when the system is running out of RAM on Linux. ([See issue](https://github.com/dotnet/corefx/issues/17010))
Please free some resources, and run again.