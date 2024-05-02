<font size =6>**操作系统原理 实验四** `</font>`

## 个人信息

（此部分需补充完整）

【院系】计算机学院

【专业】计算机科学与技术

【学号】22336268

【姓名】许璟梵

## 实验题目

从实模式到保护模式

## 实验目的

1. 学习C代码变成C程序的过程。
2. 学习C/C++项目的组织方法。
3. 学习makefile的使用。
4. 学习C和汇编混合编程。
5. 学习保护模式中断处理机制。
6. 学习8259A可编程中断处理部件。
7. 学习时钟中断的处理。

## 实验要求

1. 学习混合编程基本思路
2. 使用C/C++编写内核
3. 学习对中断的处理
4. 实现时钟中断
5. 撰写实验报告

## 实验方案

（此部分需补充完整）

1. Assignment 1 混合编程的基本思路

   1. 复现Example 1。
      * 在文件 `c_func.c`中定义C函数 `function_from_C`。
      * 在文件 `cpp_func.cpp`中定义C++函数 `function_from_CPP`。
      * 在文件 `asm_func.asm`中定义汇编函数 `function_from_asm`，在 `function_from_asm`中调用 `function_from_C`和 `function_from_CPP`。
      * 在文件 `main.cpp`中调用汇编函数 `function_from_asm`。
      * 我们首先将这4个文件统一编译成可重定位文件即 `.o`文件，然后将这些 `.o`文件链接成一个可执行文件 `main.out`。
      * 最后执行 `main.out`
   2. 使用 `make`来构建Example 1，编写makefile。
2. Assignment 2 使用C/C++来编写内核

   1. 复现Example 2，在进入 `setup_kernel`函数后，将输出 Hello World 改为输出你的学号。
      * 按照项目管理的办法划分 `build`，`include`，`run`，`src`等文件夹
      * 在bootloader的最后加上读取内核的代码
      * 常量的定义放置在 `5/include/boot.inc`下
      * 我们在 `src/boot/entry.asm`下定义内核进入点，在 `jmp`指令执行后，我们便跳转到使用C++编写的函数 `setup_kernel`。此后，我们便可以使用C++来写内核了。
      * `setup_kernel`的定义在文件 `src/kernel/setup.cpp`中
      * 为了方便汇编代码的管理，我们将汇编函数放置在 `src/utils/asm_utils.asm`下，统一在文件 `include/asm_utils.h`中声明所有的汇编函数。
      * 然后在 `build`文件夹下开始编译、链接、写入、启动。
3. Assignment 3 中断的处理

   1. 复现Example 3
      * 确定IDT的地址
      * 定义中断默认处理函数
      * 初始化256个中断描述符
   2. 自定义中断处理函数
      * 关闭中断
      * 自定义中断处理程序：字符弹射
4. Assignment 4 时钟中断

   1. 复现Example 4
      * 8259A初始化
      * 封装屏幕输出类
      * 中断处理函数
      * 封装开启关闭时钟中断的函数
   2. 实现跑马灯
      * 光标移动
      * 颜色改变

包括：硬件或虚拟机配置方法、软件工具与作用、方案的思想、相关原理、程序流程、算法和数据结构、程序关键模块，结合代码与程序中的位置位置进行解释。不得抄袭，否则按作弊处理。

## 实验过程

（此部分需补充完整）

