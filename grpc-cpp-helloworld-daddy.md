# gRPC C++ Hello World Tutorial (DaD's way)

### Overview

Now You can build this example on Window with MSVC2013 32 or 64 bit.

You should have installed Visual Studio 2013 (32 or 64 bit).

You should have installed Git for Windows.

### Install gRPC by DaDdy

Move to [DaD's House](https://dad.podsvirov.pro) and in [Installers](http://dad.podsvirov.pro/index.php?r=house%2Finstallers) section download

[dad-0.3.0-windows-vc12x86-testing.exe](http://download.podsvirov.pro/installers/dad-0.3.0-windows-vc12x86-testing.exe) (MSVC2013 32 bit)

or

[dad-0.3.0-windows-vc12x64-testing.exe](http://download.podsvirov.pro/installers/dad-0.3.0-windows-vc12x64-testing.exe) (MSVC2013 64 bit)

installer.

Run installer and on "Selecting Components" page select "gRPC" and "CMake" components.

Click "Next" some times.

Installation may take some time.

You must have a good Internet connection without traffic limitations.

## A. Command Promt way

From "Start" menu open "Visual Studio 2013" -> "Visual Studio Tools":

VS2013 x86 Native Tools Command Prompt

or

VS2013 x64 Native Tools Command Prompt

### Setting Environment

DaD's House installation path:

```sh
$ set DADDIR="C:\opt\dad"
```

Git installation path:

```sh
$ set GITDIR="C:\Program Files (x86)\Git"
```

or

```sh
$ set GITDIR="C:\Program Files\Git"
```

Update PATH variable:

```sh
$ set PATH=%PATH%;%DADDIR%\bin;%GITDIR%\cmd
```

Now You can use git and cmake commands.

### Get the tutorial source code

The example code for this and our other examples lives in the `examples`
directory. Clone this repository to your local machine by running the
following command:


```sh
$ git clone -b topic-cmake-project https://github.com/podsvirov/grpc.git
```

Change your current directory to examples/cpp/helloworld

```sh
$ cd examples/cpp/helloworld/
```

### Configure Project

Make temporary folder for shadow building:

```sh
$ mkdir build
$ cd buidl
```

Start cmake:

```sh
$ cmake -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=%DADDIR% ..
```

Make example:

```sh
$ nmake
```

Now you should have several executables in current folder:

- greeter_client.exe
- greeter_server.exe

and 

- greeter_async_client.exe
- greeter_async_server.exe

### Run examples

Now you can run the server and clients in various combinations.

For example:

```sh
$ start /B greeter_server.exe
$ greeter_client.exe
$ Greeter received: Hello world
```

## B. CMake (cmake-gui) and Visual Studio IDE way

Someone would describe... I try to find the strength later.

## C. Qt Creator and CMake project way

Someone would describe... I try to find the strength later.

### Good luck!
