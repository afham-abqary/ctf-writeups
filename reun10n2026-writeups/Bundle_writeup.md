# Bundle

Misc, easy, 100 pts. Literally the easiest one in the whole event.

Flag: `rectf26{z1p_crypt0_15_n0t_3ncrypt10n}`

## What they gave me

A password-protected zip (`bundle.zip`) and a `candidates.txt` with 12 passwords in it and that's it. You just keep trying passwords from the list until one opens the zip then read the flag out of the file inside.

## Doing it

First off, zip encrypts the file contents but not the file list so you can see what's inside without the password:

```
$ unzip -l bundle.zip
  manifest.txt
  flag.txt
```

So `flag.txt` is obviously what I want and `manifest.txt` is just filler.

Then just loop the 12 candidates against it. I used a quick python zipfile loop but `unzip -P` in a bash loop works the same:

```bash
while read -r pw; do
  unzip -o -P "$pw" bundle.zip -d out >/dev/null 2>&1 && echo "got it: $pw" && break
done < candidates.txt
cat out/flag.txt
```

Second word in the list hit, which was `sunflower7`. Opened it and:

```
rectf26{z1p_crypt0_15_n0t_3ncrypt10n}
```

If the list was bigger you'd just point `fcrackzip -u -D -p candidates.txt bundle.zip` or `zip2john` + john at it but for 12 words a loop is enough since there's no point pulling out hashcat.

Flag: `rectf26{z1p_crypt0_15_n0t_3ncrypt10n}`

## Notes

Same joke as Licence Checker basically since old zip crypto is weak and a guessable password makes it instant. "zip crypto is not encryption."
