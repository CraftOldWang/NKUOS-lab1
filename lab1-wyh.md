## 练习1：理解内核启动中的程序入口操作
### 要求
阅读 kern/init/entry.S 内容代码，结合操作系统内核启动流程，说明指令 la sp, bootstacktop 完成了什么操作，目的是什么？ tail kern_init 完成了什么操作，目的是什么？


### 解答
`la sp, bootstacktop` 把启动阶段用的栈帧顶部的地址放到寄存器 sp 中，让内核代码在启动阶段也有临时的栈可以用。栈帧位于数据段是因为启动阶段没有动态分配和 MMU 支持。
`tail kern_init` 进行尾调用跳转，不返回，直接跳转到 kern_init 的入口地址继续执行。用于把控制权限由 OpenSBI 交给操作系统内核。

## 练习2: 使用 GDB 验证启动流程

### 要求

为了熟悉使用 QEMU 和 GDB 的调试方法，请使用 GDB 跟踪 QEMU 模拟的 RISC-V 从加电开始，直到执行内核第一条指令（跳转到 0x80200000）的整个过程。通过调试，请思考并回答：RISC-V 硬件加电后最初执行的几条指令位于什么地址？它们主要完成了哪些功能？请在报告中简要记录你的调试过程、观察结果和问题的答案。

### 过程与解答

```text
(gdb) x/10i $pc
=> 0x1000:      auipc   t0,0x0
   0x1004:      addi    a1, t0,32
   0x1008:      csrr    a0, mhartid
   0x100c:      ld      t0,24 (t0)
   0x1010:      jr      t0
   0x1014:      unimp
   0x1016:      unimp
   0x1018:      unimp
   0x101a:      0x8000
   0x101c:      unimp
```
最初执行的几条指令位于 0x1000 处，其中 `csrr a0, mhartid` 读取 CPU 核心 ID (mhartid) 到 a0，用于多核初始化或者判断当前 CPU 是哪一个。其余代码主要是为了跳转到地址 `0x80000000`，以及用 a0 a1 进行传参。
```text
(gdb) x/1gx $t0+24
0x1018: 0x0000000080000000
```

跳转到 `0x80000000` 后，OpenSBI 开始进行主初始化，执行大段代码，最后跳转到 `0x80200000` 将控制权转移给内核。

```text
(gdb) b *0x80200000
Breakpoint 1 at 0x80200000: file kern/init/entry.S, line 7.
(gdb) c
Continuing.

Breakpoint 1, kern_entry () at kern/init/entry.S:7
7           la sp, bootstacktop
(gdb) x/10i $pc
=> 0x80200000 <kern_entry>:     auipc   sp,0x3
   0x80200004 <kern_entry+4>:   mv      sp,sp
   0x80200008 <kern_entry+8>:
    j   0x8020000a <kern_init>
   0x8020000a <kern_init>:      auipc   a0,0x3
   0x8020000e <kern_init+4>:    addi    a0,a0,-2
   0x80200012 <kern_init+8>:    auipc   a2,0x3
   0x80200016 <kern_init+12>:   addi    a2,a2,-10
   0x8020001a <kern_init+16>:   addi    sp,sp,-16
   0x8020001c <kern_init+18>:   li      a1,0
   0x8020001e <kern_init+20>:   sub     a2,a2,a0
```
###  遇到的问题
`watch *0x80200000` 并未触发：
尝试使用 `watch *0x80200000` 和 `c` 试图查看 SBI 主初始化过程中，在哪里进行了内核代码的加载，但是这样做，会直接运行到内核代码 `(THU.CST) os is loading ...`。
原因：
这是因为我们在用 qemu 模拟，而不是真的在用 riscv 的设备，在启动的时候，内核已经被放到 0x8020000 了，因此没有加载过程，该处内存未被写入，不会触发 watch 断点。

可以看到，pc 还在复位位置时，模拟的内存中的 0x80200000 位置已经有内容了。
```text
(gdb) i r pc
pc             0x1000   0x1000

(gdb) x/10i 0x80200000
   0x80200000 <kern_entry>:     auipc   sp, 0x3
   0x80200004 <kern_entry+4>:   mv      sp, sp
   0x80200008 <kern_entry+8>:
    j   0x8020000a <kern_init>
   0x8020000a <kern_init>:      auipc   a0,0x3
   0x8020000e <kern_init+4>:    addi    a0, a0,-2
   0x80200012 <kern_init+8>:    auipc   a2,0x3
   0x80200016 <kern_init+12>:   addi    a2, a2,-10
   0x8020001a <kern_init+16>:   addi    sp, sp,-16
   0x8020001c <kern_init+18>:   li      a1,0
   0x8020001e <kern_init+20>:   sub     a2, a2, a0
```
也许可以进行某些设置让 OpenSBI 而不是 qemu 来完成内核加载。
