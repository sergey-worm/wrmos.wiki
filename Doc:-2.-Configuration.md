## 2.1 Overview

All configuration files generally are located in _cfg/_ directory. It contains project configurations that describe target system parameters, building parameters, toolchain path, kernel parameters, list of target applications, alpha configuration and other. For convenience all files are grouping at 3 directories:
* **cfg/plt/** — Platform configurations. They describe target platform parameters — CPU, memory, clock frequency, timer, UART and MMU.
* **cfg/prj/** — Project configurations. They describe building parameters, list of applications, path to toolchain. Here including platform file from _cfg/plt/_ directory and specify alpha configuration file from _cfg/alph/_.
* **cfg/alph/** — Root-task configurations. They are processing by root-task Alpha in run-time. They describe applications to run and their capabilities.

Some mandatory parameters are defined in _cfg/base.cfg_.

Configuration looks like this:

    make-param-P --> cfg/prj/project-name.prj --> build-system
                                   ↑  ↑  ↑          ↓
       cfg/plt/platform-name.plt --+  |  |          +--> environment variables
       cfg/alph/alpha-config.alph ----+  |          +--> generate configuration h-file
       cfg/base.cfg ---------------------+          +--> build libraries
                                                    +--> build kernel
                                                    +--> build applications
                                                    +--> build RAMFS with alpha config and ELFs
                                                    +--> build bootloader with RAMFS image

## 2.2 Build environment variables

While building in Makefiles and configuration files are available the next variables:

    wrmdir — root of WrmOS sources directory
    blddir — build directory specified by build options B=<build-dir-name>

## 2.3 Project configuration parameters

Project configuration file is locate in _cfg/prj/_ directory and must contents the next parameters:

    Parameter    Description                           Example
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    plt_file     Path to platform configuration file.  plt_file = $(wrmdir)/cfg/plt/x86-qemu-q35.plt
    gccprefix    Prefix for GCC toolchain.             gccprefix = i686-linux-
    usr_lib_dbg  Debug flags for libraries.            usr_lib_dbg = 1
    usr_krn_dbg  Debug flags for kernel.               usr_krn_dbg = 1
    usr_app_dbg  Debug flags for applications          usr_app_dbg = 1
    usr_ldr_dbg  Debug flags for bootloader            usr_ldr_dbg = 1
    usr_krn_log  Kernel logging enable flag.           usr_krn_log = 1
    usr_ramfs    List of RAMFS files.                  usr_ramfs += config.alph:$(wrmdir)/cfg/alph/hello.alph

After all parameters must be including of _cfg/base.cfg_ file:

`include $(wrmdir)/cfg/base.cfg`

## 2.4 Platform configuration parameters

Platform configuration file is locate in _cfg/plt/_ directory and must contents the next parameters:

    Parameter         Description                            Example
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    System parameters:
    arch              Target CPU architecture.               arch = x86
    arch_ver          Version of target CPU architecture.    arch_ver = armv7-a
    cpu               Target CPU model.                      cpu = q35
    plat              Target platform name.                  plt = qemu
    brd               Target board name.                     brd = qemu_q35
    max_cpus          Maximum numbers of CPU cores.          max_cpus = 2
    sys_clock_hz      System clock in hertz.                 sys_clock_hz = 1193182
    ram_start         Start address of physical RAM memory.  ram_start = 0x100000
    ram_sz            Size of physical RAM memory in bytes.  ram_sz = 0x800000
    page_sz           Page size in bytes.                     page_sz = 0x1000
    Kernel parameters:
    krn_vaddr         Start of kernel virtual addresses.      krn_vaddr = 0xf0100000
    krn_tick_usec     Kernel tick in microseconds.            krn_tick_usec = 10000
    krn_uart_paddr    Kernel UART physical address.           krn_uart_paddr = (0xb8000 + 0x3f8)
    krn_uart_sz       Kernel UART size in bytes.              krn_uart_sz = (0x1000 + 0x8)
    krn_uart_bitrate  Kernel UART bitrate.                    krn_uart_bitrate = 115200
    krn_uart_irq      Kernel UART interrupt number.           krn_uart_irq = 4
    krn_intc_paddr    Interrupt Controller physical address.  krn_intc_paddr = 0x1
    krn_intc_sz       Interrupt Controller size in bytes.     krn_intc_sz = 0x0
    krn_timer_paddr   Kernel Timer physical address.          krn_timer_paddr = 0x1
    krn_timer_sz      Kernel Timer size in bytes.             krn_timer_sz = 0x0
    krn_timer_irq     Kernel Timer interrupt number.          krn_timer_irq = 0
    Bootloader parameters:
    ldr_uart_paddr    Bootloader UART physical address.       ldr_uart_paddr = (0xb8000 + 0x3f8)
    ldr_uart_bitrate  Bootloader UART bitrate.                krn_uart_bitrate = 115200
    Base platform devices:
    plt_uart          Platform UART name.                     plt_uart = x86_8250
    plt_intc          Platform Interrupt Controller name.     plt_intc = x86_8259
    plt_timer         Platform Timer name.                    plt_timer = x86_8253
    plt_mmu           Platform MMU name.                      plt_mmu = x86_mmu

## 2.5 Alpha run-time configuration

Alpha run-time configuration file has the next view:

    # config for roottask
    # mmio devices
    DEVICES
            #name     paddr        size        irq
            uart      0x12345678   0x100       12

    # named memory regions
    MEMORY
            #name      sz      access  cached  contig
            uart_buf   0x1000  rw      0       1

    # applications
    APPLICATIONS
        {
            name:             hello
            short_name:       hell
            file_path:        ramfs:/hello.elf
            stack_size:       0x1000
            heap_size:        0x0
            aspaces_max:      1
            threads_max:      3
            prio_max:         100
            fpu:              off
            malloc_strategy:  on_startup
            devices:
            memory:
            args:             arg1=123, arg2=345
        }

Alpha run-time configuration contents 3 sections:

* device table
* named memory table
* application table

### File format

Configuration file format has the following rules:

* every line starting from '#' is comment and ignored;
* every section is started from its name — DEVICES, MEMORY or APPLICATIONS.

### Device table

The device table has the view:

    DEVICES
            #name     paddr        size        irq
            uart      0x12345678   0x100       12

Device table describes of used system devices. Table starts from key word DEVICES. Every table row corresponds to one device. Table consists from 4 columns:

    Column  Field name  Description
    1       name        Name of MMIO device. This name will be used by user application to get access to it.
    2       paddr       Physical address of MMIO device.
    3       size        Size of MMIO devices in bytes.
    4       irq         Interrupt number of MMIO devices. Value '-1' means interrupt does not used.

### Named memory table

The named memory table has the view:

    MEMORY
            #name      sz      access  cached  contig
            uart_buf   0x1000  rw      0       1

Named memory table describes of named memory regions. Named memory needs to allows to user applications use memory with required properties — size, access permissions, cached or not, contiguous or not. Table starts from key word MEMORY. Every table row corresponds to one memory region. Table consists from 5 columns:

    Column  Field name  Description
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    1       name        Name of memory region. This name will be used by user application to get access to it.
    2       size        Size of memory region in bytes.
    3       access      Access permissions of memory region. Value may be combination of: 'r', 'w' and 'x'.
    4       cached      Cached flag of memory region. 0 — not cached, 1 — cached.
    5      contiguous   Contiguous flag of memory region. 0 — not contiguous, 1 — contiguous.

### Application table

The application table has the view:

    APPLICATIONS
        {
            name:             hello
            short_name:       hell
            file_path:        ramfs:/hello.elf
            stack_size:       0x1000
            heap_size:        0x0
            aspaces_max:      1
            threads_max:      3
            prio_max:         100
            fpu:              off
            malloc_strategy:  on_startup
            devices:
            memory:
            args:             arg1=123, arg2=345
        }

Application table describes of user applications and their parameters. It will be used by root-task Alpha to start applications on system startup. Every application description is started by line with character '{' and terminated by line with character '}'. Between  this lines there is a application parameters. Every parameter there is in separate line. Parameter starts from "parameter-name:", after that there is a parameter value. There are the next parameters:

    Name             Mandatory  Description
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    name             mandatory  Application name.
    short_name       mandatory  Application short name — 4 characters. It is used to prefixed application output.
    file_path        mandatory  Path to executable file path in RAMFS. It has view "ramfs:/filename.elf".
    stack_size       mandatory  Stack size for main (first) thread in application.
    heap_size        optional   Size of memory that root-task Alpha will give to application on its startup.
    aspaces_max      mandatory  Number of address spaces allowed for this application. Must be >=1.
    threads_max      mandatory 	Number of threads allowed for this application. Must be >=1.
    prio_max         mandatory 	Maximal value of thread priority from range: 1 (lowest) .. 255 (highest).
    fpu              optional   FPU enable flag. 0 — application does not use FPU. 1 — application use FPU.
    malloc_strategy  optional   Memory allocating strategy (on_startup | on_pagefault).
    devices          optional   Comma separated list of device names.
    memory           optional   Comma separated list of named memory names.
    args             optional   Space separated strings. They will accessible by user application.

