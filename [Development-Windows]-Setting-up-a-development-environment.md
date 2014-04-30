## A long story short
Unfortunately, Python 2.7 extensions on Windows needs to be compiled with Visual Studio 2008. This is due to the fact that compiled extensions link against a specific C++ redistributable. [According to advise that I have read](http://stackoverflow.com/questions/15311492/linking-libs-compiled-against-msvcrt-dll-into-a-visual-studio-10-c-app), linking against different redistributables in the same application can cause instabilities. Therefore, since Python 2.7 is compiled with Visual Studio 2008, our extensions must be compiled against it as well. It's also worth noting that we are assuming the use of the Anaconda/Miniconda Python distributions as they ship with the appropriate Windows C++ redistributable packages. 

Therefore, in order to develop on Windows, we have to jump through some painful hoops...

## Installing Anaconda
Download [Miniconda](http://conda.pydata.org/miniconda.html) for your system. Make sure to choose the correct 32-bit or 64-bit version as required by your system.

## Installing Visual Studio 2008
Download and install [Visual Studio 2008 Express](http://go.microsoft.com/?linkid=7729279). It is not necessary to install either silverlight or SQL server and these options can be safely unchecked.

## 32 vs 64 bit
Unfortunately, preparing a 64-bit environment is non-trivial. We need to download and install version of the Windows SDK in order to give Visual Studio access to a 64-bit compiler. It is important that the following instructions are completed in order!

  1. Download and install the [Windows SDK](http://www.microsoft.com/en-ca/download/details.aspx?id=3138) which installs the 64-bit compiler. It's important to use that exact file.
    - The options to choose are given below ![Win SDK options](winsdk_options.png)
  2. After installing the Windows SDK, go to ``Programs And Features``
    - `Repair` or `Change->Repair` it (unbelievable, but you actually have to do this)
    - Restart your computer
  3. Run the ``Windows SDK Configuration Tool`` and choose ``7.0``
  4. Install [this patch](http://www.cppblog.com/Files/xcpp/VCE64BIT_WIN7SDK.zip) and run the appropriate batch file for your system version (32 or 64)
    - Run the command from a prompt so that you can see the output -> A number of registry entries will be edited
    - Two file copies will happen and both should be successful (both should report ``1 File(s) Sucessfully Copied``) ![Output of successful patching](successful_patch.png)
    - In the event the files do not copy, manually copy them as described in the copy command
  5. Copy the following file  
       ``C:\Program Files (x86)\Microsoft Visual Studio 9.0\VC\bin\vcvars64.bat``  
     to  
       ``C:\Program Files (x86)\Microsoft Visual Studio 9.0\VC\bin\amd64\vcvarsamd64.bat``

Now, in theory, you can build Python extensions on a 64-bit machine.