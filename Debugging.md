
# Basic GDB commands

Some important commands:

```shell
set dissasembly-flavor intel
break main (b main)
run (r)
continue (c)
next (n)
step (s)
print varName (p varName)
examine/s 0x402004 (x)
```
The format to use examine is `x / [FORMAT] [ADDRESS]`
Some important formats for examine:
```x/i $rip   - It Examines /i (instruction) at $rip register 
x/4gx $rsp - It examines /4gx (4 giant words, in hex) 4 top items on the stack
x/20wx 0x3425432 - It examines 20 words in hex at the address
```


# PwnDBG

## The `pwndbg` Dashboard

As soon as you `run` your program and hit a breakpoint, your `gdb` window will split into several sections.

1. **Registers:**
    
    - **What it is:** A live feed of all the CPU registers.
    - **Why you care:** You can watch `$RIP` (the instruction pointer) and `$RSP` (the stack pointer) change with every step. When you pwn something, you will see `$RIP` turn bright red, filled with your 'A's (`0x41414141`).
    
2. **Disassembly:**
    
    - **What it is:** The assembly code at `$RIP`. It shows you the _exact_ instruction the CPU is about to run.
    - **Why you care:** You can see _precisely_ what the C code is doing "under the hood." You'll see the `call`, `push`, `mov`, and `ret` instructions we talked about.
    
3. **Stack:**
    
    - **What it is:** A live view of the top of the stack (where `$RSP` is pointing).
    - **Why you care:** This is your main screen. You will _visually watch_ your 'A's fill this area and "climb up" towards the saved return address.
    
4. **Backtrace:**
    
    - **What it is:** The "call stack." It shows which function called which function. (e.g., `main()` -> `vulnerable_function()`).
    - **Why you care:** It helps you keep track of where you are in the program.

---

## Your "Pwn" Commands (The `pwndbg` Magic)

`pwndbg` adds new commands that are _specifically_ for exploit development. These are your new "power tools."

### `vmmap` (The Map)

- **Command:** `vmmap`
- **What it does:** Shows you the **Virtual Memory Map**. This is the layout of your program in memory. It shows you:
    
    - Where the program's code is (called `vuln` or similar).
    - Where the **stack** is.
    - Where the **heap** is.
    - Where libraries (like `libc`) are.

- **Why you care:** It shows you the **permissions**. You'll see the stack is `rw-` (Read, Write), but _not_ `x` (Execute). This tells you that you can't just put shellcode on the stack and jump to it (this is the `NX` defense we talked about).

### `telescope` (The Microscope)

- **Command:** `telescope $rsp 20` (or just `stack 20`)
- **What it does:** A much more powerful version of the dashboard's stack view. It shows you `20` lines of memory starting from the stack pointer (`$RSP`).
- **Why you care:** It's how you "look" at memory. It's better than the basic `x` command because it tries to be helpful, showing you if a value is a pointer to a string or to another part of the code.

### `pattern` (The Measuring Tape)

> [!NOTE] Note
> With pwntools, pattern is known as "cyclic"
> - To create a string: `cyclic 100`
> - To find an offset: `cyclic -l 0x41624141`

This is the most important tool for your first exploit. You need to know _exactly_ how many 'A's to send to overwrite `$RIP`. Is it 72? 80? 112? You don't guess. You _measure_.

**Step 1: `pattern create [number]`**

- **Command:** `pattern create 100` (in your regular terminal, _not_ in `gdb`).
- **What it does:** It generates a _unique_, non-repeating string of 100 characters.
    - **Output:** `Aa0Aa1Aa2Aa3Aa4Aa5Aa6Aa7Aa8Aa9Ab0Ab1...`
- **Why you care:** When you crash the program with this string, the value in `$RIP` (e.g., `0x61624134`) is _unique_.

**Step 2: `pattern offset [value]`**

- **Command:** `pattern offset 0x61624134` (inside `gdb`, _after_ the crash).
- **What it does:** It takes the unique value that's now in `$RIP` and tells you _exactly_ where in the original pattern it came from.
    - **Output:** `Pattern offset 72`
- **Why you care:** This is your **golden number**. It tells you that you need _exactly_ 72 bytes of "junk" to fill the buffer, and the _next_ bytes you send will be the new `$RIP`.

---
### `checksec`: The Security Check

- **Command:** `checksec`
- **What it does:** Tells you what defenses are on in the program.
- **Why you care:**
    - **Canary:** If `on`, you have a "stack cookie" to defeat. (Ours is `off` because of `-fno-stack-protector`).
    - **NX:** If `on`, you _cannot_ run shellcode on the stack. (This is when you learn `ROP`).
    - **PIE:** If `on`, the program's addresses are random. (Ours is `off` because of `-no-pie`).

---

### CheatSheet 

| **GDB "Engine" Commands**       | **pwndbg "Dashboard" Commands**                        |
| ------------------------------- | ------------------------------------------------------ |
| `b [func/line]`- Set breakpoint | `vmmap` - View memory layout and permissions           |
| `r` - Run the program           | `stack 20` - View the stack with context               |
| `c` - Continue                  | `telescope [addr] 20` - View any memory with context   |
| `n` - Next (step over)          | `pattern offset [val]` - Find your magic offset number |
| `s` - Step (step into)          | `checksec` - See what defenses are enabled             |
| `p [var]` - Print variable      | `pattern create [num]` - (Use in your terminal)        |
