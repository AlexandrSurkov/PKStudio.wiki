Anyone who has tried to find out what's inside the [.Net Micro Framework](http://netmf.github.io/netmf-interpreter/) knows that it is not for the faint of heart. Interesting and perspective technology have a variety of complex content relationships. We have tackled that problem by analyzing the the .Net Micro Framework interpreter [repository](https://github.com/NETMF/netmf-interpreter) and building an IDE for it. Components of the .Net Micro Framework interpreter are displayed in a tree structure and you can then build the solutions as an aggregate of aggregate of these components.

Below you can see both the solution explorer and the feature explorer:
![](https://habrastorage.org/files/5b4/1b8/da0/5b41b8da0fcb47d7aacbc832ff2b1416.png)

Inside that structure, you have access to the source files for editing, you can compile the projects, track down compile errors, etc:
![](https://habrastorage.org/files/a61/ffa/bf6/a61ffabf6d144d8a9f0934c3d27e5b01.png)

Here you can see the references in a graph so that you know what components are required to support specific functionality. Below, you can see the both the managed and native dependencies of Tinycore and you can see that there is a dependency on the Battery and Charger API that you might not have guessed. You can now stub that out if your application does not need it. Another thing that you can see in this view is the dependency on the battery measurement feature for which you may have several drivers. PKStudio gives you an easy way to associate the right driver for this implementation and package it all up in an image.
![](https://habrastorage.org/files/9ee/978/8ee/9ee9788ee70b49aabc6b4fb5ddcc5bf1.png)

PK Studio can generate make files that are compatible with µVision, the IDE for the Keil MDK tool chain.  Currently the make files support the 3.80a version of the MDK. PK Studio will generate one project for each of the native images of a Micro Framework solution, eg. TinyCLR, TinyBooter, NativeSample,… Below you can see the µVision IDE loading the make files for the TinyCLR project generated with PKStudio:
![](https://habrastorage.org/files/7d0/2ec/605/7d02ec6058aa4c80a88729e34130ed5a.png)

There is also the Component Analysis that is an analog of the Visual Studio Code Analyzer.  It checks the references, GUIDs, names, and other parts of the components:
![](https://habrastorage.org/files/1e4/82a/b88/1e482ab88ba74f58b5a726e6a0d2d5e7.png)

Finally, there are additional feature coming for the RTM release.  These include an interface to manage you project:
![](https://habrastorage.org/files/be4/8fe/469/be48fe46911d4be0a62f110e9f4e8710.png)