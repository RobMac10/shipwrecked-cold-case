# What do the records really tell us? (Shipwrecked case file)

Static HTML, CSS and JavaScript in the Reopen the Record style. No audio, no AI voices, no login.
Everything the reader writes is saved only in their own browser (localStorage).

- `index.html`: four tabs. 1 The Page, 2 The Case (exhibits A to R read one line at a time, three witnesses), 3 My Finding (false trails, sorting, six stages, finding, verdict box, recap), 4 Super Sleuths.
- `present.html`: big-screen view, one step per screen. Next reveals the next line of a document. Pictures run full screen. F for full screen, S shows the source.
- `game.html`: “Sort the claims”, a game. Drag or tap each claim into Fact, Fiction, Plausible, Hearsay or Propaganda; the source and reason show straight away. Built by `gen.py` (shipwrecked-case-build).
- `robots.txt` and meta tags ask search engines not to index it.
- `archive/`: the earlier companion app, kept so nothing is lost.

Live at https://robmac10.github.io/shipwrecked-cold-case/
