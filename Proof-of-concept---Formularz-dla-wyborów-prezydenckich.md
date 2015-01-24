**User Story**

Jako członek komisji wyborczej chcę zweryfikować poprawność protokołu wyborów prezydenckich, aby uniknąć błędów w liczeniu głosów.

**Kryteria akceptacyjne**
* System umożliwia wprowadzenie danych z protokołu w wygodny sposób
* Protokół prezentowany w systemie musi być zgodny z wzorcem protokołu papierowego
* System wskazuje nieścisłości we wprowadzonym protokole w sposób zgodny z odpowiednią informacją na protokole. Np. ,,UWAGA! Suma liczb z pkt 3 i 4 powinna być równa liczbie z pkt 2; jeżeli tak nie jest - przypuszczalną przyczynę należy omówić w pkt 9.''.
* System nie ma podpowiadać wyników sumowania.
* W przypadku wystąpienia błędu miękkiego, system umożliwia dalsze wpisywanie danych do protokołu, a walidacja ostateczna odbywa się po wypełnieniu wag.
* W przypadku wystąpienia błędu twardego, system ma uniemożliwić dalsze wypełnianie protokołu dopóki błąd nie zostanie usunięty.

Na tym etapie pomijamy wielokrotne wprowadzanie danych (tj. raz z góry na dół, drugi raz z dołu do góry).

**Reguły walidacji (wstępne)**
Główka protokołu (pierwszy prostokąt) jest wypełniany automatycznie po ściągnięciu odpowiedniego pliku konfiguracyjnego z serwera PKW.
To samo z nazwiskami kandydatów i nazwiskami i funkcjami członków Komisji (9 członków, 1 Przewodniczący, 1 zastępca)

Walidacje (część na początek) - info od Przemka:
* I.1 - Liczba równa (+/- 10%) liczbie z ostatniego meldunku wyborczego z danej Gminy. Błąd twardy.
* I.2 - dostarczanych jest 80% z uprawnionych do głosowania.
* I.3a - liczba mniejsza/równa wartości z poz. I.3.(mniejsza/równa ilości wydanych pełnomocnictw zgodnie z ostatnim meldunkiem wyborczym z gminy)
* I.4 -Suma liczb z pkt. 3 i 4 powinna być równa liczbie z pkt. 2. Jeśli tak nie jest, przypuszczalną przyczynę należy omówić w pkt. 9. - Błąd miękki
* II.5 - Liczba z pkt. 5 powinna być równa liczbie z pkt. 3. Jeśli tak nie jest, przypuszczalną przyczynę należy omówić w pkt. 10. - Błąd miękki.
* II 5 - Liczba z pkt. 5 musi być równa sumie liczb z pkt. 6 i 7. - Błąd twardy.
* II.8 Suma głosów oddanych na wszystkich kandydatów (rubryka "Razem") musi być równa liczbie z pkt. 6, czyli liczbie głosów ważnych. - Błąd twardy.
* III.9 i następne musi być coś wpisane bądź "brak uwag"/ "zarzutów nie zgłoszono" - błąd twardy
* (w ostatnich wyborach kalkulator PKW "wrzucał" te teksty domyślnie, z możliwością wpisania dowolnego tekstu z palca.)
* Prezydent ostatnio zgłosił kilka zmian do Kodeksu wyborczego i najprawdopodobniej dojdzie dodatkowa sekcja z ilością głosów "pustych" i większą niż jeden ilością krzyżyków. 