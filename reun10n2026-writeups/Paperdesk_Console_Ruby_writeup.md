# paperdesk console (ruby)

Misc, hard, 500 pts. Ruby sandbox escape, same family as the JS and python ones.

Flag: `rectf26{ba9bfc829fe1da1c7672de04bd40f48c}`

## What it is

A one-line Ruby console over nc. The filter blocks method names as whole words so `system` and `exec` and `send` and `public_send` and `method` and `call` and `File` and `IO` and the usual stuff and the flag's at `/flag`.

```
paperdesk console 1.1 (ruby 3.3.14)
One expression per line.
```

## Confirming the filter is text-based

```
puts 'system'       -> blocked
puts 'sys' + 'tem'  -> prints "system"
```

So it scans the raw input text and if the banned bytes aren't literally there it doesn't see it, even though Ruby builds the real string at runtime.

## The two gaps

The filter goes after method names but there's a command-exec syntax it forgot. Ruby has a few ways to run a shell command:

- `` `cmd` `` (backticks) -> blocked
- `system`, `exec`, `spawn` -> blocked
- `%x[cmd]` -> NOT blocked

`%x[...]` is the percent-literal form of backticks. It's not a named method so the name-based filter misses it completely and it does `#{}` interpolation just like backticks.

Then the other gap, `cat` and `flag` got blocked as substrings too. But since `%x[...]` interpolates `#{}` before the shell sees the string, I can build the path from pieces inside the interpolation. And `cat` was blocked so I used `tac` (prints the file reversed by line, which for a one-line flag is identical).

## Payload

```
%x[tac #{'/fl'+'ag'}]
```

The raw line never contains `flag` (`'/fl'+'ag'`) and uses `tac` not `cat`. At runtime Ruby builds `/flag` and the shell runs `tac /flag`.

```
> %x[tac #{'/fl'+'ag'}]
"rectf26{ba9bfc829fe1da1c7672de04bd40f48c}\n"
```

From the shell as a one-liner:

```bash
echo "%x[tac #{'/fl'+'ag'}]" | nc chall.ctf.onl 33941
```

Flag: `rectf26{ba9bfc829fe1da1c7672de04bd40f48c}`

## Notes

Same core lesson as the other consoles since a text blocklist blocks bytes not behaviour and runtime string building walks right past it. The extra bit here was finding the exec syntax (`%x`) the blocklist didn't cover because a language usually has more than one way to run a command.
