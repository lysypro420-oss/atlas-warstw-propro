# Dziennik użycia AI

Zapisuj tu każde istotne pytanie do narzędzia AI (czat, generator kodu, asystent w edytorze). Deklaracja jest obowiązkowa, także wtedy, gdy z AI nie korzystasz: wpisz wtedy wiersz „nie korzystałem” przy danym ćwiczeniu.

Odpowiedź AI nie jest źródłem, dopóki jej nie sprawdzisz. Wpis z wynikiem **błąd** zostaw — nie kasuj go po poprawce. Takie wpisy przydają się na ćwiczeniu 6 i w muzeum błędów.

Data w postaci `RRRR-MM-DD`. W kolumnie „wynik” wpisz `OK` albo `błąd`.

| Data       | Ćwiczenie | Narzędzie                              | Czego zapytałem (prompt)                                                                                                                                                                                     | Skrót odpowiedzi                                                                                                                  | Jak sprawdziłem                                                      | Wynik |
|------------|-----------|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|-------|
| 2026-12-13 | 1         |  Autokomplecja kodu visual studio code | Sam code editor zobaczył komentarz z instrukcja i zrobił                                                                                                                                                     | liczba.toString(2); liczba.toString(16).toUpperCase();                                                                            | Zweryfikowałem w osobnym kalkulatorze                                | OK    |
| 2026-12-13 | 1         | Github copilot - GPT 6 Luna            | stwórz mi kod odpowiedzialny za wyswietlenie zdania pod wynikiem: ostatni bit `0` oznacza liczbę parzystą, `1` nieparzystą. Nie zmieniaj nic więcej w kodzie                                                 | Dodałem wyświetlanie zdania pod wynikiem: końcowy bit 0 oznacza liczbę parzystą, a 1 — nieparzystą. Zmiany są tylko w index.html. | Zweryfikowałem wyświetlanie tekstu na stronie                        | OK    |
| 2026-12-13 | 1         | Github copilot - GPT 6 Luna            | Dodaj mi kod który do  tablicy mojeTesty dopisuje co najmniej dwa własne wiersze Warto wziąć 0, potęgę dwójki (16 albo 256) i liczbę, przy której łatwo pomylić literę hex. Nie zmieniaj nic więcej w kodzie | Dopisałem trzy wiersze do mojeTesty: dla 0, 16 i 175 (hex AF). Nie zmieniałem nic więcej w index.html.                            | Przeliczyłem liczby ręcznie czy się zgadzają z outputem na stronie.  | OK    |


## Czego tu nie wpisuj

- haseł, kluczy API, tokenów, ciasteczek sesji,
- imienia i nazwiska, numeru albumu, adresu, numeru PESEL, prywatnych wiadomości,
- całych zrzutów czatu, jeśli zawierają cokolwiek z listy powyżej — wystarczy skrót.
