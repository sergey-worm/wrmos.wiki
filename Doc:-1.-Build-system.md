## 1.1 Overview

WrmOS has make based building system. It allows easy to modify the build system to fit your needs.

WrmOS contains the next directories:
* **mk/** — Makefiles.
* **cfg/** — Configuration files. This directory contains project configurations that describe target system parameters, building parameters, toolchain path, kernel parameters, list of target applications, alpha config and other. See [configuration](https://github.com/sergey-worm/wrmos/wiki/Doc:-2.-Configuration) clause for detail.
* **lib/** — Libraries. Each library has own directory. It contents C/C++ sources, header-files, and Makefile to build library. Some libraries may contents header-files only.
* **krn/** — Kernel sources. It includes kernel common part and arch part.
* **app/** — Applications. Each application has own directory. It contents C/C++ sources, header-files, and Makefile to build application.
* **ldr/** — Bootloader. Content bootloader sources and Makefile to generate RAMFS image.

During building the following steps are taken:
1. Read configuration files
1. Generate C-headers with configuration parameters
1. Build libraries
1. Build kernel
1. Build applications
1. Create RAMFS image containing kernel, Alpha configuration file and applications
1. Build bootloader containing startup code and RAMFS image

## 1.2 Configuration

Project parameters can be specified in _cfg/prj/project-file-name.prj_. Project parameters include:

* target system parameters (CPU, memory, base system devices, system clock frequency, ...)
* libraries build parameters (debug flags)
* kernel build parameters (debug flags, UART, timer, MMU)
* application build parameters (debug flags)
* applications list
* Alpha run-time configuration

See [configuration](https://github.com/sergey-worm/wrmos/wiki/Doc:-2.-Configuration) clause for detail.

## 1.3 Build options

Build options are command line or shell environment variables. Generally build starts by such command:

    make build P=cfg/prj/hello-qemu-x86.prj B=../build/hello-qemu-x86 -j

Build system support the next options:

    target                       mandatory  can be build, clean or rebuild (clean & build)
    P=project-file-name.prj      mandatory  specifies project file
    B=build-dir-name             mandatory  specifies build directory, all build files will be here
    E=external-project-dir-name  optional   specifies external project directory, it is using for external projects (see below)
    V=0|1                        optional   verbose flag, may be 0 or 1, allows hide detail of building (V=0, by default) or print it (V=1)
    -j                           optional   make parameter, allows to do parallel building and make it faster

## 1.4 Building

Before building need to create project configuration file. See [configuration](https://github.com/sergey-worm/wrmos/wiki/Doc:-2.-Configuration) clause for detail. Also may be used predefined demo WrmOS projects — "hello" and "console".

Build starts by command:

    make build P=cfg/prj/hello-qemu-x86.prj B=../build/hello-qemu-x86 -j

Intermediate build files (generated headers, objects, ELFs) will be in build directory that was specified. The main building result is bootloader executable file:

    ../build/hello-qemu-x86/ldr/bootloader.elf

or bootloader disk image:

    ../build/hello-qemu-x86/ldr/bootloader.img

This file may be loaded on target board or run on QEMU virtual machine:

    qemu-system-i386 -display none -serial stdio -drive \
                     format=raw,file=$(realpath ../build/hello-qemu-x86/ldr/bootloader.img)

## 1.5 Building of external project

In previous clause was described how to build example preconfigured project _Hello_ for architecture _x86_. In this example was used files (configuration, libraries, applications) from WrmOS directory. For real project need to create own configuration, libraries and applications. To do not modify original WrmOS directory there is ability to build external projects.

For this need to create external directory such is describing below:

    ext-project-dir -+- cfg -+- prj --+- ext-proj-file.prj
                     |       +- plt --+- ext-plat-file.plt
                     |       +- alph -+- ext-alph-file.alph
                     |
                     +- lib -+- ext-lib-name-1
                     |       +- ext-lib-name-2
                     |       +- ext-lib-name-...
                     |
                     +- app -+- ext-app-name-1
                             +- ext-app-name-2
                             +- ext-app-name-...

and to specify building option _E=<ext-project-dir>_ while run building:

    make build P=<ext-project-dir>/cfg/prj/hello-qemu-x86.prj \
               B=../build/hello-qemu-x86 E=<ext-project-dir> -j

In this case build system will use configuration, libraries and applications from _<ext-project-dir>_. If original WrmOS directory is containing libraries and applications with same name as _<ext-project-dir>_, build system will use instance from _<ext-project-dir>_. This allows to override original WrmOS instances.

See additional information in the article [Simplest project Hello World](https://github.com/sergey-worm/wrmos/wiki/Article:--Simplest-project-Hello-World).