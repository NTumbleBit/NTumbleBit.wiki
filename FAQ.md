### I have an error when running dotnet restore:`warning : Unable to find a project to restore!` what should I do ?

Microsoft made breaking changes for .NET Core SDK. If you followed instructions on microsoft website about how to install .NET Core, you probably downloaded a newer version. In order to download the SDK NTumbleBit support, follow the instructions:

On Linux or Mac, if you get the error `warning : Unable to find a project to restore!` please run:
```
apt-get install dotnet-dev-1.0.0-preview2.1-003177
```

On Windows, if you have the same error, please install:
```
https://go.microsoft.com/fwlink/?LinkID=835014
```