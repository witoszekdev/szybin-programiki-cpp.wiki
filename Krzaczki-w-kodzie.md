# Krzaczki w kodzie
## Kiedy chcesz otworzyć program napisany w DevC++ na WinXP, w innym programie / systemie mogą pojawić się problemy z krzaczkami (błędami w kodowaniu znaków). Tutaj znajdziesz jak rozwiązać ten problem.

1. Sprawdź, czy plik źródłowy jest w kodowaniu Windows-1250 (jeśli jest z lekcji to na 100% to kodowanie)
2. Wejdź na [tą stronę](http://www.motobit.com/util/charset-codepage-conversion.asp)
3. W polu "or select a file and its charset as a source data" wybierz swój plik źródłowy na komputerze
4. Z listy wybierz "windows-1250"
5. W liście "Select destination character set" wybierz "utf-8"
6. Kliknij "Convert the source data"
7. Pobierze się plik .txt z przetworzonym kodem źródłowym

Miłej zabawy