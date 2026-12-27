# Licence Checker

RE, easy, 100 pts. This was my first ever RE challenge so even though it's "easy" it took me a while, mostly just learning the tools.

Flag: `rectf26{x0r_15_n0t_3ncrypt10n}`

## What they gave me

Just a `checker` binary and a README that says it's a licence checker and you run it with a key and it tells you if it's valid. The key isn't stored as plaintext so `strings` won't just hand it over. The README also says it's "not stripped" which turned out to be the most useful line in the whole thing.

## Getting my bearings

First thing, `file ./checker`:

```
checker: ELF 64-bit LSB pie executable, x86-64, dynamically linked, not stripped
```

Not stripped means all the function and variable names are still in there so I don't have to guess what anything is and it's compiled with GCC 15.2.

I wasted a bit of time at the start installing `lichen` because I searched "licence checker tool" but turns out that reads the open-source licences of Go dependencies and has nothing to do with a licence key so wrong tool completely. I also fought with Kali apt throwing 404s installing gdb (fixed with `apt update` first since the package index was stale). So before I even looked at the binary I'd burned some time on setup.

## Static analysis in radare2

Dumped all the strings and symbols with `izz`. The interesting ones:

Strings in rodata, the prompt `paperdesk licence checker 1.0` and `invalid licence key` and `valid. this copy is registered to: %s`, plus a magic looking thing `PDKEYv1`.

Symbols (these survived because not stripped): `table_id`, `licence_enc`, `flag_enc`, `decode`, `main`. That's basically the map since there's an encoded licence and an encoded flag and a decode function.

The imports told me how it runs. It uses `fgets` from stdin then `strcspn` to strip the newline then `strcmp` to compare. So it reads the key and strips the newline and compares to the decoded licence then prints the success line.

I tried to dump `sym.licence_enc` directly but r2 kept saying invalid address. The fix was just to pull the real addresses from `is` first instead of guessing the flag names:

```
table_id     @ 0x2010, 8 bytes   -> PDKEYv1
licence_enc  @ 0x2020, 16 bytes
flag_enc     @ 0x2030, 31 bytes
```

Then `px` the bytes:

```
licence_enc : 34 6a 2e 69 38 6a 6a 31 05 3b 39 39 69 29 29 00   (15 + null)
flag_enc    : 45 52 54 43 51 05 01 4c 4f 07 45 68 06 02 68 59
              07 43 68 04 59 54 45 4e 47 43 06 07 59 4a 00      (30 + null)
```

## The decode function

Looked at `decode` and it's just a XOR loop:

```c
void decode(const char *in, unsigned char key, char *out, size_t len) {
    for (size_t i = 0; i < len; i++)
        out[i] = in[i] ^ key;
    out[len] = 0;
}
```

The key is the second argument and it's a single byte. I got confused for a bit thinking it was the first arg but checking how `main` calls it sorted it out. `main` does two calls:

```
decode(licence_enc, 0x5a, buf, 15)   -> the real licence, compared to my input
decode(flag_enc,    0x37, buf2, 30)  -> the flag, printed after you get in
```

Both keys are just sitting there in `main` as `mov esi, 0x5a` and `mov esi, 0x37`. So it's single-byte XOR but with a different key each.

That `PDKEYv1` thing I thought was the key? Red herring, it's `table_id` and nothing in the decode path actually uses it. I even tried XORing against it by hand early on and got garbage, which is what threw me.

## Solve

Since it's just XOR, the same operation reverses it:

```python
licence_enc = bytes.fromhex("346a2e69386a6a31053b3939692929")
flag_enc    = bytes.fromhex("455254435105014c4f074568060268590743680459544" "54e4743060758594a")

print(bytes(b ^ 0x5a for b in licence_enc).decode())  # n0t3b00k_acc3ss
print(bytes(b ^ 0x37 for b in flag_enc).decode())      # the flag
```

licence comes out `n0t3b00k_acc3ss` (the password you type) and flag comes out `rectf26{x0r_15_n0t_3ncrypt10n}`.

You don't even need the licence really since the flag is sitting in the binary the whole time and the licence is just the gate. But I confirmed it end to end with `echo "n0t3b00k_acc3ss" | ./checker` and it printed the flag.

Flag: `rectf26{x0r_15_n0t_3ncrypt10n}`

## Notes

The flag text is basically the whole lesson because XOR is not encryption and "not plaintext" doesn't mean safe.
