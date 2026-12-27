# reun10n 2026 CTF Writeups

My writeups for reun10n 2026. This was my first ever CTF I did solo, so a lot of these are beginner-level solves with the dead ends left in.

## About the event

They changed up the format to be like a resource game instead of a normal scoreboard. You gain resources every 10 mins and spend them to unlock challenges, but it's split into waves, and if you solve 4 out of 5 challenges in a wave you get the next wave free instead of having to buy it. So there's a gamble to it, you either spend on a challenge you think you can actually do so you don't lose points, or you spend unlocking the next wave to see if there's something easier in there.

There's also a castle and boss raids. If a boss raid shows up you have to beat it or the points you earn every 10 mins get halved, and those are insanity level and basically copy real world security research events.

One running theme in the flags, a bunch of them spell out "X is not encryption" (xor, zip crypto), which is a nice reminder that obfuscation is not the same as crypto.

## Challenges

12 solved across RE, crypto, pwn, mobile, web and a few sandbox escapes.

| Challenge | Category | Difficulty | Points | Flag |
|---|---|---|---|---|
| [Licence Checker](Licence_Checker_writeup.md) | RE | Easy | 100 | `rectf26{x0r_15_n0t_3ncrypt10n}` |
| [Bundle](Bundle_writeup.md) | Misc (zip) | Easy | 100 | `rectf26{z1p_crypt0_15_n0t_3ncrypt10n}` |
| [Field Note](Field_Note_writeup.md) | Mobile (APK) | Easy | 100 | `rectf26{4pks_4r3_z1p_f1l3s_w1th_4_d3x}` |
| [Note Taker](Note_Taker_writeup.md) | Pwn (ret2win) | Easy | 100 | `rectf26{b45be921e1a96b6e93fb36e14a5591aa}` |
| [Cached Credential](Cached_Credential_writeup.md) | Crypto (NTLM) | Medium | 250 | `rectf26{monkeydragon}` |
| [flowbench](Flowbench_writeup.md) | Web (Python RCE) | Medium | 250 | `rectf26{631076db4035875aacda7d0eaa34dfe7}` |
| [paperdesk expressions](Paperdesk_Expressions_writeup.md) | Misc (JS vm escape) | Hard | 500 | `rectf26{b7716a96d070b5f6ac0792e4c726d963}` |
| [paperdesk console (ruby)](Paperdesk_Console_Ruby_writeup.md) | Misc (Ruby escape) | Hard | 500 | `rectf26{ba9bfc829fe1da1c7672de04bd40f48c}` |
| [paperdesk lua console](Paperdesk_Console_Lua_writeup.md) | Misc (Lua escape) | Hard | 500 | `rectf26{63d982a7b8d0dbc39bbe416b17044660}` |
| [Paperdesk](Paperdesk_writeup.md) | Web (Blade SSTI) | Hard | 500 | `rectf26{7a5709ea6fea0905b76f6c63a9d6c31f}` |
| [Open Book: Redacted](Open_Book_Redacted_writeup.md) | Web (LFI) | Hard | 500 | `rectf26{2175e5f7fb9f9096c06f0b70832dd81c}` |
| [Gateway](Gateway_writeup.md) | Web | Hard | 500 | `rectf26{13af6d4e7b6b7f187673bb2a35abf4d0}` |

Total: 3900 points across 12 challenges.

By difficulty: 4 easy, 2 medium, 6 hard.

## Techniques covered

- **RE / crypto**: single-byte XOR crackme, NTLM (MD4) dictionary crack, ZipCrypto dictionary attack, base64 token in an APK.
- **Pwn**: 64-bit ret2win with the movaps stack-alignment fix.
- **Sandbox escapes**: the same filter-bypass pattern (build banned words at runtime) across a Node `vm`, a Python code validator, a Ruby console and a Lua console.
- **Web**: Blade SSTI to read `.env`, and an LFI with an output scrubber beaten by `php://filter` + iconv UTF-16.

