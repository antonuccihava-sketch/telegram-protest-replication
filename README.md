# telegram-protest-replication

## Seed channels (provisional)

Status key: **verified** = opened in the public web preview (t.me/s/...) and read; **to verify** = not checked yet.

### Tier A: mobilisation (core seeds)
- @MappaDellaRivolta: verified 8 Nov 2026 (3.8K subscribers). Event map: assemblies, initiatives, marches.
- @piazzepiene: verified 8 Nov 2026 (16,251 subscribers). Per-city announcements of the 30 Oct general strike, comments under posts.
- @STOPRIARMO: verified 9 Nov 2026 (664 subscribers). Anti-rearmament movement in Piedmont, meeting announcements
- @protestamodena: verified 9 Nov 2026 (channel name "17 OTTOBRE MODENA", 27 subscribers). Local organising for the 17 October national demonstration.

### Tier B: political sides (to verify)
- Radical right: @casapoundufficiale, @BloccoStudentescoNazionale, @forzanuovafn, @VoxNewsInfo
- Left, antagonists, red-brown: @radioondarossa, @NO41bis, @rossobruni

### Tier C: news aggregators (to evaluate, they relay news and are not protest voices)
- @ultimora24, @tutti_i_fatti, @ansagram, @imolaoggi, @cobarnews, @AletheiaOSINT

## Limits and ethics
- Public channels only. Private or invite-only chats, Signal and Instagram are out of scope (no ethical approval, minors involved).
- Store the text and the date of posts, never the names of commenters.
- Subscriber numbers change: always note the date they were read.

## Method (what I did and why)

1. **Seeds.** Tier A channels (mobilisation), plus NO41bis as a strong seed because it forwards many posts from other channels.
2. **Snowball.** I counted which channels NO41bis forwards from (`data/snowball-round1-NO41bis.csv`). Rule: keep the 5 most forwarded channels: ilrovescio, AAAAAnafem, telos_saronno, materialepiroclastico, interkiezionale. Tie for 5th place: interkiezionale and zardins both had 6 forwards. The choice is arbitrary; I kept interkiezionale.
3. **Date window.** All channels are downloaded for the same dates, 30 Oct to 27 Nov 2026, so they can be compared. (The last 200 posts of each channel covered different periods.)
4. **Lexicon.** 10 Italian words (`lexicon/protest-lexicon-it.txt`): corteo, manifestazione, presidio, sciopero, blocco, piazza, polizia, antifascista, repressione, occupazione.
5. **Measure.** For each day and channel: the share of posts that contain at least one lexicon word.

## Limits

- piazzepiene has only 1 post in the window, so it cannot be interpreted.
- MappaDellaRivolta mostly posts an automatic strike calendar, which inflates the word "sciopero".
- interkiezionale never uses the 10 words (0%), so the lexicon may not fit its language.
- Small sample, 10 words, one snowball round only.
- Public channels only. I store only text, date and link of posts.

## How to run

1. Install: `pip install telethon pandas matplotlib`
2. Create a file `.env` with `TG_API_ID` and `TG_API_HASH` (your own values from my.telegram.org). Never upload this file.
3. Open `protest-analysis.ipynb` and run the cells from top to bottom.
## Snowball round 2

I repeated the forward count on the posts of the 5 channels from round 1 (30 Oct to 27 Nov 2026). The table is saved in `data/snowball-round2-from-top5.csv`. The most forwarded new channels were brughiere (13), r94infochannel (12), eventiincombenti1312 (7), potsedrugstore (5) and tuttosquatmilano (4). I did not add them: I kept the 5 channels from round 1 to keep the sample small and the project finishable. I have not checked what these channels publish. This is a limit: a full replication would add them, after checking that they are public and on topic.

## Lexicon check

The main plot uses 10 Italian words. The channel interkiezionale scored 0% with them. I read its posts: they are in English and German, and some are empty (only media). So the 0% is a language limit, not "no protest".

As a check, I added 8 English and German words (protest, strike, rally, solidarity, demonstration, kundgebung, streik, polizei). I left out "demo" because it also matches "democracy". With these 18 words, interkiezionale goes from 0% to 23%. The other channels change by about 2 points at most.

The plots in this project still use the 10 Italian words. This is a limit: a full replication would check the lexicon for every language in the sample.