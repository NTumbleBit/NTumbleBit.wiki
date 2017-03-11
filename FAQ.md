### `dotnet restore` fails with `warning : Unable to find a project to restore!`

Microsoft made breaking changes for .NET Core SDK. If you followed instructions on microsoft website about how to install .NET Core, you probably downloaded a newer version. In order to download the SDK NTumbleBit support, follow the instructions:

On Linux or Mac, if you get the error `warning : Unable to find a project to restore!` please run:
```
apt-get install dotnet-dev-1.0.0-preview2.1-003177
```

For other systems please install the necessary [SDK Binaries](https://github.com/dotnet/core/blob/master/release-notes/download-archives/1.1-preview2.1-download.md).

### `dotnet run` fails with `The specified framework 'Microsoft.NETCore.App', version '1.1.1' was not found`

NTumbleBit is using version 1.1.1 of .NET Core,
On Linux or Mac, if you get the error `The specified framework 'Microsoft.NETCore.App', version '1.1.1` please run:
```
apt-get install sudo apt-get install dotnet-dev-1.0.1
```
Note: 1.0.1 install runtime 1.1.1. Yes this is fucked up.

For other systems please install the necessary [Runtime Binaries](https://github.com/dotnet/core/blob/1.1.1/release-notes/download-archives/1.1.1-download.md).