# Pierre's learning

Pierre is Harry's photo editor (a Claude skill). This folder is his memory of Harry's choices:

- `preferences.json`: every decision Harry has made on Pierre's edits ("use edit" or "keep original"),
  with the look, strength, Monet amount, references and colour signature of each photo. Pierre reads it
  on every edit (`--prefs pierre/preferences.json`) and leans toward what Harry approved on similar photos.
- `logs/`: one log per pass of edits (`pierre-log.jsonl`), so Harry's decisions can be joined to the
  settings that produced each edit (`--record decisions.txt --log logs/<pass>.jsonl --prefs pierre/preferences.json`).

Not served on the website (blocked in `_redirects`).