1. Assignment 1

   1. 复现Example 1

      * 在文件 `c_func.c`中定义C函数 `function_from_C`。
        ```
        #include <stdio.h>

        void function_from_C() {
            printf("This is a function from C.\n");
        }
        ```

      + 在文件 `cpp_func.cpp`中定义C++函数 `function_from_CPP`。

        ```
        #include <iostream>

        extern "C" void function_from_CPP() {
            std::cout << "This is a function from C++." << std::endl;
        }
        ```

        如果要在汇编代码中使用来自C++的函数 `function_from_CPP`，我们需要现在C++代码的函数定义前加上 `extern "C"`，这样汇编代码中声明的标号就是 `function_from_cpp`且无需经过名字修饰，避免了麻烦。因为C和C++编译规则不同，C++支持函数重载，编译时会进行名字修饰，C编译后的标号还是原来的函数名，`extern "C"`就是告诉编译器按照C代码的规则编译。
      + 在文件 `asm_func.asm`中定义汇编函数 `function_from_asm`，在 `function_from_asm`中调用 `function_from_C`和 `function_from_CPP`。

        ```
        [bits 32]
        global function_from_asm
        extern function_from_C
        extern function_from_CPP

        function_from_asm:
            call function_from_C
            call function_from_CPP
            ret
        ```

        当我们在汇编代码中使用C的函数 `function_from_C`和 `function_from_CPP`时，我们需在汇编代码在声明这些函数来自外部。在C/C++调用汇编函数之前，我们先需要在汇编代码中将函数声明为 `global`，否则在链接阶段会找不到函数的实现。
      + 在文件 `main.cpp`中调用汇编函数 `function_from_asm`。

        ```
        #include <iostream>

        extern "C" void function_from_asm();

        int main() {
            std::cout << "Call function from assembly." << std::endl;
            function_from_asm();
            std::cout << "Done." << std::endl;
        }
        ```

        `main.cpp`文件中声明为 `extern "C" void function_from_asm();`
      + 总结是，因为C++支持函数重载，所以在汇编调用C++函数时，在C++代码中声明 `extern "C"`即编译按照C的规则，汇编中声明的标号无名字修饰。在汇编中调用C和C++函数时，要 `extern`声明来自外部。要在 `main.cpp`文件中使用汇编函数时，要先在汇编代码中用 `global`进行声明，再在 `main.cpp`中 `extern "C"`声明按照C规则编译。
      + 我们首先将这4个文件统一编译成可重定位文件即 `.o`文件，然后将这些 `.o`文件链接成一个可执行文件 `main.out`。

        ```
        gcc -o c_func.o -m32 -c c_func.c
        g++ -o cpp_func.o -m32 -c cpp_func.cpp 
        g++ -o main.o -m32 -c main.cpp
        nasm -o asm_func.o -f elf32 asm_func.asm
        g++ -o main.out main.o c_func.o cpp_func.o asm_func.o -m32
        ```
      + 最后执行 `main.out`

        ```
        ./main.out
        ```

      输出如下：![1714571188128](image/report_lab4/1714571188128.png)
   2. 使用 `make`来构建Example 1，编写makefile文件，内容如下：

      ```
      run:
      	@./main.out
      build:
      	@gcc -o c_func.o -m32 -c c_func.c
      	@g++ -o cpp_func.o -m32 -c cpp_func.cpp 
      	@g++ -o main.o -m32 -c main.cpp
      	@nasm -o asm_func.o -f elf32 asm_func.asm
      	@g++ -o main.out main.o c_func.o cpp_func.o asm_func.o -m32
      clean:
      	@rm -fr *.o *.out
      ```

      然后执行

      ```
      make build && make run
      ```

      结果如下：![1714572267523](image/report_lab4/1714572267523.png)
