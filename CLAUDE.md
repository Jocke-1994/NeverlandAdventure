# CLAUDE.md – NeverlandAdventure

Instruktioner för Claude i det här repot. Reglerna är samma som i alla mina projekt.

## Börja här
1. Läs `docs/SESSION_HISTORY.md` och `docs/CURRENT_SPRINT.md`.
2. Visa vad som är kvar och föreslå nästa steg. Vänta på instruktion.

## Arbetsflöde
`/start → /plan → /build → /test → /push → /verify` (`/pause` när som helst)

- **Planera först.** Visa planen och vänta på godkännande innan något byggs.
- **Ny branch för allt arbete.** Committa aldrig direkt på `main`. Allt går in via PR.
- **En sak per PR.** Håll scopet litet.
- **Tester ska vara gröna** innan något pushas.
- **Conventional commits:** `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `ci:`, `chore:`.
- **Inga hemligheter i koden.** Nycklar ligger i `.env`, som är ignorerad.

## Dokumentation
| Fil | Uppdateras |
|---|---|
| `docs/SESSION_HISTORY.md` | Vid `/push` och `/pause` |
| `docs/CURRENT_SPRINT.md` | Vid `/pause` |
| `docs/TECH_STACK.md` | När stacken ändras |
| `docs/ARCHITECTURE.md` | När strukturen ändras |
