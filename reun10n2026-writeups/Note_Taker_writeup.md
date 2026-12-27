# Note Taker

Pwn, easy, 100 pts, my first pwn one and it's a ret2win.

Flag: `rectf26{b45be921e1a96b6e93fb36e14a5591aa}`

## What it is

A little service that asks for a note (max 64 chars) and you send a line and it echoes it back over nc. Classic ret2win, which from what I gather is the hello-world of binary exploitation.

## checksec first

```
Arch:   amd64
RELRO:  Partial
Stack:  No canary found
NX:     enabled
PIE:    No PIE (0x400000)
```

This is basically the whole plan. No canary means I can overflow past the saved return address without tripping anything. No PIE means fixed addresses so `win()` is at a known spot (`0x401276`) and I don't need to leak anything. NX means I can't just drop shellcode on the stack and have to reuse code that's already there, which is exactly what ret2win does.

## The win function

There's a `win()` at `0x401276` that opens `/flag` and reads it with fgets and prints it with fputs then calls `exit(0)`. So I don't even need a shell since I just make the program jump into `win()` and it prints the flag itself.

## Offset

The note buffer is 64 bytes at `rbp-0x40` so to reach the saved return address it's 64 + 8 (saved rbp) = 72 bytes. The "max 64 chars" in the prompt is just text since the actual read takes more (otherwise the challenge wouldn't be called ret2win). You can confirm the 72 with a cyclic pattern if you don't trust it.

## The one annoying bit, alignment

`win()` calls libc functions (fopen, fgets, fputs, exit) and those use movaps which crashes if the stack isn't 16-byte aligned. If you jump straight into win the stack ends up misaligned and it segfaults inside libc. The fix is to stick one extra `ret` gadget before win in the payload since that shifts the stack by 8 and fixes the alignment.

## Payload

```python
from pwn import *
e = ELF('./ret2win')
WIN = 0x401276
RET = next(e.search(b'\xc3'))   # any ret byte, for alignment
p = remote('chall.ctf.onl', 33846)
p.recvuntil(b':')
p.send(b'A'*72 + p64(RET) + p64(WIN))
p.interactive()
```

Ran it and it printed the flag then dropped (the EOF at the end is just win calling exit):

```
saved: AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA@
rectf26{b45be921e1a96b6e93fb36e14a5591aa}
```

Flag: `rectf26{b45be921e1a96b6e93fb36e14a5591aa}`

## Notes

The checksec output really is the attack plan for these since no canary + no PIE + a win function = ret2win. The movaps alignment thing is the one gotcha that got me and it's worth remembering for next time.
