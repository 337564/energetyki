# Kopia zapasowa zdjęć

- [Zdjęcia w pełnym rozmiarze](full/)
- [Miniatury](thumb/)
- [Manifest z adresami źródłowymi i sumami SHA-256](manifest.json)

W razie awarii znajdź niedziałający adres w manifeście i podmień go
w [katalogu](../README.md) na lokalną ścieżkę `photos/` + `path`.
Sprawdź, czy miniatura wyświetla się poprawnie i otwiera pełne zdjęcie.
Linki w katalogu nie zostały zmienione.

W manifeście `original` oznacza plik pobrany bezpośrednio,
`proxied-original` to samo źródło pobrane przez pośrednika,
a `replacement` zdjęcie zastępcze, nie odzyskany oryginał. Zastępcze
pliki to pełne zdjęcie Juiced Bad Apple (większa wersja dotychczasowej
miniatury) i oba zdjęcia Rio Punch (australijska puszka 500 ml z Coles).
