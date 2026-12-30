# blackPlayer

> A music player with an attitude problem.

It runs in the terminal, downloads the audio from a link, shuffles your playlist and insults you if you press the wrong key.

The menu is rude. I was a teenager, and I thought that this was good user experience.

## Try it

You need VLC and `ffmpeg`.

```sh
uv run --no-project --python 3.11 --with-requirements requirements.txt blackPlayer.py
```

## What changed since then

- `yt-dlp` replaces `youtube-dl`, which retired.
- The `C:\VLC` path applies only on Windows, so other systems can join the party.
- I added `requirements.txt`.

The first commit is the code as I wrote it, without keys and personal data. The second commit is the small push that it needed to start again.

## Vintage code, handle with care

I wrote this in 2020, when I was a kid with a lot of enthusiasm and very little experience.
No AI, no autocomplete that thinks for you: only me, a search engine and too many `print()`.

It is not perfect. There are strange names, brave decisions and comments that I would not write today.
But every line was typed by hand, and today almost nobody does that anymore.
So I keep it like an old vinyl record: it crackles a bit, and that is why it is beautiful.
