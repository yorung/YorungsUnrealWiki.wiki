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


# GitHubから取った UE4.24.3の場合

大量のエラーが出て手がつけられない。
https://forums.unrealengine.com/development-discussion/engine-source-github/1661925-trying-to-build-4-22-from-in-visual-studio-2019-but-getting-an-error-on-build
UE4.22はVS2017でビルドされているらしい。

エラーの内容は以下の通り（ただし、Win32にしてた）

Severity	Code	Description	Project	File	Line	Suppression State
Error		Unable to instantiate module 'HLSLCC': Attempt to build against HLSLCC on unsupported platform Win32	UnrealFrontend	C:\Sandbox\UnrealEngine\Engine\Intermediate\ProjectFiles\UnrealBuildTool	1	
Error	MSB3075	The command "..\..\Build\BatchFiles\Build.bat UnrealFrontend Win32 Debug -WaitMutex -FromMsBuild" exited with code 5. Please verify that you have sufficient rights to run this command.	UnrealFrontend	C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\MSBuild\Microsoft\VC\v160\Microsoft.MakeFile.Targets	44	
Error	C4800	Implicit conversion from 'EnvDTE::Thread *const ' to bool. Possible information loss	LiveCodingConsole	C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\14.25.28610\INCLUDE\comip.h	311	
Error	C4800	Implicit conversion from 'EnvDTE::Threads *const ' to bool. Possible information loss	LiveCodingConsole	C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\14.25.28610\INCLUDE\comip.h	311	
Error	C4800	Implicit conversion from 'EnvDTE::Program *const ' to bool. Possible information loss	LiveCodingConsole	C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\14.25.28610\INCLUDE\comip.h	311	
Error	C4800	Implicit conversion from 'EnvDTE::Process *const ' to bool. Possible information loss	LiveCodingConsole	C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\14.25.28610\INCLUDE\comip.h	311	
Error	C4800	Implicit conversion from 'EnvDTE::Processes *const ' to bool. Possible information loss	LiveCodingConsole	C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\14.25.28610\INCLUDE\comip.h	311	
Error	C4800	Implicit conversion from 'EnvDTE::_DTE *const ' to bool. Possible information loss	LiveCodingConsole	C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\14.25.28610\INCLUDE\comip.h	311	
Error	C4800	Implicit conversion from 'EnvDTE::Debugger *const ' to bool. Possible information loss	LiveCodingConsole	C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\14.25.28610\INCLUDE\comip.h	311	
Error	MSB3075	The command "..\..\Build\BatchFiles\Build.bat LiveCodingConsole Win32 Debug -WaitMutex -FromMsBuild" exited with code 5. Please verify that you have sufficient rights to run this command.	LiveCodingConsole	C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\MSBuild\Microsoft\VC\v160\Microsoft.MakeFile.Targets	44	
Error		Unable to instantiate module 'HLSLCC': Attempt to build against HLSLCC on unsupported platform Win32	UnrealFileServer	C:\Sandbox\UnrealEngine\Engine\Intermediate\ProjectFiles\UnrealBuildTool	1	
Error	MSB3075	The command "..\..\Build\BatchFiles\Build.bat UnrealFileServer Win32 Debug -WaitMutex -FromMsBuild" exited with code 5. Please verify that you have sufficient rights to run this command.	UnrealFileServer	C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\MSBuild\Microsoft\VC\v160\Microsoft.MakeFile.Targets	44	
Error	C2993	'Lightmass::FRangeChecklessHeapAllocator': illegal type for non-type template parameter 'TargetBytesPerChunk'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1096	
Error	C2993	'Lightmass::FRangeChecklessHeapAllocator': illegal type for non-type template parameter 'TargetBytesPerChunk'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1099	
Error	C2993	'Lightmass::FRangeChecklessHeapAllocator': illegal type for non-type template parameter 'TargetBytesPerChunk'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1413	
Error	C2993	'Lightmass::FRangeChecklessHeapAllocator': illegal type for non-type template parameter 'TargetBytesPerChunk'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1417	
Error	C2993	'Lightmass::FRangeChecklessHeapAllocator': illegal type for non-type template parameter 'TargetBytesPerChunk'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1096	
Error	C2993	'Lightmass::FRangeChecklessHeapAllocator': illegal type for non-type template parameter 'TargetBytesPerChunk'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1099	
Error	C2993	'Lightmass::FRangeChecklessHeapAllocator': illegal type for non-type template parameter 'TargetBytesPerChunk'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1413	
Error	C2993	'Lightmass::FRangeChecklessHeapAllocator': illegal type for non-type template parameter 'TargetBytesPerChunk'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1417	
Error	C2143	syntax error: missing ';' before '<'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1096	
Error	C4430	missing type specifier - int assumed. Note: C++ does not support default-int	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1096	
Error	C2238	unexpected token(s) preceding ';'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1096	
Error	C2143	syntax error: missing ';' before '<'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1099	
Error	C4430	missing type specifier - int assumed. Note: C++ does not support default-int	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1099	
Error	C2238	unexpected token(s) preceding ';'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1099	
Error	C4430	missing type specifier - int assumed. Note: C++ does not support default-int	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1413	
Error	C2143	syntax error: missing ';' before '<'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1413	
Error	C2238	unexpected token(s) preceding ';'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1413	
Error	C4430	missing type specifier - int assumed. Note: C++ does not support default-int	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1417	
Error	C2143	syntax error: missing ';' before '<'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1417	
Error	C2086	'const int Lightmass::TkDOPCollisionCheck<COLL_DATA_PROVIDER,KDOP_IDX_TYPE>::TChunkedArray': redefinition	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1417	
Error	C2238	unexpected token(s) preceding ';'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1417	
Error	C2993	'Lightmass::FRangeChecklessHeapAllocator': illegal type for non-type template parameter 'TargetBytesPerChunk'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1096	
Error	C2993	'Lightmass::FRangeChecklessHeapAllocator': illegal type for non-type template parameter 'TargetBytesPerChunk'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1099	
Error	C2039	'Nodes': is not a member of 'Lightmass::TkDOPTree<const Lightmass::FStaticLightingAggregateMeshDataProvider,uint32>'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\Lighting\Collision.cpp	253	
Error	C2039	'SOATriangles': is not a member of 'Lightmass::TkDOPTree<const Lightmass::FStaticLightingAggregateMeshDataProvider,uint32>'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\Lighting\Collision.cpp	254	
Error	C2789	'kDOPTreeBytes': an object of const-qualified type must be initialized	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\Lighting\Collision.cpp	253	
Error	C2039	'Nodes': is not a member of 'Lightmass::TkDOPTree<const Lightmass::FStaticLightingAggregateMeshDataProvider,uint32>'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\Lighting\Collision.cpp	262	
Error	C2039	'SOATriangles': is not a member of 'Lightmass::TkDOPTree<const Lightmass::FStaticLightingAggregateMeshDataProvider,uint32>'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\Lighting\Collision.cpp	263	
Error	C2993	'Lightmass::FRangeChecklessHeapAllocator': illegal type for non-type template parameter 'TargetBytesPerChunk'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1413	
Error	C2993	'Lightmass::FRangeChecklessHeapAllocator': illegal type for non-type template parameter 'TargetBytesPerChunk'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\LightmassCore\Math\LMkDOP.h	1417	
Error	C2039	'Nodes': is not a member of 'Lightmass::TkDOPTree<const Lightmass::FStaticLightingAggregateMeshDataProvider,uint32>'	UnrealLightmass	C:\Sandbox\UnrealEngine\Engine\Source\Programs\UnrealLightmass\Private\Lighting\Collision.cpp	445	
Error	MSB3075	The command "..\..\Build\BatchFiles\Build.bat UnrealLightmass Win32 Debug -WaitMutex -FromMsBuild" exited with code 5. Please verify that you have sufficient rights to run this command.	UnrealLightmass	C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\MSBuild\Microsoft\VC\v160\Microsoft.MakeFile.Targets	44	


