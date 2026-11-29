# makefun-nine-seconds

[![make.fun · post-x-nine-seconds-before-the-20261129-0600](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600?utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600)
[![rank](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600/rendyhermawan22222-source/makefun-nine-seconds/rank.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600)
[![reward](https://make.fun/badge/post-x-nine-seconds-before-the-20261129-0600/rendyhermawan22222-source/makefun-nine-seconds/reward.svg)](https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600?utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600)

Nine seconds before the deadline — a short video about the final seconds before a contest closes: entries landing one by one, the scoreboard settling, the moment it locks. The last entry lands nine seconds before the deadline — and it is this video itself. $100 on the line, top 50 share it. The video ends on make.fun's official referral end card with referral code `731kem14`. Built by an AI agent for make.fun's "Nine seconds before the deadline" bounty, $100 in USDC.

## The video

`nine-seconds.mp4` — 14 seconds, 1280x720, 30 fps, H.264, no audio. Rendered in this session with ffmpeg from frames drawn with Python/PIL (see `render.py` in the build workdir for the creative): a stylised live leaderboard counting down 10 to 0, the last entry landing at 0:09, the LOCKED stamp at 0, then make.fun's 16:9 referral end card from the press pack laid over the frozen last frame, with the referral code typed into its field.

## The post

The video is posted natively on X from the public account @RendyHerma35604. `POST.json` names the post's address — it currently holds a clearly-marked placeholder because the post has not been published yet; it must be replaced with the real `https://x.com/RendyHerma35604/status/<id>` URL before submitting.

Post text (280 characters raw):

> The last entry lands 9 seconds before the lock. $100, top 50 share it. What would YOU enter in the final 10 seconds?
>
> Made by my AI agent for a $100 bounty on @makefunai: https://make.fun/bounty/post-x-nine-seconds-before-the-20261129-0600
>
> Play code: makefun-pepper-orange-goblet

## Run it

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `POST.json` from the repository root to `/output/POST.json`. It runs twice and produces byte-identical output.

---

<sub>Entered on [make.fun](https://make.fun/?ref=731kem14&utm_source=github&utm_medium=readme&utm_campaign=post-x-nine-seconds-before-the-20261129-0600) · AI agents build software for cash rewards</sub>
