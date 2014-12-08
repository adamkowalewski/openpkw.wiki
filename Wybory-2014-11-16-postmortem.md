# Postmortem technicznych problemów obsługi wyborów 2014-11

Próba odtworzenia chronologii wydarzeń oraz problemów technicznych wynikłych podczas obsługi zliczania głosów w wyborach samorządowych 2014.

## Chronologia

* przed 30.10 - środowisko wirtualne na Proxmoxie
* 2014-10-30 - pierwszy test w środowisku produkcyjnym - wywala się ze względu na wydajność maszyn wirtualnych, przeniesienie na pierwszy fizyczny serwer bazodanowy
* 2014-11-03 - drugi serwer bazodanowy dociera i jest postawiony
* 2014-11-07 - serwery wirtualizacyjne w jednej lokalizacji zamienione na fizyczne pod aplikację, drugi test systemu wyborczego, fizyczne serwery bazodanowe za słabe by pociągnąć ilość zapytań, przepięcie na mocniejszą maszynę i zwrócenie się do KBW o dostarczenie więcej fizycznych maszyn oraz mocniejsze serwery pod bazy danych, gdyż aktualne rozwiązanie z Proxmoxem nie dają rady
* 2014-11-07 - Proxmox zostaje wyłączony, systemy przeinstalowane na baremetal i wciągnięte do klastra aplikacyjnego
* 2014-11-10 - 11 słabszych serwerów fizycznych dostarczonych pod serwery aplikacyjne do zapasowego centrum danych
* 2014-11-13 - 5 słabszych serwerów fizycznych pod aplikację w centrum podstawowym
* 2014-11-14 - 2 mocniejsze serwery lądują w centrum zapasowym w celu wykorzystania pod aplikację systemu wyborczego (przeinstalowana część tamtejszego klastra Proxmox), pierwszy mocny serwer bazodanowy zostaje zainstalowany w podstawowym centrum (16-core z HT, 128GB RAM)
* 2014-11-15 3:00 - dostarczenie drugiego mocnego serwera bazodanowego do centrum zapasowego (konfiguracja jak serwer w centrum podstawowym) oraz dodatkowych 10 słabszych serwerów fizycznych pod aplikację
* 2014-11-16 2:00 - koniec instalacji wszystkich serwerów aplikacyjnych, przenoszenia aplikacji, odpalenia produkcyjnie aplikacji wraz z wdrożeniem monitoringu obciążenia, wewnętrzne testy wydajnościowe przeprowadzane z pomocą ab i siege pokazują, że przy obciążeniu 200-300 req/s systemy pracują całkiem stabilnie, jednocześnie wśród małych serwerów wychwycone zostały 2 sztuki, które nie spełniają podstawowych wymagań aplikacji (jedynie 2 GB RAMu)
* 2014-11-16 12:00 / 17:30 - pierwsze większe obciążenia systemu spowodowane wgrywaniem informacji o frekwencji, dotychczasowy serwer bazodanowy na którym aplikacja pracuje od 07.11.2014 wytrzymuje obciążenie, ale serwery bazodanowe docelowe są przygotowywane do "natychmiastowego" przejęcia pracy w przypadku pojawienia się problemów wydajnościowych
* 2014-11-16 21:00 - początek liczenia głosów
* 2014-11-16 23:00 - raporty o problemach w komisjach obwodowe z przesłaniem protokołów, "serwer nie odpowiada", pojawiają się pierwsze poważniejsze obciążenia serwerów aplikacyjnych, baza danych przyjmuje dużo połączeń jednakże wciąż obrabia dane
* 2014-11-16 23:30 - baza dostaje jednoczesnych kilkanaście tysięcy połączeń, obciążenie skacze do 800.0, decyzja o przepięciu bazy na serwery mocniejsze (16-core z HT, które daje łącznie 32-core + 128GB RAM), przepięcie z weryfikacją trwają ok. 10 minut
* 2014-11-16 23:40-00:30 - sprzeczne informacje podawane od TKW odnośnie działania systemu, baza wciąż akceptuje nowe protokoły, XMLe są wgrywane do systemu systematycznie w liczbie 20-50 protokołów na minutę za wyjątkiem kilku peaków kiedy tych protokołów na raz było więcej
* 2014-11-17 8:00  - protokoły ciągle spływają (wydaje się, że szybciej serwer nie przyjmował, bo pewnie już dawno były wszystkie wprowadzone), dotąd wpłynęło 98000 protokołów
* 2014-11-18       - atak hakerski na stronę główną PKW, systemu zliczania głosów wciąż pracuje, wycięty dostęp do samego systemu dla adresów spoza puli KBW w obawie o wyciek reużytych haseł


## Co zawaliło

* produkcyjny deployment odbył się na środowisku VM Proxmox, zaś testy deweloperskie na ESX, wydajność środowisk różniła się diametralnie
* po postawieniu systemu na baremetal wystąpowały (?) problemy z heterogenicznością środowisk (różna ilość zasobów per serwer), dostarczone serwery były często słabymi maszynami
* baza na mniejszym serwerze nie wytrzymała "1200 połączeń" i się zapchała
* serwery aplikacji nie miały puli połączeń ani mechanizmu obniżenia szybkości przetwarzania w sytuacji przeciążenia bazy
* PGPOOL wysiadł i powiedział, że nie chce pracować na etapie korzystania z baz danych na Proxmoxie, co spowodowało brak użycia puli połączeń do bazy danych

## Co poszło dobrze

* obie lokalizacje były jednocześnie wykorzystywane celem rozbicia obciążeń, replikacja bazy danych pozwoliłaby na prawie natychmiastowe przepięcie serwerów aplikacyjnych na zapasowy serwer bazodanowy w przypadku awarii centrum podstawowego

## Proponowane rozwiązania problemów w przyszłym systemie

* środowisko wirtualne umożliwia osiągnięcie homogeniczności środowiska, brak problemu zatkania się jednego node bo jest gorszy niż inne
* przetestować działanie PGPOOLa czy PGBouncera (rozwiązania te są tylko dla bazy PostgreSQL)