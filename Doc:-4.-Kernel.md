## 4.1 Overview

The main document for L4 microkernel is [L4 Kernel Reference Manual Version X.2](http://l4hq.org/docs/manuals/l4-x2-r6.pdf). It describes kernel API, ABI and principles of L4 Operation System.

Kernel is the core part of WrmOS witch is executed on target CPUs in privileged mode. The following actions must be doing by kernel:

* complete system initialization
    * initialize MMU
    * initialize kernel UART
    * initialize Interrupt Controller
* create root-pager Sigma0 and execute it
* process system exceptions, IRQs and system calls in runtime

## 4.2 Configuration parameters

Kernel has the next configuration parameters:

    Name              Location                      Description
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    usr_krn_dbg       cfg/prj/<project-name>.prj    Kernel debug flag.
    usr_krn_log       --//--                        Kernel logging enable flag.
    krn_vaddr         cfg/plt/<platform-name>.plt   Start of kernel virtual addresses.
    krn_tick_usec     --//--                        Kernel tick in microseconds.
    krn_uart_paddr    --//--                        Kernel UART physical address.
    krn_uart_sz       --//--                        Kernel UART size in bytes.
    krn_uart_bitrate  --//--                        Kernel UART bitrate.
    krn_uart_irq      --//--                        Kernel UART interrupt number.
    krn_intc_paddr    --//--                        Interrupt Controller physical address.
    krn_intc_sz       --//--                        Interrupt Controller size in bytes.
    krn_timer_paddr   --//--                        Kernel Timer physical address.
    krn_timer_sz      --//--                        Kernel Timer size in bytes.
    krn_timer_irq     --//--                        Kernel Timer interrupt number.

## 4.3 System calls

Full description of L4 system calls there is in [L4 Kernel Reference Manual Version X.2](http://l4hq.org/docs/manuals/l4-x2-r6.pdf). Short description of system calls is listed below:

    System call         Privileged     L4 API                   Description
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    Kernel Interface    any            l4_kip()                 Get Kernel Interface Page.
    Exchange Registers  any            l4_exchange_registers()  Read or modify thread parameters.
    Thread Control      system         l4_thread_control()      Sigma0 or Alpha can create and delete thread.
    System Clock        any            l4_system_clock()        Get current system clock (in microseconds).
    Thread Switch       any            l4_thread_switch()       Release the CPU.
    Schedule            any            l4_schedule()            Change thread scheduling parameters.
    IPC                 any            l4_ipc()                 IPC is the fundamental operation for inter-process
                                       l4_send()                  communication and synchronization.
                                       l4_receive()             
    Unmap               any            l4_unmap()               Unmap memory from caller address space.
    Space Control       system         l4_space_control()       Sigma0 or Alpha can configure address space.
    Processor Control   system         ---                      Control the frequency and voltage for CPU.
    Memory Control      system         l4_memory_control()      Set the page attributes. For example cached or not.
    Kernel Debugger     any            l4_kdb()                 Kernel debugger system call.