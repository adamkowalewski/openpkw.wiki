# Postmortem technicznych problemów obsługi wyborów 2014-11

Próba odtworzenia chronologii wydarzeń oraz problemów technicznych wynikłych podczas obsługi zliczania głosów w wyborach samorządowych 2014.

## Chronologia

* 2014-10-30 - pierwszy test w środowisku produkcyjnym - wywala się ze względu na wydajność
* 2014-11-08 3:00 - instalacja serwerów z KBW, serwery są online
* 2014-11-09 koniec dnia - koniec konfiguracji około 40 serwerów fizycznych
* drugi test w środowisku produkcyjnym - nowe serwery też nie dają rady, problem tkwi w środowisku wirtualnym Proxmox
* tuż przed wyborami - przenoszenie serwerów ze środowiska VM na baremetal, osiągnięte w 90%
* 2014-11-16 21:00 - początek liczenia głosów
* w trakcie zliczania głosów - wymiana serwera z bazą z 16 corowego na 32-core serwer ze 128GB RAM, downtime około 10minut
* 2014-11-16 23:00 - raporty o problemach w komisjach obwodowe z przesłaniem protokołów, "serwer nie odpowiada"
* 2014-11-17 8:00  - protokoły ciągle spływają (wydaje się, że szybciej serwer nie przyjmował, bo pewnie już dawno były wszystkie wprowadzone), dotąd wpłynęło 98000 protokołów
* 2014-11-18       - atak hakerski na stronę główną PKW, zamrożenie systemu zliczania w obawie o wyciek reużytych haseł


## Co zawaliło

* produkcyjny deployment odbył się na środowisku VM Proxmox, zaś testy deweloperskie na ESX, wydajność środowisk różniła się diametralnie
* po postawieniu systemu na baremetal wystąpowały (?) problemy z heterogenicznością środowisk (różna ilość zasobów per serwer), dostarczone serwery były często słabymi maszynami
* baza na mniejszym serwerze nie wytrzymała "1200 połączeń" i się zapchała
* serwery aplikacji nie miały puli połączeń ani mechanizmu obniżenia szybkości przetwarzania w sytuacji przeciążenia bazy
* PGPOOL wysiadł i powiedział, że nie chce pracować na etapie korzystania z baz danych na Proxmoxie, co spowodowało brak użycia puli połączeń do bazy danych

## Co poszło dobrze

* był przygotowany backup całego systemu w osobnej lokalizacji (?), nie został użyty

## Proponowane rozwiązania problemów w przyszłym systemie

* środowisko wirtualne umożliwia osiągnięcie homogeniczności środowiska, brak problemu zatkania się jednego node bo jest gorszy niż inne
* przetestować działanie PGPOOLa czy PGBouncera 