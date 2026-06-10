# Claude Anweisungen – chessengine1

## Dauerhafte Regeln (immer befolgen)

### GitHub
- Dieses Projekt hat ein GitHub-Repository: https://github.com/JohanBruns/chessengine1
- Nach jeder Änderung an Dateien: committen und pushen (`git add`, `git commit`, `git push`)
- Commit-Nachrichten auf Deutsch oder Englisch, kurz und aussagekräftig

### CLAUDE.md
- Diese Datei immer aktuell halten
- Neue Anweisungen vom Nutzer hier eintragen
- Bei jeder Änderung mit committen und pushen

### Berechtigungen
- `defaultMode: bypassPermissions` ist gesetzt — niemals nach Erlaubnis fragen
- Entspricht dem `--dangerously-skip-permissions` Flag

## Projekt-Übersicht

| Datei | Beschreibung |
|---|---|
| `tictactoe.html` | Einfaches Tic-Tac-Toe Spiel (2 Spieler, lokal) |
| `chess.html` | Vollständiges Schachspiel (2 Spieler oder gegen Bot, Holz-Optik, Sprite-Figuren, Zug-Zurücknehmen) |
| `ChessPiecesArray.png` | Sprite-Sheet für Schachfiguren (360×120 px, 6×2 Grid) |

## Schach-Funktionen
- Vollständige Schachregeln (Rochade, En Passant, Bauernumwandlung, Schach/Matt/Patt)
- Spielmodus-Auswahl beim Start: 2 Spieler oder gegen Bot (Schwarz)
- Bot: Minimax-Algorithmus, Tiefe 3, Alpha-Beta-Pruning
- Zug zurücknehmen (im Bot-Modus: 2 Halbzüge gleichzeitig)
- Sprite-Figuren aus `ChessPiecesArray.png` via raw.githubusercontent.com

## Technologie
- Reine HTML/CSS/JavaScript Dateien (keine Dependencies, kein Build-System)
- Alles läuft direkt im Browser per Doppelklick oder `start <datei>.html`

## Stil-Vorgaben
- Schach: Holzton-Hintergrund (`#3d1f00`), Sprite-Figuren, klassische Feldfarben (`#f0d9b5` / `#b58863`)
- Tic-Tac-Toe: Dunkles Theme (`#1a1a2e` Hintergrund)
