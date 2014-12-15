# Wymagania na OpenPKW
* [Funkcjonalne](REQ-1)
* [Pozafunkcjonalne](REQ-2)

# Zasady tworzenia wymagań
* Identyfikator wymagania powinien być postaci `REQ-abcdef`, gdzie `abcdef` jest liczbą. Zakłada się, że:
 * a=1 wskazuje na wymagania funkcjonalne.
 * a=2 wskazuje na wymagania pozafunkcjonalne.
 * kolejne cyfry przydzielane będą zgodnie z potrzebami na np. podpakiety wymagań.
* Identyfikator wymagania jest identyfikatorem podstrony zawierającej opis wymagania.
* Każde wymaganie posiada swoją podstronę zawierającą:
 * **Nazwę** Pozwalającą zorientować się w istocie wymagania.
 * **Opis** rozszerzający nazwę.
 * **Priorytet** zgodny z [MoSCoW](http://en.wikipedia.org/wiki/MoSCoW_method).
 * Wymaganie może posiadać **Komentarz** przeznaczony do doprecyzowania, wyjaśnienia, uzasadnienia wymagania.
 * Wymaganie może posiadać **Dyskusję** przeznaczoną dla wymiany informacji zw. z wymaganiem.
  * głos w Dyskusji powinien być oznaczony identyfikatorem osoby z github.
* Pakiet wymagań jest stosownie opisanym i identyfikowanym wymaganiem agregującym.
* Pakiet wymagań identyfikowane są przedrostkiem cyfr wspólnych dla wszystkich zaagregowanych wymagań.
* Opis pakietu wymagań zawiera listę odnośników do agregowanych pakietów lub wymagań.
