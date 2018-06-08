## 3.1 Overview

Bootloader is the first part of WrmOS witch is executed on target CPU. The following actions must be done by bootloader:

1. first system initialization
1. load kernel.elf, sigma0.elf and roottask.elf from RAMFS to memory
1. add information about sigma0.elf and roottask.elf to KIP memory descriptors
1. go to kernel

## 3.2 Configuration parameters

Bootloader has the next configuration parameters:

    Name              Location                     Description
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    usr_ldr_dbg       cfg/prj/<project-name>.prj   Bootloader debug flag.
    ldr_uart_paddr    cfg/plt/<platform-name>.prj  Bootloader UART physical address.
    ldr_uart_bitrate  cfg/plt/<platform-name>.prj  Bootloader UART bitrate.

## 3.3 Architecture specific actions

First system initialization is differ for each CPU architecture.

### SPARC

1. Initialize trap table.
1. Setup stack.
1. Go to main() function.

### ARM

1. Setup stack.
1. Go to main() function.

### x86

1. Execute boot0:
    * initialize segment registers
    * setup stack
    * load boot1 from disk to RAM
    * switch to protected mode
    * go to boot1
1. Execute boot1:
    * load whole image from disk to RAM
    * go to main() function

### x86_64

1. Execute boot0:
    * initialize segment registers
    * setup stack
    * load boot1 from disk to RAM
    * switch to protected mode
    * go to boot1
1. Execute boot1:
    * set up 1:1 mapping
    * switch to long mode
    * load whole image from disk to RAM
    * go to main() function
