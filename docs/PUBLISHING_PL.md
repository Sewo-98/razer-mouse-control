# Aktualizacja GitHub i Windhawk — v0.9.7.1

1. Użyj istniejącego publicznego repozytorium `Sewo-98/razer-mouse-control`, a nie prywatnego archiwum. Zaktualizuj lokalną kopię `~/razer-mouse-control-clean`; przed kopiowaniem sprawdź status, gałąź i `git remote -v`.
2. Rozpakuj pakiet i skopiuj jego zawartość z zachowaniem ścieżek do istniejącego repozytorium. Nie usuwaj pozostałych plików. `LICENSE` i `THIRD_PARTY_NOTICES.md` pozostają bez zmian. Nie dodawaj prywatnych danych ani plików testowych.
3. Zweryfikuj różnice (`git diff --stat`, `git diff --check`, `git status --short`). Skompiluj dokładnie plik `mods/razer-battery-indicator.wh.cpp` z pakietu i powtórz krótkie testy. Sprawdź logi oraz prawa do użytych grafik. Przeczytaj `docs/RELEASE_REVIEW.md` — wciąż otwarte są ARM64, okresowe skanowanie, pomiary baterii i kwestie historycznej proweniencji.
4. Upewnij się, że `git config user.name` to `Sewo-98`, a `git config user.email` to `362134183+Sewo-98@users.noreply.github.com`. Commit i push wykonaj ręcznie po akceptacji zmian. Nie zmieniaj starego tagu v0.9.6.5.
5. Po decyzji o publikacji utwórz nowy tag i GitHub Release `v0.9.7.1`, dołącz plik `.wh.cpp` oraz changelog. Opis wbudowany w mod ma odnośniki do grafik przypięte do tego tagu; będą działały dopiero po jego wypchnięciu. Sprawdź linki po publikacji.
6. W istniejącym forku `~/windhawk-mods`, gałąź `razer-mouse-control`, podmień tylko `mods/razer-battery-indicator.wh.cpp` plikiem z nowego tagu. Zweryfikuj autorstwo, commit, push i istniejący PR #8172. Nie twórz nowego PR. Nie kopiuj plików dokumentacji do forka Windhawk.
7. Zaktualizuj tytuł i opis PR, zachowując wymagany szablon. Użyj `docs/PR_DESCRIPTION.md` i odpowiedzi `docs/AI_REVIEW_RESPONSE.md`; ujawnij ograniczenia. Po przejściu walidacji dodaj `/ai-review`. Dopiero gdy zaakceptujesz wynik, dodaj `/ready-for-reviewer`.

Nie wykonuj publikacji automatycznie. Oficjalna akceptacja Windhawk nie jest jeszcze potwierdzona.
