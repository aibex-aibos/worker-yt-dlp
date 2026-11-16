# worker-yt-dlp

Arbeitspferd von AIbex AIBOS (Typ `worker`, Version 0.2.0): [yt-dlp](https://github.com/yt-dlp/yt-dlp) 2026.10.21 mit den Extras `[default]` (11 Pakete), installiert aus PyPI mit Hashes. Die JS-Runtime für YouTube kommt aus `worker-deno` (`depends`).

## Holen

**Voraussetzung:** AIbex AIBOS v0.7 ist installiert, und der Vault ist an der Vault-Root mit `aibos --activate v0.7.<n>` gebunden (ein AIBOS-Workspace).

```bash
aibos --fetch worker-yt-dlp
```

Der Plan zeigt alle Pakete mit Version und richtet `worker-deno` zuerst ein. Aufruf über den Weiterleiter `~/.aibos/bin/yt-dlp`; er nimmt die Version, die `lock.yaml` des nächsten Projekts der Kette sperrt, und findet `deno` über `~/.aibos/bin`.

## Grenzen

`ffmpeg` gehört nicht dazu; `yt-dlp` warnt ohne `ffmpeg` und kann dann Formate nicht zusammenführen.

## Lizenz

Das Paket steht unter der Apache License 2.0 (`LICENSE`, `NOTICE`). yt-dlp selbst ist gemeinfrei (Unlicense).
