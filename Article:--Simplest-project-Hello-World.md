The best way to learn WrmOS is to use it. So, this article provide step-by-step manual how to build and run your own project Hello World. At first we will build Hello project from WrmOS examples. Then we will create new external project.

## 1. Hello World example

### Step 1.1. Get cross-platform toolchain

See the article [How to get toolchain](https://wrmlab.org/articles/toolchain) for detail.

### Step 1.2. Get WrmOS sources

Clone repository from github:

    git clone https://github.com/wrmlab/wrmos.git

or download [zip archive](https://github.com/wrmlab/wrmos/archive/master.zip).

### Step 1.3. Build example project Hello

Run building of example project Hello for architecture ARM and platform Versatile Express Cortex-A9:

    cd wrmos
    make build P=cfg/prj/hello-qemu-veca9.prj B=../build/hello-qemu-veca9 -j

As result we will get bootloader image with RAMFS containing hello.elf:

    ls ../build/hello-qemu-veca9/ldr/bootloader.elf

### Step 1.4. Run WrmOS on QEMU virtual machine

    qemu-system-arm -M vexpress-a9 -display none -serial stdio \
                    -kernel ../build/hello-qemu-veca9/ldr/bootloader.elf

As result we will see output:

    [ldr]   _    _ ___ __  __   ___  ___ 
    [ldr]  | |  | | _ \  \/  | / _ \/ __|
    [ldr]  | |/\| |   / |\/| || (_) \__ \
    [ldr]  |__/\__|_|_\_|  |_(_)___/|___/
    [ldr]          From Russia with love!
    [ldr]
    [ldr]  cpu #0/1 ready, sp=0x60341a78.
    [ldr]
    [ldr]  hello:   13:39:09  Jun  5 2018.
    [ldr]  gccver:  7.3.0.
    [ldr]  hware:   arm, cortex_a9, vexpress_a9, qemu_vexpress_a9.
    [ldr]  ram:     [0x60000000 - 0x60800000)       8 MB.
    [ldr]  ramfs:   [0x6028d000 - 0x60338000)     684 KB.
    [ldr]  ##  name                    data      size  content
    [ldr]   1  kernel.elf        0x6028e000    443148  'ELF ...'
    [ldr]   2  sigma0.elf        0x602fa30c     41120  'ELF ...'
    [ldr]   3  roottask.elf      0x603043ac    144704  'ELF ...'
    [ldr]   4  config.alph       0x603278ec       516  '# config ...'
    [ldr]   5  hello.elf         0x60328000     64204  'ELF ...'
    [ldr]
    [ldr]  ...

## 2. Create new external project

The usual use case of WrmOS is work with external projects. It allows to do not modifying original WrmOS sources.

### Step 2.1. Get cross-platform toolchain

See the article [How to get toolchain](https://wrmlab.org/articles/toolchain) for detail.

### Step 2.2. Get WrmOS sources

Clone repository from github:

    git clone https://github.com/wrmlab/wrmos.git

or download [zip archive](https://github.com/wrmlab/wrmos/archive/master.zip).

### Step 2.3. Create external project directory

    mkdir my_project

### Step 2.4. Create application directory

    mkdir -p my_project/app/my_hello

### Step 2.5. Create application source file my_project/app/my_hello/main.cpp

    #include <stdio.h>
    #include <unistd.h>
    
    int main(int argc, const char* argv[])
    {
        printf("hello.\n");
        printf("argc=0x%x, argv=0x%p.\n", argc, argv);
    
        for (int i=0; i<argc; i++)
        {
            printf("arg[%d] = %s.\n", i, argv[i]);
        }
    
        const char* app_name = argv[0];
        for (int i=0; i<5; ++i)
        {
            printf("%s:  I'm alive.\n", app_name);
            sleep(1);
        }
    
        printf("%s:  bye-bye.\n", app_name);
        return 0;
    }

### Step 2.6. Create application make file my_project/app/my_hello/Makefile

    objs       := main.o
    incflags   := -I$(cfgdir)
    baseflags  := -O2 -Wall -Werror
    cxxflags   := -std=c++11 -fno-rtti -fno-exceptions
    ldflags    :=
    libs       := $(rtblddir)/lib/l4/libl4.a
    libs       += $(rtblddir)/lib/wrmos/libwrmos.a
    libs       += $(rtblddir)/lib/wlibc/libwlibc.a
    libs       += $(rtblddir)/lib/wstdc++/libwstdc++.a
    
    ifeq ($(dbg),1)
      baseflags += -DDEBUG
    else
      baseflags += -DNDEBUG
    endif
    
    include $(wrmdir)/mk/base.mk

### Step 2.7. Create project configuration directory

    mkdir -p my_project/cfg/prj

### Step 2.8. Create project configuration file my_project/cfg/prj/hello.prj

    # platform parameters
    plt_file     = $(wrmdir)/cfg/plt/arm-qemu-veca9.plt
    
    # toolchain
    gccprefix    = arm-linux-
    
    # debug flags
    usr_lib_dbg  = 1
    usr_krn_dbg  = 1
    usr_krn_log  = 1
    usr_app_dbg  = 1
    usr_ldr_dbg  = 0
    
    # files to put in the ramfs
    usr_ramfs    = config.alph:$(extdir)/cfg/alph/hello.alph
    usr_ramfs   += hello.elf:$(blddir)/app/hello/hello.elf
    
    # base file to set all project params
    include $(wrmdir)/cfg/base.cfg

### Step 2.9. Create Alpha configuration directory

    mkdir -p my_project/cfg/alph

### Step 2.10. Create Alpha's run-time configuration file my_project/cfg/alph/hello.alph

    APPLICATIONS
        {
            name:             myhello
            short_name:       myhl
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
            args:             arg1=xxx, arg2=yyy
    }

### Step 2.11. Build external project

    cd my_project
    make -C ../wrmos build P=$(pwd)/cfg/prj/hello.prj E=$(pwd) B=$(pwd)/../build/my_hello -j

### Step 2.12. Run project on QEMU virtual machine

    qemu-system-arm -M vexpress-a9 -display none -serial stdio \
                    -kernel ../build/my_hello/ldr/bootloader.elf

As result we will see output:

    [ldr]   _    _ ___ __  __   ___  ___ 
    [ldr]  | |  | | _ \  \/  | / _ \/ __|
    [ldr]  | |/\| |   / |\/| || (_) \__ \
    [ldr]  |__/\__|_|_\_|  |_(_)___/|___/
    [ldr]          From Russia with love!
    [ldr]
    [ldr]  cpu #0/1 ready, sp=0x60340518.
    [ldr]
    [ldr]  hello:   13:46:59  Jun  5 2018.
    [ldr]  gccver:  7.3.0.
    [ldr]  hware:   arm, cortex_a9, vexpress_a9, qemu_vexpress_a9.
    [ldr]  ram:     [0x60000000 - 0x60800000)       8 MB.
    [ldr]  ramfs:   [0x6028d000 - 0x60338000)     684 KB.
    [ldr]  ##  name                    data      size  content
    [ldr]   1  kernel.elf        0x6028e000    443140  'ELF ...'
    [ldr]   2  sigma0.elf        0x602fa304     41112  'ELF ...'
    [ldr]   3  roottask.elf      0x6030439c    144696  'ELF ...'
    [ldr]   4  config.alph       0x603278d4       343  'APPLICAT ...'
    [ldr]   5  hello.elf         0x60328000     64204  'ELF ...'
    [ldr]
    [ldr]  ...
