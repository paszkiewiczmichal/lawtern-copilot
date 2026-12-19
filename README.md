# Lawtern dla Microsoft 365 Copilot

Plugin Lawtern do Microsoft 365 Copilot: agent „Lawtern” (Copilot Chat, Teams, Word, Outlook) z akcją MCP do serwera `https://mcp.lawtern.com/`. Użytkownik loguje się kontem Lawtern (OAuth z dynamiczną rejestracją klienta). Narzędzia Copilot pobiera z serwera w chwili rozmowy (dynamic tool discovery), więc nowe narzędzia Lawtern nie wymagają nowej wersji paczki.

Paczkę buduje narzędzie Microsoftu Work IQ Dev Tools (`wiqd`, pakiet `@microsoft/wiqd`).

## Pliki

- `agent/instructions.md`: instrukcje agenta (po polsku).
- `agent/starters.json`: przykładowe pytania pokazywane w Copilocie.
- `assets/color.png` (192×192) i `assets/outline.png` (32×32, biała na przezroczystym tle): ikony.
- `listing.md`: nazwa, opisy i przykładowe pytania do Partner Center (po angielsku).
- `lawtern/`: projekt `wiqd` (powstaje w etapie 1).

## Etap 0: ustawienia organizacji (raz)

1. Centrum administracyjne Teams (https://admin.teams.microsoft.com): Aplikacje Teams, Zasady konfiguracji (Setup policies), Globalne (domyślne dla organizacji). Przełącznik „Przekazywanie aplikacji niestandardowych” (Upload custom apps): Włączone. Zapisz. Zmiana zaczyna działać po kilku minutach, czasem po kilku godzinach.
2. Node.js 24.15 lub nowszy: `winget install OpenJS.NodeJS`, potem `node --version`.
3. PowerShell 7: `winget install Microsoft.PowerShell`. Dalsze polecenia w PowerShell 7 (`pwsh`).

## Etap 1: projekt (Windows, PowerShell 7)

1. `npm i -g @microsoft/wiqd`
2. `wiqd eula accept wiqd` (licencja: https://aka.ms/wiqd/eula)
3. `wiqd doctor` (żadna pozycja nie może mieć ✗)
4. `git clone https://github.com/paszkiewiczmichal/lawtern-copilot.git`, potem `cd lawtern-copilot`
5. `wiqd auth login --interactive`, potem `wiqd auth status` (konto i organizacja kancelariapaszkiewicz.pl)
6. `wiqd plugin create --name lawtern`
7. `cd lawtern`
8. `wiqd plugin add agent --name Lawtern`
9. `wiqd agent add action --mcp-server-url https://mcp.lawtern.com/ --mcp-auth-type oauth-dynamic`
10. `cd ..`, `git add lawtern`, `git commit -m "Projekt wiqd"`, `git push`

Jeśli któreś polecenie zwróci błąd, skopiuj cały komunikat i przerwij.

## Etap 2: treści (po stronie Lawtern)

Nazwa, opisy, wydawca, linki, ikony, instrukcje i przykładowe pytania trafiają do plików projektu z katalogu `agent/` i z `listing.md`.

## Etap 3: sprawdzenie i test (Windows)

Polecenia pojawią się tu po etapie 2: sprawdzenie źródeł, wgranie do organizacji (provision), test w Copilot Chat.

## Etap 4: Partner Center

Zgłoszenie dopiero po udanym teście w organizacji.
