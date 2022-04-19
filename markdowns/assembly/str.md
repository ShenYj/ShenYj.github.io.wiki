# str指令

往内存中写入数据， store register 指令，将数据从寄存器中读出来, 存到内存中

格式: `STR 寄存器 <存储器地址>`

> str指令与ldr指令的参数顺序是一致的，左侧放寄存器，右侧是存储器地址，但是str是由左向右执行； arm汇编中寄存器始终放在中间位置

- e.g.

    ```assembly
    str w0, [w1]
    ```

## stur

与ldr、ldur类似，立即数为负值是使用 stur
