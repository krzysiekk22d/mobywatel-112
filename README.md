# 112 w mObywatelu: wideo, cichy czat i notatki bezpieczeństwa

Klikalna koncepcja **jednej funkcji** aplikacji mObywatel: zgłoszenie alarmowe, w którym dyspozytor 112 może, za zgodą dzwoniącego, **zobaczyć obraz z jego kamery**, **pisać z nim na czacie**, gdy ten nie może mówić, oraz **od razu zobaczyć jego notatki bezpieczeństwa i dane medyczne**.

### ▶ [Wypróbuj demo](https://krzysiekk22d.github.io/mobywatel-112/)

> [!WARNING]
> To prototyp koncepcji, a nie działająca usługa. Nie łączy się z numerem 112 ani nie wysyła zgłoszeń, a wszystkie dane są fikcyjne. **W razie zagrożenia dzwoń pod 112.**

<!-- Dodaj zrzut ekranu do folderu docs/ i odkomentuj poniższą linię:
![Telefon użytkownika i stanowisko dyspozytora](docs/podglad.png)
-->

## Problem

Dyspozytor numeru alarmowego zwykle ma do dyspozycji tylko głos dzwoniącego. W efekcie:

- nie widzi, w jakim stanie jest poszkodowany ani jak wygląda krwawienie czy pożar,
- trudno mu pomóc komuś, kto ukrywa się przed agresorem i nie może mówić, choć mógłby pisać,
- pierwsze sekundy schodzą na pytania: kim jesteś, gdzie jesteś, na co się leczysz,
- nie wie nic o osobie, która poszła na spotkanie z nieznajomym albo wsiadła do cudzego samochodu, bo nie miała jak zostawić tych informacji z wyprzedzeniem.

## Pomysł

Jedna funkcja, „Pomoc 112”, z trzema elementami.

### 1. Obraz z kamery na prośbę dyspozytora

Dyspozytor prosi o obraz z kamery. Użytkownik dostaje powiadomienie z mObywatela (albo po otwarciu aplikacji od razu widzi ekran ze zgodą), zezwala jednym dotknięciem i pokazuje, co się dzieje. Obraz widzi tylko dyspozytor, kamera włącza się wyłącznie za zgodą, a transmisję można zakończyć w każdej chwili.

### 2. Cichy czat z lokalizacją

Gdy dzwoniący jest tuż obok agresora i nie może mówić, pisze do dyspozytora. Jeśli użytkownik ma włączone udostępnianie lokalizacji, dyspozytor może ją pobrać jednym kliknięciem (przy zgłoszeniu czatem trafia do niego od razu). Jeśli je wyłączył, dyspozytor prosi o zgodę jednorazową, a ustawienie w aplikacji zostaje bez zmian.

### 3. Notatki bezpieczeństwa i dane medyczne

Użytkownik zapisuje krótkie notatki, np. „Jadę Uberem z ul. Warszawskiej na Krakowską, kierowca Marek, biała Skoda” albo „Spotkanie z osobą poznaną przez aplikację randkową, mieszka przy ul. Sieleckiej, planowany powrót ok. 23:30”. Notatka jest aktywna tylko przez wybrany czas i może być jednorazowa (znika po wygaśnięciu) albo zapisana jako szablon do ponownego użycia. Gdy coś się stanie, wystarczy kilka kliknięć, a cała treść trafia do dyspozytora.

Numer telefonu można powiązać z notatkami i danymi medycznymi (grupa krwi, alergie, choroby przewlekłe, przyjmowane leki, osoba najbliższa). Wtedy **nie trzeba nawet otwierać aplikacji**: wystarczy zadzwonić na 112 ze swojego numeru, a system go rozpoznaje i pokazuje dyspozytorowi aktywne notatki oraz dane medyczne.

