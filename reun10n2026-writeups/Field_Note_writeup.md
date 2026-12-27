# Field Note

Mobile, easy, 100 pts, an APK challenge.

Flag: `rectf26{4pks_4r3_z1p_f1l3s_w1th_4_d3x}`

## What they gave me

`paperdesk-assets.apk`. The description says it's a field notes app off a decommissioned phone that just shows one bundled note so the note (and the flag) ships inside the APK somewhere.

## Doing it

The main thing to know and the flag literally spells it out, is that an APK is just a zip file. So before messing with jadx or apktool I just unzipped it to see what's inside:

```bash
unzip -l paperdesk-assets.apk
```

And there it was, `assets/note.txt` so I pulled it out:

```bash
unzip -o paperdesk-assets.apk -d out
cat out/assets/note.txt
```

```
paperdesk field note - site 7
------------------------------
survey completed 2026-03-02, no anomalies.

operator: m.reyes
token: cmVjdGYyNns0cGtzXzRyM196MXBfZjFsM3NfdzF0aF80X2QzeH0=
```

The token is base64 since the alphabet and the `=` padding at the end give it away. Decoded it:

```bash
echo 'cmVjdGYyNns0cGtzXzRyM196MXBfZjFsM3NfdzF0aF80X2QzeH0=' | base64 -d
```

```
rectf26{4pks_4r3_z1p_f1l3s_w1th_4_d3x}
```

Which in leet is "apks are zip files with a dex" so the flag is the lesson again.

Small note, I did try to run jadx first and got `File not found /usr/share/jadx/bin/paperdesk-assets.apk`. That's not the apk being broken because it's a Kali jadx thing, the wrapper runs from a different folder so my relative path got looked for in the wrong spot. Just give it the full path (`jadx -d /home/kali/Downloads/output /home/kali/Downloads/paperdesk-assets.apk`). But I didn't even need jadx in the end since the note was a plain text file in assets and unzip was enough. The `-assets` in the filename is also a hint it's a split apk (the assets part) so there's no real code to reverse.

Flag: `rectf26{4pks_4r3_z1p_f1l3s_w1th_4_d3x}`
