# Epic Games Launcherのエンジンを使う場合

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

# GitHubから取った UE4.25.0-preview-2の場合

次のようなエラーが出てビルドできない。

Severity	Code	Description	Project	File	Line	Suppression State
Error	C4800	Implicit conversion from 'ADODB::_Connection *const ' to bool. Possible information loss	UE4	C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\14.25.28610\INCLUDE\comip.h	311	
Error	C4800	Implicit conversion from 'ADODB::_Recordset *const ' to bool. Possible information loss	UE4	C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\14.25.28610\INCLUDE\comip.h	311	

検索すると以下がヒット。

https://forums.unrealengine.com/development-discussion/engine-source-github/1602477-c4800-implicit-conversion-from-t-to-bool-compile-error-when-using-vs2019

Arguments.Add("/wd4800");を追加すると通るらしい。

読み進めていると、しばしば同様のエラーは発生しているらしい。
エンジン内部で、C4800が発生しているものは本家で修正されている。

しかし、スレッドでエラーになっているのがエピックさんのコードであり、今回エラーになっているのが「MSVC\14.25.28610\INCLUDE\comip.h」であるという点が異なる。
もしかすると、エピックさんはVS2017で開発しているのかもしれない。