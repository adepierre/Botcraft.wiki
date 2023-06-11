# Detailed from source installation guide

This page is a detailed compilation guide for Windows. If you just want to try the library, there is a [precompiled](https://github.com/adepierre/Botcraft/releases/tag/latest) version available.

If you're on Linux, I assume you know enough to compile this lib. Otherwise feel free to open an issue detailing what you need to know.

If you're on Mac, good luck, I've no idea how it works.

TL;DR: install Git, install CMake, install MSVC C++ compiler, download the source code, compile

Some of the screens below will be in french, but it shouldn't be too different in other languages.

## Install Git

Go on the [git website](https://git-scm.com/download/win) to download the installer.

![image](https://user-images.githubusercontent.com/24371370/175785307-03f958f0-359c-49c3-a500-2369249f9add.png)

Launch the installer and go through the installation process. You can keep most of the default options if you don't know what it means. Make sure to add the ``Git Bash Here`` to Windows Explorer and to use the "recommended" option for the PATH though, as we want cmake to be able to find git.

![image](https://user-images.githubusercontent.com/24371370/175787895-d47429d6-2c0e-4fb2-81ee-32bac873e2b8.png)

![image](https://user-images.githubusercontent.com/24371370/175785361-653cb9e1-c6fa-40ab-af59-566fd1cfe23b.png)

To check the installation, open a command prompt (for example by typing cmd in the Windows research bar and then clicking on it):

![image](https://user-images.githubusercontent.com/24371370/175786053-8a2caa82-ea5a-40ba-8fee-b25d69849f6f.png)

Type in git and press enter.

![image](https://user-images.githubusercontent.com/24371370/175785843-383a214d-2ee8-4a5f-b6b8-3c1138f20a93.png)

If git is correctly installed, you should see a bunch of text describing how it works. You don't need to understand it. If there is a problem with the installation, you should get something like ``'git' is not recognized as an internal or external command, operable program or batch file``. In this case try to reinstall git and make sure to select the right PATH option.

## Install CMake

Download CMake from the [website](https://cmake.org/download/), make sure you download the installer, and not the source code.

![image](https://user-images.githubusercontent.com/24371370/175786034-aeeacc42-df59-44fb-b465-23c06c12bf2b.png)

Launch the installer and install CMake. You can keep all the default values or change them as you want. To check if it works after the installation, you can type ``cmake`` in the Windows research bar, and you should find the cmake-gui application.

![image](https://user-images.githubusercontent.com/24371370/175786427-9df460f0-a04b-4cfa-b0dc-57289171b23b.png)


## Install MSVC C++ compiler

For the C++ compiler you have the choice between installing the full Visual Studio Community IDE (C++ compiler will be included), or only the compiler by installing the Visual Build Tools. I highly recommand installing the full IDE as it will be easier with a graphical interface than with a command line tool if you're not too experienced. Obviously if you know what you're doing, any working C++ dev env using MSVC compiler should be fine (MinGW should also work, but is not regularly tested).

As I don't really want to reinstall everything on my system, I won't have screenshots for all steps here, if you follow this tutorial and are able to get more screenshots, feel free to drop them in a discussion or an issue and I'll add them to this tutorial.

### Installing Visual Studio Community IDE

Download the installer [the website](https://visualstudio.microsoft.com/vs/community/) and run it.

Make sure "Desktop development with C++" is checked before launching the installation.

![image](https://user-images.githubusercontent.com/24371370/175787165-6a2ebd20-0608-4a81-aeec-43c662a2908a.png)

Once the installation is done, you should be able to start with Botcraft.

### Installing Visual Build Tools
(you don't need to do this step if you've already installed Visual Studio)

Go the the download [website](https://visualstudio.microsoft.com/downloads/), scroll down until you see "Tools for Microsoft Visual Studio", click to expand and download "Visual Studio Build Tools".

Launch the installer. Make sure "Desktop development with C++" is checked (this is the only one we'll need) and launch the install process. Let the installation process run.


## Download the source code

You have two alternatives to download the source code: as a zip folder from github, or using git. Please note that even if you don't use git to download the code, you still need to have it installed on your computer to automatically download the dependencies during the build process.

If you just want to test Botcraft and don't really know how to use git, the Zip method is fine. However, it means you'll have to delete and redownload the whole folder everytime you want to update Botcraft to the latest version. Using the git method on the other hand means that updating the code is as simple as running git pull.

### Zip from github

Navigate to the [botcraft repository](https://github.com/adepierre/Botcraft) on github, click the green "code" button, and click on the ``Download ZIP`` button.

![image](https://user-images.githubusercontent.com/24371370/175787544-4cea2e34-d6d1-4abb-b067-1e913a7e7cbd.png)

Extract the zip file where you want on your computer, and you should get a copy of Botcraft's source code, ready for the next step.

### Cloning using git
(you don't need to do this step if you've already downloaded the code with the zip method)

Go in the folder where you want the source code on your computer. Right click in windows file explorer and click ``Git Bash Here``. A git prompt should open. Enter the command ``git clone https://github.com/adepierre/Botcraft.git`` and press enter.

![image](https://user-images.githubusercontent.com/24371370/175787998-4c54203d-3307-4fd3-b0d4-5d8ff7d10c8f.png)

Wait for a few seconds/minutes for git to clone the source code, and you should get a new ``Botcraft`` folder containing all the source code of the application, ready for the next step.

## Compile

Launch cmake-gui

![image](https://user-images.githubusercontent.com/24371370/175788644-e61308f5-f4d7-4afc-be0c-fd12026483c9.png)

In the top section, type the path to the source code folder (you should have a ``CMakeLists.txt`` file in this folder), as well as a destination for the project files. I advise you to use a subfolder like ``build`` in the source code to keep things clean. If anything goes wrong during the cmake process, you'll just have to close cmake, delete this ``build`` folder and everything will be reset to the initial state we're at now.

![image](https://user-images.githubusercontent.com/24371370/175788682-0c4a84a6-3750-4d64-b536-95d77976b3fb.png)

Click the ``Configure`` at the bottom of the window.

![image](https://user-images.githubusercontent.com/24371370/175788761-def09404-f2cc-4c90-be81-1d10a60f3a3f.png)

 CMake should ask you the permission to create your build directory. Press yes.

![image](https://user-images.githubusercontent.com/24371370/175788784-41ba8374-9ba0-423c-b54b-b4b70d70b3fa.png)

CMake will then ask you to specify the generator and platform for the project. As we're using Visual 2022, check it is selected in the list. Don't change the platform, as by default it already uses x64. Press finish and wait for CMake to do it's stuff. It can take a while the first time as it downloads Minecraft's client to extract required assets (models, textures ...).

![image](https://user-images.githubusercontent.com/24371370/175788825-991c83fb-1e55-43bc-a52a-a3f5c5c74bcb.png)

You should get a lot of scary red lines. Don't worry if you have more "NOTFOUND" lines than on the screenshot, Botcraft's build system will automatically download and install locally the missing dependencies for you.

![image](https://user-images.githubusercontent.com/24371370/175788919-8b965448-3bcc-42ab-9c73-0a89ee2a9267.png)

Make sure you set the variables you want (``BOTCRAFT_BUILD_EXAMPLES`` if you want to generate the exe for the examples and not only the library, ``BOTCRAFT_COMPRESSION`` and ``BOTCRAFT_ENCRYPTION`` for compression/online capabilities, ``BOTCRAFT_USE_OPENGL_GUI`` if you want the OpenGL rendering to "see" through the eyes of your bot, ``GAME_VERSION`` to specify the minecraft version you want to compile botcraft for). You can also replace the default ``CMAKE_INSTALL_PREFIX`` from the absolute path ``C:/Program Files (x86)/Botcraft`` to a relative path like ``install`` so everything stay in the same folder and easy to find on your computer.

Once you've set all the options, click on ``Configure`` again. All the red values should become white, and the console at the bottom should display ``Configuring done``. If you still have some red values, it means something changed, click ``Configure`` again and they should become white.

![image](https://user-images.githubusercontent.com/24371370/175789150-2d18da1f-d4a6-4e45-8147-1076e2be1577.png)

Now click ``Generate`` to create the Visual Studio solution. Now click on ``Open Project`` to open the solution in Visual Studio.

![image](https://user-images.githubusercontent.com/24371370/175789218-34c44649-1c7c-4a55-8564-cb85845c9530.png)

Wait for the solution to be fully loaded. On the top of the window, click on the arrow next to ``Debug`` and select ``Release`` instead (or ``RelWithDebInfo`` if you've spotted a bug and would like to investigate).

![image](https://user-images.githubusercontent.com/24371370/175789317-26c31447-f331-4e94-92f4-f7daafaa0ee1.png)

Now you're ready to compile the code. Right click on the ``Examples`` folder on the left panel, and click ``Generate`` to launch the compilation. It might take a few minutes the first time.

![image](https://user-images.githubusercontent.com/24371370/175789347-1a4f94b2-899c-4cff-9837-61414f64111e.png)

Once the compilation is finished, you should find a ``bin`` folder containing the compiled executables, as well as an ``Assets`` folder and a dll library file.

![image](https://user-images.githubusercontent.com/24371370/175789468-950a3d2d-2eea-430f-a594-67dd1a96d3b0.png)

![image](https://user-images.githubusercontent.com/24371370/175789537-f5946eb2-ecea-45fe-b8ff-050b0aa4fbf8.png)

If you want to move the executables somewhere else on your computer, make sure you also move the ``Assets`` folder next to them.

To test the first executable, we'll assume you have a local server running on the same computer, accepting connections to the default minecraft port 25565 and with the serveer property ``online-mode`` set to false. If you don't know how to run a server locally, please follow [this official tutorial](https://help.minecraft.net/hc/en-us/articles/360058525452-How-to-Setup-a-Minecraft-Java-Edition-Server). As you'll connect locally from the same computer/network, you don't have to bother with the port forwarding step.

While in the ``bin`` folder in Windows file explorer, double click the ``0_HelloWorld.exe`` file to launch it. You should see a new player named BCHelloWorld connecting to the server, saying ``Hello World!`` and then disconnecting after a few seconds. Note that this example does not use the renderer, even if you compiled botcraft with it. To check the rendering part, you can launch the next example ``1_UserControlledExample.exe``. Please note that if you didn't enable the OpenGL rendering in cmake, testing the user controlled example is probably not a good idea as the mouse and keyboard inputs won't be captured.


## Uninstall everything

In case you want to remove all the stuff installed on this page, you need to:
- uninstall git, cmake and visual using windows uninstall software feature
- delete Botcraft's source code folder