2. Assignment 2

   1. 复现Example 2
      * 在bootloader的最后加上读取内核的代码

        ```
        ... ; 进入保护模式并初始化的代码 

        mov eax, KERNEL_START_SECTOR
        mov ebx, KERNEL_START_ADDRESS
        mov ecx, KERNEL_SECTOR_COUNT

        load_kernel: 
            push eax
            push ebx
            call asm_read_hard_disk  ; 读取硬盘
            add esp, 8
            inc eax
            add ebx, 512
            loop load_kernel

        jmp dword CODE_SELECTOR:KERNEL_START_ADDRESS       ; 跳转到kernel

        jmp $ ; 死循环

        ; asm_read_hard_disk(memory,block)
        ; 加载逻辑扇区号为block的扇区到内存地址memory

        ... ;省略
        ```
      * 常量的定义放置在 `5/include/boot.inc`下

        ```
        ; __________kernel_________
        KERNEL_START_SECTOR equ 6
        KERNEL_SECTOR_COUNT equ 200
        KERNEL_START_ADDRESS equ 0x20000
        ```
      * 我们在 `src/boot/entry.asm`下定义内核进入点，在 `jmp`指令执行后，我们便跳转到使用C++编写的函数 `setup_kernel`。此后，我们便可以使用C++来写内核了。

        ```
        extern setup_kernel
        enter_kernel:
            jmp setup_kernel
        ```
      * `setup_kernel`的定义在文件 `src/kernel/setup.cpp`中

        ```
        #include "asm_utils.h"

        extern "C" void setup_kernel()
        {
            asm_hello_world();
            while(1) {

            }
        }
        ```

        调用汇编函数 `asm_hello_world()`。
      * 为了方便汇编代码的管理，我们将汇编函数放置在 `src/utils/asm_utils.asm`下，统一在文件 `include/asm_utils.h`中声明所有的汇编函数。

        ```
        [bits 32]

        global asm_hello_world

        asm_hello_world:
            push eax
            xor eax, eax

            mov ah, 0x03 ;青色
            mov al, 'H'
            mov [gs:2 * 0], ax

            mov al, 'e'
            mov [gs:2 * 1], ax

            mov al, 'l'
            mov [gs:2 * 2], ax

            mov al, 'l'
            mov [gs:2 * 3], ax

            mov al, 'o'
            mov [gs:2 * 4], ax

            mov al, ' '
            mov [gs:2 * 5], ax

            mov al, 'W'
            mov [gs:2 * 6], ax

            mov al, 'o'
            mov [gs:2 * 7], ax

            mov al, 'r'
            mov [gs:2 * 8], ax

            mov al, 'l'
            mov [gs:2 * 9], ax

            mov al, 'd'
            mov [gs:2 * 10], ax

            pop eax
            ret
        ```

        输出：![1714578348316](image/report_lab4/1714578348316.png)要输出学号则将汇编函数 `asm_hello_world()`中代码改为

        ```
        [bits 32]

        global asm_hello_world

        asm_hello_world:
            push eax
            xor eax, eax

            mov ah, 0x03 ;青色
            mov al, '2'
            mov [gs:2 * 0], ax

            mov al, '2'
            mov [gs:2 * 1], ax

            mov al, '3'
            mov [gs:2 * 2], ax

            mov al, '3'
            mov [gs:2 * 3], ax

            mov al, '6'
            mov [gs:2 * 4], ax

            mov al, '2'
            mov [gs:2 * 5], ax

            mov al, '6'
            mov [gs:2 * 6], ax

            mov al, '8'
            mov [gs:2 * 7], ax

            pop eax
            ret
        ```

        即可输出学号![1714578543848](image/report_lab4/1714578543848.png)
      * 然后在 `build`文件夹下开始编译、链接、写入、启动。makefile文件内容为

        ```
        ASM_COMPILER = nasm
        C_COMPLIER = gcc
        CXX_COMPLIER = g++
        CXX_COMPLIER_FLAGS = -g -Wall -march=i386 -m32 -nostdlib -fno-builtin -ffreestanding -fno-pic
        LINKER = ld

        SRCDIR = ../src
        RUNDIR = ../run
        BUILDDIR = build
        INCLUDE_PATH = ../include

        CXX_SOURCE += $(wildcard $(SRCDIR)/kernel/*.cpp)
        CXX_OBJ += $(CXX_SOURCE:$(SRCDIR)/kernel/%.cpp=%.o)

        ASM_SOURCE += $(wildcard $(SRCDIR)/utils/*.asm)
        ASM_OBJ += $(ASM_SOURCE:$(SRCDIR)/utils/%.asm=%.o)

        OBJ += $(CXX_OBJ)
        OBJ += $(ASM_OBJ)

        build : mbr.bin bootloader.bin kernel.bin kernel.o
        	dd if=mbr.bin of=$(RUNDIR)/hd.img bs=512 count=1 seek=0 conv=notrunc
        	dd if=bootloader.bin of=$(RUNDIR)/hd.img bs=512 count=5 seek=1 conv=notrunc
        	dd if=kernel.bin of=$(RUNDIR)/hd.img bs=512 count=145 seek=6 conv=notrunc
        # nasm的include path有一个尾随/

        mbr.bin : $(SRCDIR)/boot/mbr.asm
        	$(ASM_COMPILER) -o mbr.bin -f bin -I$(INCLUDE_PATH)/ $(SRCDIR)/boot/mbr.asm

        bootloader.bin : $(SRCDIR)/boot/bootloader.asm 
        	$(ASM_COMPILER) -o bootloader.bin -f bin -I$(INCLUDE_PATH)/ $(SRCDIR)/boot/bootloader.asm

        entry.obj : $(SRCDIR)/boot/entry.asm
        	$(ASM_COMPILER) -o entry.obj -f elf32 $(SRCDIR)/boot/entry.asm

        kernel.bin : entry.obj $(OBJ)
        	$(LINKER) -o kernel.bin -melf_i386 -N entry.obj $(OBJ) -e enter_kernel -Ttext 0x00020000 --oformat binary

        kernel.o : entry.obj $(OBJ)
        	$(LINKER) -o kernel.o -melf_i386 -N entry.obj $(OBJ) -e enter_kernel -Ttext 0x00020000

        $(CXX_OBJ):
        	$(CXX_COMPLIER) $(CXX_COMPLIER_FLAGS) -I$(INCLUDE_PATH) -c $(CXX_SOURCE)

        asm_utils.o : $(SRCDIR)/utils/asm_utils.asm
        	$(ASM_COMPILER) -o asm_utils.o -f elf32 $(SRCDIR)/utils/asm_utils.asm
        clean:
        	rm -f *.o* *.bin 

        run:
        	qemu-system-i386 -hda $(RUNDIR)/hd.img -serial null -parallel stdio -no-reboot

        debug: 
        	qemu-system-i386 -S -s -parallel stdio -hda $(RUNDIR)/hd.img -serial null&
        	@sleep 1
        	gnome-terminal -e "gdb -q -tui -x $(RUNDIR)/gdbinit"
        ```
