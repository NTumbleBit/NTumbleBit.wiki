## Running tests

You can run the tests with:
```
dotnet restore
cd NTumbleBit.Tests
dotnet test
```
The first time you run the tests, it might take several minutes (5 to 10 minutes) to run. The reason is that bitcoin core is downloaded during the first run.
If you have Visual Studio 2015, you will see the tests in the test explorer.

## Developing on Linux or Mac

We recommend that you use [Visual Studio Code](https://code.visualstudio.com/), which is free IDE supporting C# development and testing.

## Developing on Windows

We recommend that you use [Visual Studio 2015 Update 3 (free)](https://www.visualstudio.com/vs/community/) for building and running the tests.
You can of course use Visual use command line or [Visual Studio Code](https://code.visualstudio.com/) as well.
