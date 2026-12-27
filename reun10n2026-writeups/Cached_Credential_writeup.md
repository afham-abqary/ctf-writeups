# Cached Credential

Crypto / password cracking, medium, 250 pts.

Flag / answer: `rectf26{monkeydragon}`

## What they gave me

Three files, `hashes.txt` (one account from a DC's cache) and `words.txt` (top 500 of rockyou) and a README. The README says the password is two words from that list stuck together with no separator and the hash is NTLM (hashcat `-m 1000`, john `--format=nt`).

I saw words.txt and instantly knew it was a password cracking one.

## The hash

hashes.txt was one line in pwdump/SAM format:

```
svc-field:1002:aad3b435b51404eeaad3b435b51404ee:e34f0031dacd2fffb522000d3955b748:::
```

The format is `user:RID:LM:NT:::`. The LM part `aad3b435b51404ee...` is the well-known "no LM hash" value so I ignore it and go for the NT hash, which is the 4th field:

```
e34f0031dacd2fffb522000d3955b748
```

## Cracking it

NTLM is just `MD4(password as UTF-16-LE)` with no salt so a dictionary attack is trivial. The README said two words from the list concatenated so I need to try every word1+word2 combo (both orders), which is 500x500 = ~250k and that's nothing.

I asked deepseek to write me a python script that does the NTLM hashing and brute forces the two-word combos. One catch, modern python's hashlib dropped MD4 so it uses pycryptodome's MD4 (with a pure-python MD4 fallback). Ran it:

```
python .\hash_compare.py e34f0031dacd2fffb522000d3955b748 words.txt
...
[+] FOUND!
    Password : 'monkeydragon'
    Tried    : 12970
```

So it's `monkey` + `dragon` = `monkeydragon`, found at attempt 12970.

The clean/intended way is probably hashcat's combinator attack since that does exactly the two-word thing:

```bash
hashcat -m 1000 -a 1 e34f0031dacd2fffb522000d3955b748 words.txt words.txt
```

`-a 1` glues every word from list1 with every word from list2 and the same list twice gives all pairs. On a GPU it's instant. But the python version was better for actually seeing what NTLM is.

Answer: `rectf26{monkeydragon}`

## Notes

Recognising the pwdump format and knowing the 4th field is the NT hash (and that `aad3b435...` LM means ignore the LM half). NTLM being unsalted MD4 is why these crack so fast.