3. Assignment 3

   1. 复现Example 3

      * 定义中断管理器类定义一个类 `InterruptManager`，其定义放置在 `include/interrupt.h`中

        ```
        #ifndef INTERRUPT_H
        #define INTERRUPT_H

        #include "os_type.h"

        class InterruptManager
        {
        private:
            // IDT起始地址
            uint32 *IDT;

        public:
            InterruptManager();
            // 初始化
            void initialize();
            // 设置中断描述符
            // index   第index个描述符，index=0, 1, ..., 255
            // address 中断处理程序的起始地址
            // DPL     中断描述符的特权级
            void setInterruptDescriptor(uint32 index, uint32 address, byte DPL);
        };

        #endif
        ```

        在 `include/os_type.h`定义了基本的数据类型的别名

        ```
        #ifndef OS_TYPE_H
        #define OS_TYPE_H

        // 类型定义
        typedef unsigned char byte;
        typedef unsigned char uint8;

        typedef unsigned short uint16;
        typedef unsigned short word;

        typedef unsigned int uint32;
        typedef unsigned int uint;
        typedef unsigned int dword;

        #endif
        ```

        首先初始化IDT。`InterruptManager::initialize`先设置IDTR，然后再初始化256个中断描述符

        ```
        void InterruptManager::initialize()
        {
            // 初始化IDT
            IDT = (uint32 *)IDT_START_ADDRESS;
            asm_lidt(IDT_START_ADDRESS, 256 * 8 - 1);

            for (uint i = 0; i < 256; ++i)
            {
                setInterruptDescriptor(i, (uint32)asm_interrupt_empty_handler, 0);
            }
        }
        ```

        IDTR的32位基地址是 `0x8880`，表界限是 `2047`。IDTR的初始化需用到汇编指令 `lidt`，在汇编代码中实现将IDT信息放入IDTR的函数 `asm_lidt`，代码放置在 `src/utils/asm_utils.asm`中

        ```
        ; void asm_lidt(uint32 start, uint16 limit)
        asm_lidt:
            push ebp
            mov ebp, esp
            push eax

            mov eax, [ebp + 4 * 3]
            mov [ASM_IDTR], ax
            mov eax, [ebp + 4 * 2]
            mov [ASM_IDTR + 2], eax
            lidt [ASM_IDTR]

            pop eax
            pop ebp
            ret

        ASM_IDTR dw 0
              dd 0
        ```

        我们将段描述符的设置定义在函数 `InterruptManager::setInterruptDescriptor`中

        ```
        // 设置中断描述符
        // index   第index个描述符，index=0, 1, ..., 255
        // address 中断处理程序的起始地址
        // DPL     中断描述符的特权级
        void InterruptManager::setInterruptDescriptor(uint32 index, uint32 address, byte DPL)
        {
            IDT[index * 2] = (CODE_SELECTOR << 16) | (address & 0xffff);
            IDT[index * 2 + 1] = (address & 0xffff0000) | (0x1 << 15) | (DPL << 13) | (0xe << 8);
        }
        ```
      * 默认的中断处理函数是 `asm_interrupt_empty_handler`，放置在 `src/utils/asm_utils.asm`中

        ```
        ASM_UNHANDLED_INTERRUPT_INFO db 'Unhandled interrupt happened, halt...'
                                     db 0

        ; void asm_unhandled_interrupt()
        asm_unhandled_interrupt:
            cli
            mov esi, ASM_UNHANDLED_INTERRUPT_INFO
            xor ebx, ebx
            mov ah, 0x03
        .output_information:
            cmp byte[esi], 0
            je .end
            mov al, byte[esi]
            mov word[gs:bx], ax
            inc esi
            add ebx, 2
            jmp .output_information
        .end:
            jmp $
        ```

        最后，我们在函数 `src/kernel/setup_kernel.cpp`中定义并初始化中断处理器

        ```
        ... // 头文件的包含

        // 中断管理器
        InterruptManager interruptManager;

        extern "C" void setup_kernel()
        {
            // 中断处理部件
            interruptManager.initialize();
            // 死循环
            asm_halt();
        }
        ```

        在 `include/os_modules.h`中声明这个实例，以便在其他 `cpp`文件中使用

        ```
        #ifndef OS_MODULES_H
        #define OS_MODULES_H

        #include "interrupt.h"

        extern InterruptManager interruptManager;

        #endif
        ```

        常量统一定义在文件 `include/os_constant.h`下

        ```
        #ifndef OS_CONSTANT_H
        #define OS_CONSTANT_H

        #define IDT_START_ADDRESS 0x8880
        #define CODE_SELECTOR 0x20

        #endif
        ```

        使用 `make`编译，再在qemu的debug模式下加载运行

        ```
        make debug
        ```

        在gdb下使用 `x/256gx 0x8880`查看是否放入默认中断描述符![1714631009900](image/report_lab4/1714631009900.png)若出现全为0的情况，是因为默认中断描述符还未放入，先在gdb输入 `c`运行再ctrl+c停止，再进行查看。
      * 初始化IDT后，我们尝试触发除0异常来验证 `asm_unhandled_interrupt`是否可以正常工作，修改 `setup.cpp`

        ```
        #include "asm_utils.h"
        #include "interrupt.h"

        // 中断管理器
        InterruptManager interruptManager;

        extern "C" void setup_kernel()
        {
            // 中断处理部件
            interruptManager.initialize();

            // 尝试触发除0错误
            int a = 1 / 0;

            // 死循环
            asm_halt();
        }
        ```

        编译运行

        ```
        make && make run
        ```

        ![1714631402260](image/report_lab4/1714631402260.png)若此时未能输出以上结果，可能是 `make debug`导致的，先

        ```
        make clean
        ```

        再

        ```
        make && make run
        ```

        即可
   2. 将默认中断处理函数 `asm_interrupt_empty_handler`更改为自定义的中断处理函数。我将默认的中断处理函数更改为字符弹射程序：首先保留 `cli`，`cli`指令作用时禁止中断发生，此处用于关闭中断，然后将默认中断处理函数的打印字符串部分替换成字符弹射程序，注意是32位的。

      ```
      ; void asm_unhandled_interrupt()
      asm_unhandled_interrupt:
          cli ;关闭中断
      .end:

      ;清屏
        mov edi, 0xB8000 ; 显存的起始地址
        mov ecx, 80*25 ; 屏幕总共有 80*25 个字符
        xor eax, eax ; 将要填充的字符和属性（这里用 0 表示空白字符和黑色背景）
        mov ah, 0x07 ; 白底黑字
        rep stosw ; 使用 stosw 指令填充显存

      ;自定义字符弹射（32位
        mov ecx, 0
        mov dh, 2
        mov dl, 0
        mov ah, 0x07
        mov al, 48


      loop:
        call change
        call print_al
        call symmetry
        call delay
        jmp loop

        jmp $

      ; 函数功能：改变数字和颜色
      change:
        add ah, 3
        cmp al, '0'
        jl  set_0
        cmp al, '9'
        jge set_0

        inc al
        ret

        set_0:
          mov al, '0'
        ret ; 

      ; 函数功能：延迟一定时间
      delay:
        pushad
        mov ebx, 20000000 ; 设置需要延迟的时钟周期数
        delay_loop:
        dec ebx ; 浪费1个时钟周期
        jnz delay_loop ; 如果还有剩余时钟周期，则继续浪费
        popad
        ret ; 返回调用者

      print_al:
        pushad
        mov ebx, 0
        add bl, dh
        imul ebx, ebx, 80
        and edx, 0x000000ff  ;dl列数
        add ebx, edx
        imul ebx, ebx, 2
        mov [gs:ebx], ax
        popad
        ret

      symmetry:
        pushad
        sub dh, 24  ;对称位置
        neg dh
        sub dl, 79  
        neg dl

        mov ebx, 0  ;打印字符同print_al
        add bl, dh
        imul ebx, ebx, 80
        and edx, 0x000000ff  ;dl
        add ebx, edx
        imul ebx, ebx, 2
        mov [gs:ebx], ax
        popad
        call pos_change;改变位置
        ret

      pos_change:
        branch1: cmp ecx, 0 ;右下
          jne branch2

          b11: cmp dh, 24  ;行号24
          jne b12
          sub dh, 1
          add dl, 1
          mov ecx, 1 ;右上
          jmp end_1

          b12: cmp dl, 79 ;列号79
          jne b13
          sub dl, 1
          add dh, 1
          mov ecx, 3 ;左下
          jmp end_1

          b13: ;正常
          add dl, 1
          add dh, 1

          end_1:

          jmp end_if

        branch2: cmp ecx, 1 ;右上
          jne branch3

          b21: cmp dh, 0  ;行号0
          jne b22
          add dh, 1
          add dl, 1
          mov ecx, 0 ;右下
          jmp end_2

          b22: cmp dl, 79 ;列号79
          jne b23
          sub dl, 1
          sub dh, 1
          mov ecx, 2 ;左上
          jmp end_2

          b23: ;正常
          add dl, 1
          sub dh, 1

          end_2:
          jmp end_if

        branch3: cmp ecx, 2 ;左上
          jne branch4

          b31: cmp dh, 0  ;行号0
          jne b32
          add dh, 1
          sub dl, 1
          mov ecx, 3 ;左下
          jmp end_3

          b32: cmp dl, 0 ;列号0
          jne b33
          add dl, 1
          sub dh, 1
          mov ecx, 1 ;右上
          jmp end_3

          b33: ;正常
          sub dl, 1
          sub dh, 1
          end_3:
          jmp end_if

        branch4: cmp ecx, 3 ;左下

          b41: cmp dh, 24  ;行号24
          jne b42
          sub dh, 1
          sub dl, 1
          mov ecx, 2 ;左上
          jmp end_4

          b42: cmp dl, 0 ;列号0
          jne b43
          add dl, 1
          add dh, 1
          mov ecx, 0 ;右下
          jmp end_4

          b43: ;正常
          sub dl, 1
          add dh, 1

          end_4:
        end_if:

        ret
      ```

      运行结果如下![1714632047143](https://file+.vscode-resource.vscode-cdn.net/g%3A/gitee/os2024-lab4/homework/22336268%E8%AE%B8%E7%92%9F%E6%A2%B5/report/image/report_lab4/1714632047143.png)
4. Assignment 4

   1. 复现Example 4
      * 我们为中断控制器 `InterruptManager`加入时钟中断相关成员函数和8259A芯片的初始化函数

        ```
        class InterruptManager
        {
        private:
            uint32 *IDT;              // IDT起始地址

            uint32 IRQ0_8259A_MASTER; // 主片中断起始向量号
            uint32 IRQ0_8259A_SLAVE;  // 从片中断起始向量号

        public:
            InterruptManager();
            void initialize();
            // 设置中断描述符
            // index   第index个描述符，index=0, 1, ..., 255
            // address 中断处理程序的起始地址
            // DPL     中断描述符的特权级
            void setInterruptDescriptor(uint32 index, uint32 address, byte DPL);

            // 开启时钟中断
            void enableTimeInterrupt();
            // 禁止时钟中断
            void disableTimeInterrupt();
            // 设置时钟中断处理函数
            void setTimeInterrupt(void *handler);

        private:
            // 初始化8259A芯片
            void initialize8259A();
        };
        ```

        8259A芯片初始化的代码放置在成员函数 `initialize8259A`中，设置了一系列ICW字

        ```
        void InterruptManager::initialize8259A()
        {
            // ICW 1
            asm_out_port(0x20, 0x11);
            asm_out_port(0xa0, 0x11);
            // ICW 2
            IRQ0_8259A_MASTER = 0x20;
            IRQ0_8259A_SLAVE = 0x28;
            asm_out_port(0x21, IRQ0_8259A_MASTER);
            asm_out_port(0xa1, IRQ0_8259A_SLAVE);
            // ICW 3
            asm_out_port(0x21, 4);
            asm_out_port(0xa1, 2);
            // ICW 4
            asm_out_port(0x21, 1);
            asm_out_port(0xa1, 1);

            // OCW 1 屏蔽主片所有中断，但主片的IRQ2需要开启
            asm_out_port(0x21, 0xfb);
            // OCW 1 屏蔽从片所有中断
            asm_out_port(0xa1, 0xff);
        }
        ```

        `asm_out_port`对 `out`指令进行封装，代码放置在 `asm_utils.asm`中

        ```
        ; void asm_out_port(uint16 port, uint8 value)
        asm_out_port:
            push ebp
            mov ebp, esp

            push edx
            push eax

            mov edx, [ebp + 4 * 2] ; port
            mov eax, [ebp + 4 * 3] ; value
            out dx, al

            pop eax
            pop edx
            pop ebp
            ret
        ```

        `asm_in_port`对 `in`指令进行封装，代码放置在 `asm_utils.asm`中

        ```
        ; void asm_in_port(uint16 port, uint8 *value)
        asm_in_port:
            push ebp
            mov ebp, esp

            push edx
            push eax
            push ebx

            xor eax, eax
            mov edx, [ebp + 4 * 2] ; port
            mov ebx, [ebp + 4 * 3] ; *value

            in al, dx
            mov [ebx], al

            pop ebx
            pop eax
            pop edx
            pop ebp
            ret
        ```
      * 封装处理屏幕输出的类 `STDIO`，声明在 `include/stdio.h`

        ```
        #ifndef STDIO_H
        #define STDIO_H

        #include "os_type.h"

        class STDIO
        {
        private:
            uint8 *screen;

        public:
            STDIO();
            // 初始化函数
            void initialize();
            // 打印字符c，颜色color到位置(x,y)
            void print(uint x, uint y, uint8 c, uint8 color);
            // 打印字符c，颜色color到光标位置
            void print(uint8 c, uint8 color);
            // 打印字符c，颜色默认到光标位置
            void print(uint8 c);
            // 移动光标到一维位置
            void moveCursor(uint position);
            // 移动光标到二维位置
            void moveCursor(uint x, uint y);
            // 获取光标位置
            uint getCursor();

        public:
            // 滚屏
            void rollUp();
        };

        #endif
        ```

        实现放置在 `src/kernel/stdio.cpp`。光标处理

        ```
        void STDIO::moveCursor(uint position)
        {
            if (position >= 80 * 25)
            {
                return;
            }

            uint8 temp;

            // 处理高8位
            temp = (position >> 8) & 0xff;
            asm_out_port(0x3d4, 0x0e);
            asm_out_port(0x3d5, temp);

            // 处理低8位
            temp = position & 0xff;
            asm_out_port(0x3d4, 0x0f);
            asm_out_port(0x3d5, temp);
        }

        uint STDIO::getCursor()
        {
            uint pos;
            uint8 temp;

            pos = 0;
            temp = 0;
            // 处理高8位
            asm_out_port(0x3d4, 0x0e);
            asm_in_port(0x3d5, &temp);
            pos = ((uint)temp) << 8;

            // 处理低8位
            asm_out_port(0x3d4, 0x0f);
            asm_in_port(0x3d5, &temp);
            pos = pos | ((uint)temp);

            return pos;
        }
        ```

        `STDIO::print`实现了向光标处写入了字符并移动光标到下一个位置，当字符占满了整个屏幕时，需向上滚屏，实现滚屏的函数是 `STDIO::rollUp`
      * 接下来，我们定义中断处理函数 `c_time_interrupt_handler`。由于我们需要显示中断发生的次数，我们需要在 `src/kernel/interrupt.cpp`中定义一个全局变量来充当计数变量，如下所示

        ```
        int times = 0;
        ```

        中断处理函数 `c_time_interrupt_handler`如下所示

        ```
        // 中断处理函数
        extern "C" void c_time_interrupt_handler()
        {
            // 清空屏幕
            for (int i = 0; i < 80; ++i)
            {
                stdio.print(0, i, ' ', 0x07);
            }

            // 输出中断发生的次数
            ++times;
            char str[] = "interrupt happend: ";
            char number[10];
            int temp = times;

            // 将数字转换为字符串表示
            for(int i = 0; i < 10; ++i ) {
                if(temp) {
                    number[i] = temp % 10 + '0';
                } else {
                    number[i] = '0';
                }
                temp /= 10;
            }

            // 移动光标到(0,0)输出字符
            stdio.moveCursor(0);
            for(int i = 0; str[i]; ++i ) {
                stdio.print(str[i]);
            }

            // 输出中断发生的次数
            for( int i = 9; i > 0; --i ) {
                stdio.print(number[i]);
            }
        }
        ```

        一个完整的时钟中断处理函数如下所示，代码保存在 `asm_utils.asm`中

        ```
        asm_time_interrupt_handler:
            pushad

            nop ; 否则断点打不上去
            ; 发送EOI消息，否则下一次中断不发生
            mov al, 0x20
            out 0x20, al
            out 0xa0, al

            call c_time_interrupt_handler

            popad
            iret
        ```
      * 设置时钟中断的中断描述符

        ```
        void InterruptManager::setTimeInterrupt(void *handler)
        {
            setInterruptDescriptor(IRQ0_8259A_MASTER, (uint32)handler, 0);
        }
        ```

        封装开启和关闭时钟中断的函数

        ```
        void InterruptManager::enableTimeInterrupt()
        {
            uint8 value;
            // 读入主片OCW
            asm_in_port(0x21, &value);
            // 开启主片时钟中断，置0开启
            value = value & 0xfe;
            asm_out_port(0x21, value);
        }

        void InterruptManager::disableTimeInterrupt()
        {
            uint8 value;
            asm_in_port(0x21, &value);
            // 关闭时钟中断，置1关闭
            value = value | 0x01;
            asm_out_port(0x21, value);
        }
        ```

        我们在 `setup_kernel`中定义 `STDIO`的实例 `stdio`，最后初始化内核的组件，然后开启时钟中断和开中断

        ```
        extern "C" void setup_kernel()
        {
            // 中断处理部件
            interruptManager.initialize();
            // 屏幕IO处理部件
            stdio.initialize();
            interruptManager.enableTimeInterrupt();
            interruptManager.setTimeInterrupt((void *)asm_time_interrupt_handler);
            asm_enable_interrupt();
            asm_halt();
        }
        ```

        在 `include/os_modules.h`声明这个实例

        ```
        #ifndef OS_MODULES_H
        #define OS_MODULES_H

        #include "interrupt.h"

        extern InterruptManager interruptManager;
        extern STDIO stdio;

        #endif
        ```

        开中断指令被封装在函数 `asm_enable_interrupt`中

        ```
        ; void asm_enable_interrupt()
        asm_enable_interrupt:
            sti
            ret
        ```

        编译运行代码

        ```
        make && make run
        ```

        运行结果如下![1714637012997](image/report_lab4/1714637012997.png)
   2. 跑马灯实现
      * 为实现跑马灯可直接对中断处理函数 `c_time_interrupt_handler`进行修改

        ```
        extern "C" void c_time_interrupt_handler()
        {
            // 清空屏幕
            for (int i = 0; i < 80; ++i)
            {
                stdio.print(0, i, ' ', 0x00);
                stdio.print(1, i, ' ', 0x00);
            }

            // 输出中断发生的次数
            ++times;
            char str[] = "interrupt happend: ";
            char number[10];
            int temp = times;

            // 将数字转换为字符串表示
            for(int i = 0; i < 10; ++i ) {
                if(temp) {
                    number[i] = temp % 10 + '0';
                } else {
                    number[i] = '0';
                }
                temp /= 10;
            }

            // 移动光标到(0,0)输出字符
            stdio.moveCursor(0);
            for(int i = 0; str[i]; ++i ) {
                stdio.print(str[i]);
            }

            // 输出中断发生的次数
            for( int i = 9; i > 0; --i ) {
                stdio.print(number[i]);
            }

            //my string
            char str_my[] = "22336268xujingfan";
            //移动光标
            int slow_times = times/2;
            int pos = slow_times % 63 + 80;
            stdio.moveCursor(pos);


            for(int i = 0; str_my[i]; ++i) {
            	//跑马灯
            	int colour = (pos + i)*3 % 0xdb;
            	stdio.print(str_my[i],colour);
            }
        }
        ```

        我的目标是实现第一行显示累计的中断次数，第二行跑马灯显示自己的学号和英文名。因为时钟中断每个时钟周期调用一次中断处理函数，所以每次中断处理首先将显存第一二行之前打印的内容进行清屏。清屏的办法是用黑底黑字字符直接填充前两行。清屏后在第一行输出 `interrupt happend: 中断次数`，第二行打印学号和名字。
      * 因为每个时钟周期移动一次光标的闪烁速度太快，所以改为每两个时钟周期移动一次，移动到行末尾时恢复到行首。

        ```
            //my string
            char str_my[] = "22336268xujingfan";
            //移动光标
            int slow_times = times/2;
            int pos = slow_times % 63 + 80;
            stdio.moveCursor(pos);
        ```
      * 颜色改变通过以下代码实现，一行的每个位置对应固定颜色，每个相邻字符颜色跨度设定为 `0x03`，上限不超过 `0xdb`，这些参数可依照自己喜好设置。

        ```
        int colour = (pos + i)*3 % 0xdb;
        ```

        运行效果为![1714638824165](image/report_lab4/1714638824165.png)

包括：主要工具安装使用过程及截图结果、程序过程中的操作步骤、测试数据、输入及输出说明、遇到的问题及解决情况、关键功能或操作的截图结果。不得抄袭，否则按作弊处理。

## 实验总结

（此部分需补充完整）

完成Assignment 1时，我复现了一个简单的示例，实践了如何在C和汇编语言之间进行混合编程。通过学习具体的代码，我深入理解了C代码调用汇编函数和汇编代码调用C函数的语法和原理。在学习理解 `extern`和 `global`关键字的过程中，复习了C和C++的编译规则，也学习了代码由编译到汇编到链接为可执行文件的过程。在构建示例的过程中，我还学习并使用了 `make`工具，简化了项目的构建和管理流程，并且深刻体会到了 `make`构建项目的好处。

在Assignment 2中，我学习了C/C++项目的组织结构，也能够体会其好处。并且立即使用了Assignment 1中学习的混合编程的方法，使用C/C++来编写内核。

在Assignment 3中，复现Example 3初始化IDT，通过确定IDT的地址、定义中断默认处理函数、初始化256个中断描述符，三步完成了IDT初始化。自定义中断处理函数时，我考虑到将中断处理函数改为打印学号姓名之类的程序实操起来只要修改一下字符串即可，动手性太低，所以我将默认的中断处理函数更改为字符弹射程序，这样一触发中断就会进行字符弹射。

在完成Assignment 3的过程中遇到了两个小卡顿都在同学的帮助下顺利解决，一是使用gdb查看是否已经放入默认中断描述符时，我刚开始在gdb中使用指令 `x/256gx 0x8880`显示全为0，原因是此时程序还未运行，所以中断描述符还未放入，使用指令 `c`搭配快捷键ctrl+c即可让程序执行和暂停，再查看即可。还有查看完毕后 `make && make run`编译执行打开qemu界面没有打印 `Unhandled interrupt happened, halt...`，我怀疑是受到前一步打开gdb查看的影响，不过还未找到确切原因。最后通过 `make clean`清除编译链接出的文件，重新 `make && make run`编译运行解决。

Assignment 4要求我使用C语言来实现时钟中断处理，并在屏幕的第一行实现一个跑马灯效果。实操之前看到老师给的示例效果十分酷炫，我实在压力山大，很是为此苦恼了一段时间。但实际动手操作之后发现难度并没有我想象中那么大，并且和朋友交流之下发现了跑马灯还有多种不同的实现方式，可以呈现很多不同的效果，我按照自己的想法实现了我所想要的效果。

在进行这些实验的过程中，我越发体会到知识犹如冰山，露出海面的仅仅是冰山一角，隐于此之下的是更加庞大而深入的内容。完成实验之后我大体知道了实验应该怎么做，但为什么这么做，与此相关的知识是什么还很懵懂，越往下探索发现越多，无知之处也越多。果然我所知尚浅，往后还需努力。

每人必需写一段，文字不少于500字，可以写心得体会、问题讨论与思考、新的设想、感言总结或提出建议等等。不得抄袭，否则按作弊处理。

## 参考文献

（如有要列出，包括网上资源）

[汇编指令CLI/STI_sti汇编-CSDN博客](https://blog.csdn.net/wyyy2088511/article/details/118890498?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522171463685716800178589569%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=171463685716800178589569&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduend~default-1-118890498-null-null.142^v100^pc_search_result_base1&utm_term=cli%E6%B1%87%E7%BC%96%E6%8C%87%E4%BB%A4&spm=1018.2226.3001.4187)

[Linux常用命令——rm 命令_linux rm-CSDN博客](https://blog.csdn.net/redrose2100/article/details/134700870?spm=1001.2014.3001.5506)

[【Linux取经路】基础开发工具——make_make工具-CSDN博客](https://blog.csdn.net/weixin_63115236/article/details/131740281?spm=1001.2014.3001.5506)

[支持硬件输入输出的IN指令和OUT指令及测试输入和输出程序-CSDN博客](https://blog.csdn.net/m0_61961937/article/details/127216044?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522171463530616800222827572%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=171463530616800222827572&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~top_click~default-1-127216044-null-null.142^v100^pc_search_result_base1&utm_term=out%E6%8C%87%E4%BB%A4&spm=1018.2226.3001.4187)

[SYSU-2021-Spring-Operating-System: 中山大学2021学年春季操作系统课程 - Gitee.com](https://gitee.com/guifeng/sysu-2021-spring-operating-system/tree/main/lab4#cc%E5%92%8C%E6%B1%87%E7%BC%96%E6%B7%B7%E5%90%88%E7%BC%96%E7%A8%8B)
