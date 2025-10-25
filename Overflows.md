
# Important points to consider

Let's say I have got hold of a program by buffer overflow, this is the program

```C
// in main()...
// CPU is here (e.g., at 0x401150)
vuln_func(); 
// CPU will go here next (e.g., at 0x401155)
printf("Exiting...");
```

At the address ``0x401150``, the CPU sees the instruction : `call vuln_func`

The `call` instructions does two critical things:
	1- Pushes the Return Address: The CPU looks at `$RIP`, which is pointing to the next instruction (`0x401155`). It pushes this address onto the stack. This is the "bookmark" so the CPU knows where to go back to when `vuln_func` is done.
	2- Jumps: The CPU changes `$RIP` to the address of `vuln_func` (e.g., `0x401120`) and starts running code from there.

Now we are inside the `vuln_func`. The first few assembly instructions are called the *Function Prologue*:

```asm
; We are at 0x401120 (start of vulnerable_function)
push rbp        ; 1. Save main()'s base pointer on the stack
mov  rbp, rsp   ; 2. Set our *new* base pointer to the current stack top
sub  rsp, 0x40  ; 3. Make space (64 bytes) for local variables (char buffer[64])
```

Now let's visualize its stack, 

| Address             | Contents             | Description                                            |
| :------------------ | :------------------- | :----------------------------------------------------- |
| `0x7fffffffdc38`    | `0x0000000000401155` | **Return Address (Bookmark to `main`)** <== The Target |
| `0x7fffffffdc30`    | `0x00007fffffffdc50` | Saved `$RBP` (Anchor for `main)                        |
| `...`               | `...`                | ...                                                    |
| `0x7fffffffdcf0`    | `char buffer[64]`    | Start of your 64-byte local variable                   |
| `...`               | `...`                | ...                                                    |
| `0x7fffffffdcb0`    | (End of buffer)      | `$RSP` (Stack Pointer) is here                         |
| **[Low Addresses]** |                      |                                                        |
_Notice the stack grows DOWN (from `...dc38` to `...dcb0`)._

Now, the `gets(buffer);` line runs. You type 100 'A's.

- The first 64 'A's fill your `buffer`.
- The 65th 'A' through 72nd 'A' **overwrite the Saved `$RBP`**. You just destroyed `main`'s anchor.
- The 73rd 'A' through 80th 'A' **overwrite the Return Address**.

#### Note
65-72 overwrites the `$RBP and then 73-80 overwrites the `$RIP`

The stack now looks like this:

| **Address**         | **Contents**         | **Description**                      |
| ------------------- | -------------------- | ------------------------------------ |
| `0x7fffffffdc38`    | `0x4141414141414141` | **Return Address (NOW PWNED)**       |
| `0x7fffffffdc30`    | `0x4141414141414141` | **Saved `$RBP` (NOW PWNED)**         |
| `...`               | `0x41414141...`      | Your buffer, completely full of 'A's |
| `0x7fffffffdcb0`    | `0x4141...`          |                                      |
| **[LOW ADDRESSES]** |                      |                                      |
```hex
A = 0x41
```

Now, the `vuln_func` finishes. Now the CPU runs the **Function Epilogue** (usually `leave` and `ret`)

1- `leave`: This instruction "cleans up" the stack frame.
2- `ret`:  The `ret` instruction pops the top value off the stack and puts it directly into `$RIP`

The CPU looks at the stack. It sees ``0x4141414141414141``. It pops that value into `$RIP`.

Now, the CPU's bookmark (`$RIP`) is `0x4141414141414141`. The CPU tries to go to that memory address to fetch the next instruction. That address is invalid, so...

`Segmentation fault`

It isn't just crashed, we've hijacked the control flow. We told the CPU where to go.


