# Publikacja GitHub — instrukcja

1. Utwórz prywatne repozytorium `Sewo-98/razer-mouse-control` bez automatycznego README, gitignore i licencji.
2. Rozpakuj ZIP. Na stronie repozytorium wybierz Upload files (lub użyj GitHub Desktop). Wgraj zawartość katalogu głównego, nie sam ZIP. Zachowaj podkatalogi; ukryty katalog `.github` najłatwiej dodać przez GitHub Desktop.
3. Commit: `Prepare Razer Mouse Control v0.9.6.5 release candidate`.
4. Sprawdź renderowanie README, galerii i linków. Zrzut edytora DPI jest już dodany do README i galerii `docs/SCREENSHOTS.md`.
5. Wybrano GPL-3.0-or-later; dodano LICENSE, THIRD_PARTY_NOTICES.md i @license. Zweryfikuj historyczne rewizje i komplet oryginalnych not (docs/RELEASE_REVIEW.md). Skompiluj ostateczne źródło w Windhawk, zapisz wersje Windows/Windhawk.
6. Dopiero po zamknięciu blokad zmień widoczność na Public. Utwórz release/tag `v0.9.6.5`, dołącz `mods/razer-battery-indicator.wh.cpp`.
7. Zgłoszenie do Windhawk osobno: fork ramensoftware/windhawk-mods, nowa gałąź, pojedynczy plik `mods/razer-battery-indicator.wh.cpp`. Skorzystaj z docs/PR_DESCRIPTION.md i aktualnej instrukcji https://github.com/ramensoftware/windhawk/wiki/Mod-submission-review-process. Grafiki w osadzonym opisie można dodać po udostępnieniu repozytorium przez raw.githubusercontent.com.

Na razie repozytorium ma zostać prywatne. Nie publikuj pliku testowego do screenshotów.