Zgłoszenie można też powiązać z użytkownikiem ręcznie: dzwoniący podaje imię i nazwisko (swoje albo poszkodowanego), a dyspozytor szuka go w systemie. To przydatne, gdy ktoś dzwoni z innego telefonu albo gdy świadek pomaga nieprzytomnej osobie.

## Jak to ma działać

Diagramy pokazują docelowy przebieg. W demo wszystkie te kroki są symulowane na jednej stronie.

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
    S->>M: Pyta o aktywne notatki i dane medyczne dla tego numeru
    M-->>S: Przekazuje je (dane medyczne tylko, jeśli użytkownik je udostępnia)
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
    Note over D,U: Użytkownik rozpoznany po numerze albo wyszukany po imieniu i nazwisku
    D->>S: Prosi o obraz z kamery
    S->>M: Wysyła prośbę
    M->>U: Powiadomienie z pytaniem o zgodę
    U->>M: Zgadza się jednym dotknięciem
    M-->>S: Obraz na żywo
    S-->>D: Obraz na żywo
    U->>M: Może zakończyć transmisję w każdej chwili
```

## Inspiracja

W Danii dyspozytor może poprosić dzwoniącego o obraz z kamery: wysyła SMS z linkiem, po zgodzie telefon przesyła zabezpieczony obraz na żywo, a link wygasa po zakończeniu zgłoszenia ([pilotaż w Kopenhadze, BMC Emergency Medicine 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8419944)). W grudniu 2022 r. portal Ingeniøren pisał, że wideo w połączeniach na 112 działa już w całym kraju ([Ingeniøren](https://ing.dk/artikel/alarmcentraler-nu-kan-du-sende-live-video-ulykker-hele-landet-112-264014)). Podobne rozwiązanie działa w Norwegii ([Hjelp 113 Video](https://norskluftambulanse.no/en/the-video-solution-hjelp-113-video)).

Ten projekt łączy wideo z czatem, lokalizacją, notatkami i danymi medycznymi w jednej aplikacji, w której użytkownik widzi też, kto przeglądał jego dane. Rozwiązania duńskie mają za to ważną przewagę: nie wymagają aplikacji, bo wystarcza link w SMS-ie. Dlatego dla osób bez mObywatela warto zachować wariant z takim linkiem.

## Demo: jak je przejść

Strona ma dwa okna: **telefon użytkownika** (po lewej) i **stanowisko dyspozytora** (po prawej). Na wąskim ekranie są jedno pod drugim. Okna są połączone: to, co zrobisz w jednym, pojawia się w drugim.

Najłatwiej przejść przewodnik, który otwiera się na starcie. Ma główną ścieżkę (28 kroków) i trzy krótkie dodatki (11 kroków): **Pomoc 112 bez logowania**, **szybki dostęp do notatek** i **wyłączona lokalizacja**. Przycisk **Zrób to za mnie** wykonuje krok za Ciebie, **Zamknij przewodnik** kończy go i przywraca stan początkowy demo, a wrócić do niego można przyciskiem **Jak to działa?** w prawym dolnym rogu. Można też klikać samodzielnie:

| Scenariusz | Jak uruchomić | Co zobaczysz |
| --- | --- | --- |
| Cichy czat i lokalizacja | Na ekranie logowania dotknij **Pomoc 112** i przesuń suwak **Napisz do 112** | Czat z dyspozytorem. Lokalizacja trafia do niego od razu, bo udostępnianie jest domyślnie włączone |
| Rozpoznanie numeru i notatki | Po prawej kliknij **Z numeru +48 600 123 456** | Dyspozytor widzi, kto dzwoni, aktywne notatki i dane medyczne, bez pytania o aplikację |
| Obraz z kamery | Gdy trwa zgłoszenie z numeru, po prawej kliknij **Poproś o wideo**, a na telefonie dotknij powiadomienia i **Włącz kamerę** | Powiadomienie, ekran zgody i transmisja z kamery (przeglądarka zapyta o dostęp) albo podgląd demonstracyjny |
| Zgoda na lokalizację | Zaloguj się i w **Usługi → Pomoc 112** wyłącz przełącznik **Lokalizacja**, potem po prawej uruchom zgłoszenie z numeru i kliknij **Poproś o zgodę na lokalizację** | Prośba na telefonie i zgoda jednorazowa, a przełącznik zostaje wyłączony |
| Notatki do końca zgłoszenia | Gdy trwa zgłoszenie z numeru, zaloguj się i na telefonie wyłącz notatkę **Randka** (**Usługi → Pomoc 112 → Notatki bezpieczeństwa**) | Notatka znika z listy na telefonie, ale dyspozytor nadal ją widzi do końca zgłoszenia |
| Zakończenie zgłoszenia | Na zielonym pasku dotknij **Rozłącz** i **Potwierdź** (albo po prawej kliknij **Zakończ zgłoszenie**) | Zgłoszenie się kończy, a telefon pokazuje, co dyspozytor widział. Wpis trafia do **Historii udostępnień** |
| Świadek i dane medyczne | Po prawej kliknij **Z innego numeru (świadek)**, **Wyszukaj** „Anna Kowalska”, wybierz osobę: 34 lata, Kraków, i kliknij **Pokaż dane medyczne** | Dane medyczne po ostrzeżeniu o wrażliwości, powiadomienie dla właścicielki i wpis w historii dostępu |

Własne notatki dodasz po zalogowaniu (logowanie jest udawane: wystarczy kliknąć **Zaloguj się**): **Usługi → Pomoc 112 → Notatki bezpieczeństwa → Nowa notatka**. Na ekranie **Pomoc 112** są też przełączniki udostępniania lokalizacji i danych medycznych oraz pole **Numer, z którego dzwonisz na 112** (domyślnie zweryfikowane, a po zmianie numeru potwierdzisz go kodem SMS, w demo: `123456`). Na ekranie **Notatki bezpieczeństwa**, w sekcji **Dostęp bez logowania**, włączysz **Szybki dostęp do notatek**: na ekranie logowania, pod **Pomoc 112**, pojawi się wtedy przycisk otwierający same notatki. Zabezpieczeniem jest własny kod albo kod lub biometria telefonu (w demo symulowane).

### Czego nie ma w demo

- Prawdziwych połączeń, SMS-ów, logowania, serwera ani integracji z systemem 112. Całość działa w przeglądarce, a obraz z kamery (jeśli na niego pozwolisz) nie opuszcza Twojego urządzenia.
- Prawdziwej lokalizacji. Współrzędne w demo są stałe, a mapa jest atrapą.
- Pozostałych funkcji mObywatela. Dokumenty, usługi, kod QR i wyszukiwanie to atrapy: dotknięcie pokazuje komunikat, że ekran nie jest częścią prototypu. Poza Pomocą 112 i danymi medycznymi nic tu nie działa.
- Wariantu, w którym dzwoniący z innego numeru podaje swoje imię i nazwisko, a dyspozytor wysyła mu prośbę o kamerę. Wyszukiwanie po imieniu i nazwisku jest pokazane tylko dla danych medycznych poszkodowanego.

## Zasady projektowe

- **Dyspozytor proponuje, użytkownik decyduje.** Kamera wymaga zgody za każdym razem. Lokalizację dyspozytor może pobrać tylko wtedy, gdy użytkownik ma udostępnianie włączone, a w przeciwnym razie potrzebna jest zgoda jednorazowa.
- **Minimum danych.** Dyspozytor widzi tylko aktywne notatki oraz dane medyczne, jeśli użytkownik je udostępnia.
- **Notatki wygasają.** Jednorazowe znikają po upływie czasu. Kopia, którą dyspozytor już zobaczył, zostaje w zgłoszeniu do jego końca, także gdy rozmowa się urwie.
- **Przejrzystość.** Wyświetlenie danych medycznych trafia do historii („Kto przeglądał Twoje dane”). Gdy dane przegląda ktoś, kto znalazł użytkownika po imieniu i nazwisku, właściciel dostaje też powiadomienie: kto, gdzie i kiedy je zobaczył.
- **Numer trzeba potwierdzić.** System nie rozpoznaje numeru, którego użytkownik nie potwierdził kodem SMS, więc dyspozytor nie dostaje wtedy notatek.

## Ograniczenia i pytania otwarte

1. **Rozpoznanie po numerze.** Kod SMS potwierdza, że numer należy do użytkownika, ale nie że to on z niego dzwoni (ktoś inny z jego telefonu, fałszowanie numeru, przejęcie karty SIM). W działającym systemie potrzebne byłyby poziomy zaufania, np. pełne dane tylko dla zgłoszeń z aplikacji albo po potwierdzeniu powiadomieniem.
2. **Dane wrażliwe i prawo.** Dane o zdrowiu to szczególna kategoria danych w RODO. Trzeba ustalić podstawę prawną, okres przechowywania kopii u dyspozytora i zasady dostępu. Notatki mogą też zawierać dane osób trzecich, więc użytkownik powinien dostać ostrzeżenie, a treść powinna być ograniczona do niezbędnej.
3. **Nadużycia.** Fałszywe zgłoszenia, notatki wprowadzające w błąd i zbyt szeroki dostęp dyspozytorów do danych wymagają rejestru, limitów i kontroli.
4. **Tryb cichy.** Powiadomienia, dźwięki i prośby o kamerę nie mogą zdradzić osoby, która się ukrywa.
5. **Integracja z systemem 112.** Funkcja wymaga współpracy z operatorami systemu powiadamiania ratunkowego. Warto ją osadzić w istniejącej infrastrukturze (np. razem z aplikacją Alarm112), zamiast tworzyć kolejną, równoległą ścieżkę.
6. **Protokoły dyspozytorów.** W pilotażu w Kopenhadze dyspozytorzy sami wybierali, do których zgłoszeń dodać wideo. Autorzy badania piszą, że przy obecnych standardowych protokołach wdrożenie wideo jest trudne i wymaga edukacji. W Polsce potrzebne byłyby szkolenia i pilotaż.
7. **Dostępność.** Trzeba uwzględnić czytniki ekranu, polski język migowy i tłumaczenie dla cudzoziemców.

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

Kod jest udostępniony na licencji MIT (zob. [LICENSE](LICENSE)). Licencja nie obejmuje godła Polski ani nazwy i znaku „mObywatel”, które użyto wyłącznie ilustracyjnie.

To niezależny projekt. Nie jest oficjalną aplikacją ani usługą administracji publicznej i nie jest powiązany z Ministerstwem Cyfryzacji, Centralnym Ośrodkiem Informatyki, MSWiA ani centrami powiadamiania ratunkowego. Wszystkie osoby, numery telefonów, adresy i dane medyczne w demo są fikcyjne.

## Autor i kontakt

Prototyp powstał na konkurs [mObywatel Challenge](https://mobywatel.ai/). Autor: [@krzysiekk22d](https://github.com/krzysiekk22d). Uwagi i pomysły zostaw w zakładce [Issues](https://github.com/krzysiekk22d/mobywatel-112/issues). Szczególnie mile widziane są opinie osób, które pracują w centrach powiadamiania ratunkowego albo obsługują zgłoszenia alarmowe.

## English summary

A clickable concept of a single feature in Poland's mObywatel app. During a 112 emergency call the dispatcher can ask the caller for live video (with consent), chat silently with a caller who cannot speak, retrieve the caller's location, and instantly see the caller's pre-written safety notes and medical data once the caller's verified phone number is recognised. Inspired by video-assisted 112 calls in Denmark. The demo is a single static HTML page with fictional data: no server, no real calls, and not an official service.
