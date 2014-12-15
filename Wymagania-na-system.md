# Wymagania na OpenPKW
* [1-Wymagania funkcjonalne](Funkcjonalne)
* [2-Wymagania pozafunkcjonalne](Pozafunkcjonalne)

# Zasady tworzenia wymagań
* Identyfikator wymagania powinien być postaci `REQ-abcdef`, gdzie `abcdef` jest liczbą. Zakłada się, że:
 * a=1 wskazuje na wymagania funkcjonalne,
 * a=2 wskazuje na wymagania pozafunkcjonalne,
 * kolejne cyfry przydzielane będą zgodnie z potrzebami na np. podpakiety wymagań,
 * dla nowo tworzonych wymagań zaleca się stosowanie f=0 celem wygospodarowania sobie miejsca na korekty/doprecyzowanie,
* Identyfikator wymagania jest identyfikatorem podstrony zawierające opis wymagania.
* Każde wymagania posiada swoją podstronę
 * Podstrona wymagania powinna zawierać:
 * **Nazwę** Pozwalającą zorientować się w istocie wymagania
 * **Opis** rozszerzający nazwę
 * **Priorytet** zgodny z [MoSCoW](http://en.wikipedia.org/wiki/MoSCoW_method)
 * Wymaganie może posiadać **Komentarz** przeznaczony do doprecyzowania, wyjaśnienia, uzasadnienia wymagania.
