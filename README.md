# Agent pompy ciepła

Stąd agent pompy pobiera swoje nowe wersje. `wersja.json` opisuje najnowszą, a obok leży paczka z programem.
Nie ma tu żadnych haseł, danych ani ustawień: te zostają na urządzeniu, na którym agent działa.

Od wersji 4.2 `wersja.json` jest podpisany (pole `podpis`). Agent nie wgra wersji bez prawidłowego podpisu, a klucza, którym się go robi, tu nie ma.
