# flowbench

Web, medium, 250 pts.

Flag: `rectf26{631076db4035875aacda7d0eaa34dfe7}`

## What it is

An internal node-editor service. When you save a component it "validates" it, which means the server compiles and runs your code. Server header said `flowbench/1.2.0 Python/3.12.16` so it's a python backend. The description also dangles that validation is "open to the internal network only" but that turned out to be a red herring (more on that below).

## Finding the sink

Watched the traffic in Burp and the save goes to:

```
POST /api/v1/validate/code
{"code": "..."}
```

and the response is `{"valid": false, "error": "..."}`. The error field is basically the only way to get output since errors come back but print gets swallowed. So the plan is to make the flag come out as an error message, i.e. `raise Exception(<flag contents>)`.

I also checked the "internal only" angle but I could hit the endpoint directly with a session cookie and it just ran code so I didn't need any SSRF or header spoofing. The real challenge was the code filter and not reaching it. Lesson, try the obvious path before building something fancy.

## The filter

It's a substring blocklist on the source text:
- `import` -> blocked
- `open(` -> blocked
- `eval(` / `exec(` -> blocked

Easy to tell it's a dumb text check because `'sys'+'tem'` runs fine while `system` is blocked. Same idea as the paperdesk vm challenge but python.

A few other things I found poking at it. `__builtins__` is a dict here so `B["open"]` works but `getattr(B, "open")` doesn't. And `raise BaseException(...)` / KeyboardInterrupt / SystemExit weren't caught since they just killed the worker so it wraps execution in `except Exception` and plain `Exception` is the right one to use.

## Payload

Rebuild `open` from pieces so `open(` never appears, grab it off `__builtins__`, read `/opt/flowbench/flag`, throw it:

```python
B = __builtins__ if isinstance(__builtins__, dict) else __builtins__.__dict__
raise Exception(B["op" + "en"]("/opt/flowbench/flag").read())
```

Sent that and the error came back as:

```
Exception: rectf26{631076db4035875aacda7d0eaa34dfe7}
```

I also had a `object.__subclasses__()` -> `os.popen` version as backup and a hex-output version in case the flag got truncated and both gave the same thing.

Flag: `rectf26{631076db4035875aacda7d0eaa34dfe7}`

## Notes

"validate = run your code" is just RCE and a substring blocklist does nothing because you can build the banned words at runtime. Same bypass as the JS one.
