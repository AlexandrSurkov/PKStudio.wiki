PKStudio have many references to [.Net Micro Framework Interpreter](https://github.com/NETMF/netmf-interpreter).
So before you open PKStudio solution and start build process you need to do some steps.

Please, read ALL of these staps before you start to do them.

1. Install Visual Studio 2015 (Community, Pro or Ultimate edition)
2. Get PKStudio [source code](https://github.com/AlexandrSurkov/PKStudio) to your local machine with any way.
3. Get .Net Micro Framework Interpreter [repository](https://github.com/NETMF/netmf-interpreter).For example by [this](https://github.com/NETMF/netmf-interpreter/wiki/Getting%20Started) way.
4. **IMPORTANT:** Netmf-interpreter repo folder and PKStudio repo folder must located in the same parent folder! For example, you have folder _D:\repos_, so netmf-interpreter repo will be located in _D:\repos\netmf-interpreter_ folder and PKStudio will be located in _D:\repos\PKStudio_ folder
5. Download the [binary tools](http://netmf.github.io/downloads/build-tools.zip) zip file.The zip contains binaries necessary to build Netmf-interpreter.
6. Unzip the contents of the tools zip to the **parent** folder of the repository. For same examlpe, _bin_ and _tools_ folder will be located at _D:\repos\_ folder (_D:\repos\bin_ and _D:\repos\tools_)

Next you need to build part of .Net Micro Framework Interpreter repository to get some necessary files.

1. Open a command prompt and navigate to .Net Micro Framework Interpreter folder (for example _cd /d D:\WORKDIR\GitHub\netmf-interpreter_)
2. Set environment variables by executing command _setenv_vs.cmd_
3. Navigate to .Net Micro Framework Interpreter _Framework\Tools_ (for example _cd /d D:\WORKDIR\GitHub\netmf-interpreter\Framework\Tools_)
4. Start building by executing command _msbuild BuildTasks.sln /p:flavor=debug_

If you do all correct you will find _Microsoft.SPOT.Tasks.Internal.dll_ in _BuildOutput\public\Debug\Server\dll_ folder.

Now you can start Visual Studio 2015 in the same environment variables by call devenv.exe in the same command prompt.
For example call _"C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\devenv.exe"_ with quotes.

When Visual Studio will be started with right environment variables you will able to open PKStudio.sln and build and run it!