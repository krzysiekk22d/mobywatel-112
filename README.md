[README.md](https://github.com/user-attachments/files/35715813/README.md)
# 112 w mObywatelu: wideo, cichy czat i notatki bezpieczeństwa

Klikalna koncepcja **jednej funkcji** aplikacji mObywatel: zgłoszenie alarmowe, w którym dyspozytor 112 może **zobaczyć obraz z kamery** (za zgodą dzwoniącego), **napisać z osobą, która nie może mówić**, i **od razu zobaczyć jej notatki bezpieczeństwa oraz dane medyczne**.

### ▶ [Wypróbuj demo](https://krzysiekk22d.github.io/mobywatel-112/)

> [!WARNING]
> To prototyp koncepcji, a nie działająca usługa. Nie łączy się z numerem 112 ani nie wysyła zgłoszeń, a wszystkie dane są fikcyjne. **W razie zagrożenia dzwoń pod 112.**

<!-- Dodaj zrzut ekranu do folderu docs/ i odkomentuj poniższą linię:
![Telefon użytkownika i stanowisko dyspozytora](docs/podglad.png)
-->

## Problem

Dyspozytor numeru alarmowego zwykle ma tylko głos dzwoniącego. A w praktyce:

- nie widzi, w jakim stanie jest poszkodowany ani jak wygląda krwawienie czy pożar,
- osoba ukrywająca się przed agresorem nie może mówić, ale może pisać,
- pierwsze sekundy schodzą na pytania: kim jesteś, gdzie jesteś, na co się leczysz,
- ktoś, kto idzie na spotkanie z nieznajomym albo wsiada do cudzego samochodu, nie ma jak zostawić informacji, które 112 zobaczy od razu, gdy coś się stanie.

## Pomysł

Jedna funkcja, „Pomoc 112”, z trzema elementami.

### 1. Obraz z kamery na prośbę dyspozytora

Dyspozytor prosi o obraz z kamery. Użytkownik dostaje powiadomienie z mObywatela (albo po otwarciu aplikacji od razu widzi ekran ze zgodą), zezwala jednym dotknięciem i pokazuje, co się dzieje. Zawsze za zgodą, obraz widzi tylko dyspozytor, a transmisję można zakończyć w każdej chwili.

### 2. Cichy czat z lokalizacją

Gdy dzwoniący jest tuż obok agresora i nie może mówić, pisze do dyspozytora. Lokalizację da się pobrać jednym kliknięciem. Jeśli użytkownik wyłączył jej udostępnianie, dyspozytor prosi o jednorazową zgodę, a ustawienie w aplikacji zostaje bez zmian.

### 3. Notatki bezpieczeństwa i dane medyczne

Krótkie notatki, np. „Jadę Uberem z ul. Warszawskiej na Krakowską, kierowca Marek, biała Skoda” albo „Spotkanie z osobą poznaną przez aplikację randkową, mieszka przy ul. Sieleckiej, planowany powrót ok. 23:30”. Notatka może być jednorazowa albo wielokrotnego użytku i jest aktywna tylko przez wybrany czas. Gdy coś się stanie, wystarczy kilka kliknięć, a cała treść trafia do dyspozytora.

Numer telefonu można powiązać z notatkami i danymi medycznymi (grupa krwi, alergie, choroby, leki, osoba najbliższa). Wtedy **nie trzeba nawet otwierać aplikacji**: wystarczy zadzwonić na 112 ze swojego numeru, a system go rozpoznaje i pokazuje dyspozytorowi aktywne notatki oraz dane medyczne.

Zgłoszenie można też powiązać z użytkownikiem ręcznie: dzwoniący podaje imię i nazwisko, a dyspozytor go wyszukuje. To przydatne, gdy dzwoni się z innego telefonu albo gdy świadek pomaga nieprzytomnej osobie.

## Jak to ma działać

Diagramy pokazują docelowy przebieg. W demo wszystkie te kroki są symulowane w jednej stronie.

**Rozpoznanie numeru i notatki**

```mermaid
sequenceDiagram
    actor U as Użytkownik
    participant M as mObywatel
    participant S as System 112
    actor D as Dyspozytor
    U->>M: Dodaje notatkę i włącza ją na wybrany czas
    U->>M: Potwierdza swój numer kodem SMS
    Note over U,D: Później, w sytuacji zagrożenia
    U->>S: Dzwoni na 112 z potwierdzonego numeru
    S->>S: Rozpoznaje numer i pobiera aktywne notatki oraz dane medyczne
    S->>D: Pokazuje dzwoniącego, notatki i dane medyczne
    D->>U: Prowadzi rozmowę bez pytań o podstawowe dane
```

**Obraz z kamery**

```mermaid
sequenceDiagram
    actor D as Dyspozytor
    participant S as System 112
    participant M as mObywatel
    actor U as Użytkownik
    D->>S: Prosi o obraz z kamery
    S->>M: Wysyła prośbę
    M->>U: Powiadomienie z pytaniem o zgodę
    U->>M: Zgadza się jednym dotknięciem
    M-->>D: Obraz na żywo
    U->>M: Może zakończyć transmisję w każdej chwili
```

## Inspiracja

W Danii dyspozytor może poprosić dzwoniącego o obraz z kamery: wysyła SMS z linkiem, po zgodzie telefon przesyła zabezpieczony obraz na żywo, a link wygasa po zakończeniu zgłoszenia ([pilotaż w Kopenhadze, BMC Emergency Medicine 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8419944)). W grudniu 2022 r. duńskie media pisały, że rozwiązanie objęło cały kraj ([Ingeniøren](https://ing.dk/artikel/alarmcentraler-nu-kan-du-sende-live-video-ulykker-hele-landet-112-264014)). Podobne rozwiązanie działa w Norwegii ([Hjelp 113 Video](https://norskluftambulanse.no/en/the-video-solution-hjelp-113-video)).

Ten projekt idzie krok dalej niż samo wideo: kanał jest częścią mObywatela (zgoda i rejestr dostępu w jednym miejscu), a obok obrazu są czat z lokalizacją, notatki i dane medyczne. Rozwiązania duńskie mają jedną przewagę: zwykle nie wymagają instalowania aplikacji, bo wystarcza link w SMS-ie. Dlatego dla osób bez mObywatela warto zachować wariant z takim linkiem.

## Demo: jak je przejść

Strona ma dwa okna: **telefon użytkownika** (po lewej) i **stanowisko dyspozytora** (po prawej). Na wąskim ekranie są jedno pod drugim. Oba działają naprawdę i reagują na siebie.

Najłatwiej przejść przewodnik „Jak to działa?”, który otwiera się na starcie (przycisk **Zrób to za mnie** wykonuje krok za Ciebie, a po zamknięciu przewodnika wrócisz do niego przyciskiem w rogu strony). Można też klikać samodzielnie:

| Scenariusz | Jak uruchomić | Co zobaczysz |
| --- | --- | --- |
| Cichy czat i lokalizacja | Na ekranie logowania dotknij **Pomoc 112** i przesuń suwak **Przesuń, aby napisać (cicho)** | Czat z dyspozytorem. Lokalizacja pobiera się od razu albo po jednorazowej zgodzie |
| Rozpoznanie numeru i notatki | Po prawej kliknij **Z numeru +48 600 123 456** | Dyspozytor widzi, kto dzwoni, aktywne notatki i dane medyczne, bez pytania o aplikację |
| Obraz z kamery | Po prawej kliknij **Poproś o wideo** | Powiadomienie na telefonie, ekran zgody, transmisja (z kamery albo podgląd demonstracyjny) |
| Zerwane połączenie | Na telefonie dotknij **Rozłącz**, po prawej kliknij **Oddzwoń** | Notatki zostają widoczne do końca zgłoszenia |
| Świadek i dane medyczne | Po prawej kliknij **Z innego numeru (świadek)**, wyszukaj „Anna Kowalska” i wybierz osobę: 34 lata, Kraków | Dane medyczne po ostrzeżeniu o wrażliwości, powiadomienie dla właścicielki i wpis w historii dostępu |

Własne notatki dodasz po zalogowaniu: **Usługi → Pomoc 112 → Notatki bezpieczeństwa**. Tam też potwierdzisz numer kodem SMS (w demo: `123456`) i włączysz **Szybki dostęp do notatek**, czyli przycisk na ekranie logowania, który otwiera same notatki (własny kod albo symulacja Face ID).

### Czego nie ma w demo

- Prawdziwych połączeń, SMS-ów, logowania, serwera i integracji z systemem 112. Wszystko jest symulacją w jednej stronie, a obraz z kamery nie opuszcza Twojej przeglądarki.
- Pozostałych funkcji mObywatela. Zakładki i ekrany poza „Pomoc 112” to atrapy.
- Wariantu, w którym dzwoniący z innego numeru podaje swoje imię i nazwisko, a dyspozytor wysyła mu prośbę o kamerę. Demo pokazuje wyszukiwanie po imieniu i nazwisku tylko dla danych medycznych poszkodowanego.

## Zasady projektowe

- **Dyspozytor proponuje, użytkownik decyduje.** Kamera i lokalizacja zawsze wymagają zgody.
- **Minimum danych.** Dyspozytor widzi tylko aktywne notatki oraz dane medyczne, jeśli użytkownik je udostępnia.
- **Notatki wygasają.** Jednorazowe znikają po upływie czasu. Kopia, którą dyspozytor już zobaczył, zostaje w zgłoszeniu do jego końca, także gdy rozmowa się urwie.
- **Przejrzystość.** Wyświetlenie danych medycznych jest zapisywane, a właściciel dostaje powiadomienie: kto, gdzie i kiedy je zobaczył (w demo przy wyszukiwaniu po imieniu i nazwisku).
- **Numer trzeba potwierdzić.** Niezweryfikowany numer nie jest rozpoznawany, więc nie przekazuje notatek.
- **Brak śledzenia.** Kod demo nie wysyła żadnych danych na serwer.

## Ograniczenia i pytania otwarte

1. **Rozpoznanie po numerze.** Kod SMS potwierdza, że numer należy do użytkownika, ale nie że to on z niego dzwoni (podszycie się pod numer, przeniesienie numeru). W produkcji potrzebne byłyby poziomy zaufania, np. pełne dane tylko dla zgłoszeń z aplikacji albo po potwierdzeniu powiadomieniem.
2. **Dane wrażliwe i prawo.** Dane o zdrowiu to szczególna kategoria danych w RODO. Trzeba ustalić podstawę prawną, okres przechowywania kopii u dyspozytora i zasady dostępu. Notatki mogą też zawierać dane osób trzecich, więc użytkownik powinien dostać ostrzeżenie, a treść powinna być ograniczona do niezbędnej.
3. **Nadużycia.** Fałszywe zgłoszenia, notatki wprowadzające w błąd i zbyt szeroki dostęp dyspozytorów do danych wymagają rejestru, limitów i kontroli.
4. **Tryb cichy.** Powiadomienia, dźwięki i prośby o kamerę nie mogą zdradzić osoby, która się ukrywa.
5. **Integracja z systemem 112.** Funkcja wymaga współpracy z operatorami systemu powiadamiania ratunkowego i powinna korzystać z istniejących kanałów (np. aplikacji Alarm112), a nie tworzyć kolejnej ścieżki.
6. **Protokoły dyspozytorów.** W Danii to dyspozytor decyduje, kiedy wideo ma sens, a badacze zwracają uwagę, że wymaga ono dostosowania protokołów. Potrzebne byłyby szkolenia i pilotaż.
7. **Dostępność.** Czytniki ekranu, polski język migowy, tłumaczenie dla cudzoziemców.

## Pomysły na dalszy rozwój (poza zakresem demo)

- wariant dla osób bez mObywatela: link w SMS-ie, jak w Danii,
- „check-in” po wygaśnięciu notatki: aplikacja pyta „Wszystko w porządku?”, a bez odpowiedzi powiadamia bliską osobę,
- tłumaczenie czatu dla cudzoziemców i wideo dwustronne dla tłumacza polskiego języka migowego,
- tworzenie notatki ze zrzutu ekranu (np. przejazdu Uberem),
- dane medyczne dzieci i podopiecznych oraz karta ratunkowa na ekranie blokady,
- skróty systemowe do „Pomocy 112” (widżet, przycisk akcji).

## Technologia i uruchomienie

Całość to jeden plik `index.html` (HTML, CSS i JavaScript, bez bibliotek i bez serwera). Działa w nowoczesnych przeglądarkach na komputerze i telefonie. Kamera wymaga bezpiecznego połączenia (HTTPS lub localhost).

Lokalnie:

```bash
git clone https://github.com/krzysiekk22d/mobywatel-112.git
cd mobywatel-112
python3 -m http.server 8000
```

Następnie otwórz <http://localhost:8000>.

## Licencja i zastrzeżenia

Kod jest udostępniony na licencji MIT (zob. [LICENSE](LICENSE)). Licencja nie obejmuje nazwy i logo „mObywatel”, które użyto wyłącznie ilustracyjnie.

To niezależny projekt. Nie jest oficjalną aplikacją ani usługą administracji publicznej i nie jest powiązany z Ministerstwem Cyfryzacji, Centralnym Ośrodkiem Informatyki, MSWiA ani centrami powiadamiania ratunkowego. Wszystkie osoby, numery telefonów, adresy i dane medyczne w demo są fikcyjne.

## Autor i kontakt

Prototyp powstał na konkurs [mObywatel Challenge](https://mobywatel.ai/). Autor: [@krzysiekk22d](https://github.com/krzysiekk22d). Uwagi i pomysły zostaw w zakładce [Issues](https://github.com/krzysiekk22d/mobywatel-112/issues). Szczególnie mile widziane opinie osób, które pracują w centrach powiadamiania ratunkowego albo obsługują zgłoszenia alarmowe.

## English summary

A clickable concept of a single feature in Poland's mObywatel app. During a 112 emergency call the dispatcher can request live video from the caller (with consent), chat silently with a caller who cannot speak, retrieve their location, and instantly see the caller's pre-written safety notes and medical data once the caller's verified phone number is recognised. Inspired by video-assisted 112 calls in Denmark. The demo is a single static HTML page with fictional data: no server, no real calls, and not an official service.
