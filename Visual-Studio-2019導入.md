Visual Studio 2019を入れてエディタからプロジェクト生成を試みる。

An error occurred while trying to generate project files.

Running C:/Program Files/Epic Games/UE_4.24/Engine/Binaries/DotNET/UnrealBuildTool.exe  -projectfiles -project="D:/github/UE4Private/TestUProperty/TestUProperty.uproject" -game -rocket -progress
Discovering modules, targets and source code for project...
ERROR: Could not find NetFxSDK install dir; this will prevent SwarmInterface from installing.  Install a version of .NET Framework SDK at 4.6.0 or higher.

Visual Studio インストーラーから見ると、.NET Framework 4 - 4.6 개발 도구は入っている。他のオプションは以下。
- .NET Framework 4.6.1 개발 도구
- .NET Framework 4.6.2 개발 도구
- .NET Framework 4.7 개발 도구
- .NET Framework 4.7.1 개발 도구
- .NET Framework 4.8 개발 도구
4.6.1, 4.6.2をインストールしてみると、生成に成功した。



