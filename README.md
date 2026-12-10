# Lawtern dla Microsoft 365 Copilot

Konektor Lawtern do Microsoft 365 Copilot (Ustawienia, Źródła). Copilot łączy się z serwerem MCP `https://mcp.lawtern.com/` i loguje użytkownika kontem Lawtern (OAuth, dynamiczna rejestracja klienta).

Paczkę buduje narzędzie Microsoftu `wiqd` (`@microsoft/wiqd`).

## Pliki

- `assets/color.png`: ikona kolorowa 192×192.
- `assets/outline.png`: ikona obrysowa 32×32, biała na przezroczystym tle.
- `listing.md`: nazwa, opisy i przykładowe pytania po angielsku.

## Kroki (Windows, PowerShell)

1. `npm i -g @microsoft/wiqd`
2. `git clone https://github.com/paszkiewiczmichal/lawtern-copilot.git` i `cd lawtern-copilot`
3. `wiqd auth login --interactive`
4. `wiqd plugin create --name lawtern`
5. `cd lawtern`
6. `wiqd plugin add connector --name "Lawtern" --description "Polish and EU law: statutes, case law, company registers and legal calculators." --url https://mcp.lawtern.com/ --auth-type dcr`
7. Skopiuj ikony: `copy ..\assets\color.png appPackage\color.png` i `copy ..\assets\outline.png appPackage\outline.png`
8. `wiqd plugin validate --mode source --env dev`
9. `wiqd plugin provision --env dev`
10. Test: Copilot, Ustawienia, Źródła, Lawtern, Połącz.
