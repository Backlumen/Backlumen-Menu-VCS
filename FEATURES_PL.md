# Shad0w Menu 1.0.3 dla GTA VCS - poradnik

Wydanie PC x64 do gry jednoosobowej. Panel jest po angielsku. Kompilację i wzorce sprawdzono offline. Ładowanie ASI i rozgrywka wymagają testu w grze.

[Start](README.md) · [Zrzuty z gry](README.md#game) · [Galeria menu](README.md#gallery)

## Dokumentacja

**[Rekrutacja, rozkazy, Fort Baxter i nowe funkcje](SQUAD_AND_FORT.md#pl)** · [English](SQUAD_AND_FORT.md#en) · [Русский](SQUAD_AND_FORT.md#ru)

[English](FEATURES_EN.md) / [Русский](FEATURES_RU.md)

Pełna instrukcja obejmuje wszystkie działy menu. Poprawki błędów gry mają osobny rozdział [Game fixes](FEATURES_EN.md#en-1) / [Исправления ошибок игры](FEATURES_RU.md#ru-1).

- W misji Kill Phil pasek Phila tracił 0,25 punktu na obieg pętli skryptu. Korekta używa zegara gry z punktem odniesienia 30 Hz, czyli 7,5 punktu na sekundę. Nadal można przegrać. Druga część misji i plik main.scm pozostają bez zmian.
- W menu F3 prowadzi do opcji w nowych folderach. Nazwy modeli, lokalizacji i broni są ułożone alfabetycznie. Numery misji, balonów i slotów zachowują kolejność.
- Ustawienia działającego pojazdu są w Vehicles. Zamek pobliskiego auta i symbol kłódki znajdziesz w Miscellaneous > Vehicle locks. Odczyty prędkości, pozycji i statystyk są w Camera & HUD > Info displays.

<a id="install"></a>

## Instalacja z ZIP

Przed wypakowaniem sprawdź [sumę SHA256 pobranego archiwum](README.md#check).

1. Zamknij grę i rozpakuj ZIP do osobnego katalogu. Zrób kopię zapisów przed testowaniem zmian stanu gry i misji.
2. Uruchom w PowerShell z katalogu paczki poniższe polecenie. Kontroler czyta plik gry bez uruchamiania. W razie błędu lub niepełnego dopasowania odłóż instalację.

```powershell
.\Shad0wCheck.exe 'C:\Games\GTA VCS\gta_vcs.exe'
```

3. Przenieś starszą wersję trainera poza katalog gry. Skopiuj scripts\Shad0wVCS.asi do podkatalogu scripts przy gta_vcs.exe. Zachowaj wszystkie pozostałe pliki.
4. Jeśli nie masz już loadera ASI, skopiuj Loader\dinput8.dll obok gta_vcs.exe. Nie nadpisuj istniejącego DLL i nie instaluj drugiego loadera. Dołączono Ultimate ASI Loader x64 v10.1.2 z licencją MIT w Loader\LICENSE.txt.
5. Ustaw tryb okienkowy lub bez ramek. Wczytaj grę i po przejęciu kontroli naciśnij F7. Przy pełnym ekranie na wyłączność system może zasłonić panel. Sprawdź %LOCALAPPDATA%\Shad0w Menu\VCS\Shad0w.log, jeśli panel się nie pojawi. Brak pliku może oznaczać, że loader nie uruchomił wtyczki.

Aby odinstalować, po zamknięciu gry usuń wyłącznie dodany Shad0wVCS.asi. Usuń dinput8.dll tylko jeśli pochodzi z tej paczki i inne mody z niego nie korzystają. Profil pozostaje na dysku.

<a id="keys"></a>

## Sterowanie

| Klawisz | Działanie |
| --- | --- |
| F7 | Panel podczas chodzenia i jazdy. Tylko otwarte menu rezerwuje NumPad |
| F3 | Wyszukaj funkcję w otwartym menu. Wybór wyniku prowadzi do ustawienia bez jego aktywacji |
| NumPad 8 / 2 | Góra i dół |
| NumPad 4 / 6 | Zmiana wartości |
| NumPad 5 / 0 | Wybór i powrót |
| PgUp / PgDn | Jedna pozycja w górę lub w dół |
| Enter / Backspace | Wybór i powrót. W polu tekstowym Backspace usuwa znak |
| Esc | W otwartym panelu powrót lub anulowanie edycji. Po zamknięciu działa pauza gry |
| F6 | Airbreak pieszo i w pojeździe |
| WASD, mysz | Przesuwanie i kierunek lotu |
| Strzałki góra / dół, lewo / prawo | Wysokość i obrót |
| Środkowy przycisk myszy | Wyrównanie nachylenia Airbreak |

Włącz Num Lock. N8 oznacza 8 na klawiaturze numerycznej. Stopka pokazuje aktualne przypisania, a poniżej stałe skróty. **GitHub release** w menu głównym otwiera najnowsze wydanie. **Trainer Settings > About** pokazuje wersję i zawiera link **GitHub repository** do dokumentacji Shad0wWorks. W **Player > Visible** klawisz 4 ukrywa gracza, 6 pokazuje, a 5 przełącza.

Domyślnie trainer zapisuje zmiany w `%LOCALAPPDATA%\Shad0w Menu\VCS\settings.ini`. Wyłączenie **Trainer Settings > Auto-save** zapisuje ten wybór. Kolejne zmiany obowiązują tylko w tej sesji, dopóki nie wybierzesz **Save trainer settings** albo ponownie nie włączysz autozapisu. Przy starcie wracają również modyfikatory ze starszych profili z `RestoreMods=0`. Trainer nie powtarza jednorazowych akcji ani nie przenosi stanu konkretnego pojazdu na następny.

**Reset to defaults** wymaga dwóch potwierdzeń w ciągu 3 sekund. Przywraca i zapisuje pełne ustawienia fabryczne z włączonym Auto-save. Zachowuje zapisane auta i lokalizacje.

**Save trainer settings** wymusza zapis ręczny. **Load settings incl. toggles** wczytuje cały profil. **Reload values and keys** pozostawia bieżące przełączniki, tryb kamery i stację radia.

## Ustawienia i funkcje w 1.0.3

W **F7 > Trainer Settings > Game fixes** znajdziesz 11 poprawek. W nowym profilu wszystkie są włączone. Zachowuję wcześniejsze ustawienia. Jeśli inny patch naprawia tę samą rzecz, wyłącz wybraną poprawkę lub użyj **All game fixes**. **Mixed** oznacza, że tylko część poprawek jest włączona. Przy wyłączonym **Auto-save** wybierz **Save trainer settings**. Uruchom GTA VCS ponownie. **Vertical mouse fix** działa od razu i jest też w **FOV & mouse**.

Zostaw **Land Mine** włączone, jeśli inny patch nie naprawia stawiania min. Bez poprawki gra może się zamknąć. Wyłączenie **Minimap arrow** wyłącza też obrys. **Police helicopter** obejmuje model pościgowy, malowanie i sterowanie reflektorem. Ochrona zapisów pozostaje aktywna.

W menu głównym F7 dwukrotnie potwierdź **Offload menu**, żeby wyłączyć trainer do ponownego uruchomienia gry. Oddział zostanie rozwiązany. Zapisz zmiany ustawień przed wyłączeniem.

### Zapis postępu

Poza misją wysiądź z pojazdu, wybierz **Player > Open save menu**, potwierdź dwukrotnie i wybierz slot. Po wczytaniu Vic pojawi się w odblokowanej kryjówce. Trainer sprawdza mechanizm zapisu i dane kryjówki przed otwarciem okna. Jeśli opcja jest niedostępna, użyj zwykłego punktu zapisu w grze.

### Kamera, minimapa i GPS

- **Camera & HUD > FOV & mouse > Vertical mouse fix** skaluje pionowy ruch zwykłej kamery. Zacznij od 63% w **Game mouse Y**. 100% zachowuje sygnał gry. Airbreak i Free Camera mają własne sterowanie.
- W **Camera & HUD > HUD & radar > Minimap style** wybierz Vanilla albo Rect Classic. Prostokątny radar nawiązuje do Rect-HUD 4.0 autorstwa CharlesVercetti. Na ekranie 16:9 szerokość mapy to 32% wysokości ekranu. Znacznik N przesuwa się po krawędzi nad innymi ikonami.
- **GPS route** prowadzi do pinezki ustawionej na mapie gry. Podczas misji pierwszeństwo ma rozpoznany cel zadania. Gdy jego znacznik zniknie, GPS wróci do pinezki, jeśli nadal jest na mapie. Przy kilku celach GPS preferuje najbliższy punkt docelowy przed ruchomymi celami. W promieniu 12 m GPS automatycznie usuwa aktywną pinezkę gracza. Gra zachowuje kontrolę nad celami misji.
- Na mapie pauzy **G** ustawia pinezkę na środku ekranu, a **Delete** ją usuwa. **Teleports > GPS destinations** oraz **Route here** przy współrzędnych, zapisanej pozycji i pojeździe korzystają z tej samej pinezki gry. Trainer zapamiętuje przełącznik GPS.
- W **Camera & HUD > FOV & mouse** włącz **Override FOV**, aby ustawić stały poziomy kąt widzenia. **Scale FOV** mnoży kąt gry lub wartość z Override. Przy 80 stopniach i 125% otrzymasz 100 stopni. Wynik mieści się w zakresie 20-130 stopni. **Current FOV** pokazuje bieżący odczyt renderera. Wyłącz oba przełączniki, aby przywrócić dynamiczny kąt gry.
- GPS działa na okrągłym radarze Vanilla, Rect Classic i na mapie pauzy. Pinezka gracza ma trasę w kolorze #FF43AB. Linia prowadząca do celu misji przejmuje kolor i jasność znacznika z gry. Przy ciemnych kolorach obrys rozjaśnia się. GPS czyta drogi z `data/maps/paths.ipl`, liczy trasę w obu kierunkach i łączy ją z pinezką prostym odcinkiem. Pomija ograniczenia kierunku ruchu i blokady fabularne.
- Silnik gry rysuje zielone kwadraty rekrutów w tym samym rozmiarze co czerwone znaczniki przeciwników.
- Na motocyklu pasażer wstrzymuje ogień w kierunku pleców Vica i do celów w promieniu 2 m. Filtr trafień pocisków rekruta chroni drużynę i pojazd Vica. Wybuchy nadal są niebezpieczne.
- Przy wyłączonym **Radar zoom** Rect Classic używa zasięgu 260 pieszo i do 380 podczas jazdy. Włącz **Radar zoom**, żeby ustawić stały **Radar range**. Większa wartość pokazuje więcej okolicy.
- **Health & armour bars** pokazuje pod radarem zdrowie po lewej i pancerz po prawej. Po wyłączeniu pasków wszystkie cztery krawędzie ramki są różowe.

### Jazda i naprawa

- **Vehicles > Flying cars** pozwala wystartować strzałką w górę. WASD porusza autem, strzałki lewo i prawo obracają je, strzałka w dół zmniejsza wysokość. Po puszczeniu klawiszy auto wyhamowuje do zawisu. Wyląduj przed wyłączeniem.
- **Vehicles > Pay 'n' Spray** naprawia auto lub motocykl kierowcy, dobiera lakier z modelu i czasowo wygasza pościg według zasad garażu. Wymaga 100 dolarów, chyba że gra daje darmową usługę. Opłata dotyczy pościgu lub zdrowia pojazdu poniżej 970. Skrót przypiszesz w **Trainer Settings > Controls > Custom shortcuts > PaySpray**.

### Fort Baxter i oddział

W **Miscellaneous > Shad0w Bot** znajdziesz ustawienia oddziału.

- **Any faction** jest domyślnie wyłączone. Włącz, żeby zwerbować żołnierza, policjanta, ratownika, strażaka lub członka obcego gangu. Użyj **PPM + Caps Lock** poza misją. Po potwierdzeniu werbunku rekrut porzuca stary cel i dostaje rolę członka gangu Vica. Zachowuje wygląd. Zwolnienie przywraca poprzednią frakcję.
- **Default SMG** uzbraja rekrutów bez broni oraz pasażerów bez własnego SMG. Rekrut zachowuje swój SMG w aucie, nawet gdy pieszo używa karabinu. Domyślnie to **Scorpion**. Możesz też wybrać Uzi, Silenced Ingram lub MP5.
- **Copy weapon** kopiuje pistolet, strzelbę, SMG, karabin lub snajperkę. Obaj bądźcie pieszo w odległości do 12 m. Zamknij panel, przytrzymaj **PPM** na rekrucie i naciśnij **Shift + G**. Potwierdzenie podaje numer i broń. Vic zachowuje swoją amunicję. Skopiowany SMG ma pierwszeństwo w aucie, pozostałe bronie wracają po wyjściu.
- **Squad health** pokazuje nad radarem numer rekruta, różowy pasek zdrowia i turkusowy pancerza. Przy 25% zdrowia lub mniej pasek zmienia kolor na czerwony. Otwarcie panelu ukrywa paski.
- **Squad sprint** - Włącz w Miscellaneous > Shad0w Bot, żeby rekruci sprintowali do auta, do celu i gdy muszą dogonić Vica. Reagują na ostrzał auta przez pasażerów. Przy wrogu w zasięgu ręki mogą zmienić broń na losową broń białą. Do odległych celów wracają do broni palnej.
- **Recruit in missions** - Pozwala werbować pieszo ulicznych NPC podczas misji. Postacie skryptowe są chronione. Spawn Lance Vance działa także w rozpoznanych misjach bez fabularnego Lance’a, w tym w Vigilante.
- **Regroup on respawn** sprowadza ocalałych do Vica po śmierci lub zatrzymaniu. Jeśli gra przy odrodzeniu usunie żywego rekruta, trainer spróbuje odtworzyć go przy szpitalu lub komisariacie z tym samym modelem, bronią, zdrowiem i pancerzem.
- **Drive-by fire rate** zmienia tempo strzałów pasażerów od 10% do 100% co 10 punktów procentowych. Domyślnie 30%. Zapisana wartość ma pierwszeństwo. Ustawienie zapisuje się automatycznie.
- **Drive-by accuracy** - Ustaw celność pasażerów od 10% do 100% co 10 punktów. Domyślnie 50%. Po wyjściu z auta rekruci odzyskują wcześniejszą celność. Pasażer zachowuje własny pistolet maszynowy, jeśli go ma. Po czterech sekundach bez celu chowa się do auta. Gdy pojawi się cel, znów się wychyla.
- **Heal squad** - Za 2000 dolarów przywraca 150 HP wszystkim rannym rekrutom. Pancerz pozostaje bez zmian. Jeśli nikt nie potrzebuje leczenia, nie płacisz.

- **Miscellaneous > Fort Baxter** pozwala założyć Army Fatigues #000 i wybrać warunki dostępu. Podjedź do bramy, aby zobaczyć ruch skrzydeł. Znacznik baraków jest dostępny też w aucie, do środka wejdź pieszo. Ikona zapisu jest widoczna przy aktywnym dostępie poza misją.
- **Soldiers** ma tryby Follow access, Always friendly i Game default. Włącz **Any faction** w **Shad0w Bot** i użyj **PPM + Caps Lock** na żołnierzu. Możesz wybrać także żołnierza idącego za dowódcą patrolu. Postacie z misji są wyłączone.
- Gdy dowódca dołączy do Vica, dowodzenie przejmuje najbliższy mu żywy żołnierz pieszy z tego samego patrolu. Pozostali członkowie patrolu dostają rozkaz podążania za następcą. Tylko zwerbowany dowódca zajmuje miejsce w grupie Vica.
- **Miscellaneous > Shad0w Bot > Recruit henchman** wybiera najbliższego dostępnego kandydata w promieniu 12 m. **Early recruitment** pozwala werbować również przed odblokowaniem gangu i rozszerza wybór o cywilów. Aby wskazać konkretną postać, zamknij menu i przytrzymaj PPM, a następnie naciśnij Caps Lock. Domyślnie rekrutacja działa pieszo poza misją i nie tworzy nowych NPC. Komunikat o dołączeniu pojawia się po potwierdzeniu przez grę. **Dismiss henchman** zwalnia wskazanego rekruta.
- Pieszo poza misją wybierz **Spawn Lance Vance**. Obok Vica pojawi się Lance (#137) z 150 HP i 150 pancerza. Zajmuje jedno z trzech miejsc. Opcja działa bez Early recruitment i Any faction. Możesz mieć jednego Lance’a w drużynie. Na początku misji z udziałem Lance’a trainer usuwa swojego rekruta. Po misji możesz go ponownie przywołać. Po zwolnieniu możesz ponownie przyjąć tego samego Lance’a, dopóki jest w pobliżu. Wyceluj w niego z odległości do 12 m i naciśnij PPM + Caps Lock. Zachowa aktualne zdrowie i pancerz.
- **Lance voice** - Ustaw **OFF**, aby wyciszyć kwestie Lance’a w aucie i podczas walki. Wybór zapisuje się automatycznie. Przy **ON** głośność i kierunek dźwięku zależą od położenia Lance’a. Lance dołącza etapami, żeby gra zdążyła uruchomić jego ruch przy pierwszym przywołaniu.
- **Głos Vica** - W swobodnej grze i Vigilante po 20 sekundach ciszy trainer ponawia wybór pasującej kwestii przez system dźwięku gry. Po 35 sekundach trafienie przeciwnika może wywołać komentarz Vica. O odtworzeniu decyduje gra.
- W grupie jest miejsce dla trzech osób. **Miscellaneous > Shad0w Bot** pokazuje licznik i osobne polecenia **Dismiss**. Zielone kwadraty na radarze oznaczają rekrutów. Idą po lewej, prawej i z tyłu. Powyżej 10 m biegną do Vica. Gdy Vic prowadzi i pieszy rekrut zostanie ponad 100 m z tyłu, trener od razu próbuje przenieść go na wolny fotel pasażera. Gdy auto jest pełne, rekrut czeka na wolne miejsce. Gdy Vic idzie pieszo, trener po 1,5 s ponad 100 m poza walką szuka wolnego miejsca za graczem.
- **PPM + Alt** wydaje całej drużynie rozkaz ataku. Przy zamkniętym menu trzymaj PPM na NPC lub pojeździe i krótko naciśnij Alt. Po puszczeniu Alt pojawi się potwierdzenie. Nie musisz strzelać. Nowy rozkaz zmienia cel. Po utracie celu, jego śmierci, zniszczeniu pojazdu lub oddaleniu na 100 m wraca automatyczny wybór celów. Trener pomija rekrutów i pojazdy z członkami drużyny.
- Widoczny napastnik celujący w Vica lub członka drużyny ma pierwszeństwo. Po obronie pomocnicy wracają do aktualnego rozkazu. Pieszo podbiegają do odległego celu i próbują obejść przeszkodę, kiedy ściana zasłania strzał. W pościgu rozpoznają również Miami Vice, BCop, SWAT, DEA i FBI. Nadal reagują na ostrzelane pojazdy, ich kierowców i czerwone znaczniki postaci lub aut. Czerwone oznaczenie może wskazywać też cel do śledzenia. Przy zadaniach wymagających oszczędzenia celu odwołaj grupę wcześniej.
- Rekrut zachowuje swoją broń palną. Jeśli jej nie ma, dostaje wybrany SMG. Trener uzupełnia zapas amunicji, a przeładowaniem i szybkostrzelnością steruje gra. Jeśli sojusznik zasłania cel, strzelec próbuje zrobić krok w bok. Podczas ostrzału nie wraca do szyku. Gdy Vic wsiada za kierownicę, pierwszeństwo ma bieg do wolnego miejsca w pojeździe. Pasażerowie używają SMG. Przy domyślnym tempie 30% odstęp między próbami strzału wynosi co najmniej 200 ms.
- **Shift + L** zmienia zamek auta. Czerwona kłódka pod gwiazdkami oznacza zamknięty zamek, zielona otwarty. Jej widoczność ustawisz w Miscellaneous > Vehicle locks > Door lock icon.
- Automatyczne poprawki dotyczą śmierci pilota VCPD Mavericka i poświat, które zostają w miejscu po utracie kierowcy auta lub motocykla. Pięć błysków VCPD WinterGreen podąża za motocyklem również po upadku kierowcy.

## Dodatki w World > Restored content

Trzy opcje poniżej są domyślnie włączone. Trainer zapamiętuje ich stan.

- **Land Mine and Tear Gas** dodaje poza misjami osiem obracających się paczek po trzy miny. Szukaj ich w Fort Baxter, na lotnisku Escobar, w Viceport, Downtown, Vice Point i Ocean Beach oraz na Starfish i Prawn Island. Gaz znajdziesz w Washington Beach. Podejdź pieszo do przedmiotu. Jeżeli masz inną broń w tym slocie, naciśnij **E**, żeby ją wymienić. Zapas wraca po dwóch minutach. W Ammu-Nation w Ocean Beach, Vice Point i Downtown kupisz już tylko gaz za $250 w **F7 > Weapons**.
- **F7 > Weapons > Spawn mine pickup** tworzy paczkę trzech min 2,5 m przed Vikiem. Podejdź do niej pieszo. Jeśli masz inną broń w tym slocie, naciśnij **E** po zamknięciu menu. Paczka jest nieuzbrojona. Możesz utworzyć do ośmiu paczek, nawet przy wyłączonych zapasach na mapie. Znikają po zebraniu lub oddaleniu się na ponad 180 m.
- Z miną w ręce przytrzymaj **PPM** i skieruj kamerę na ziemię. Miętowy celownik pokazuje miejsce postawienia, czerwony oznacza niedostępne miejsce. Naciśnij **LPM**, żeby postawić minę, a potem odejdź ponad 3 m. Sam **LPM** pozwala szybko postawić minę przed sobą. Gra otrzymuje Vica jako sprawcę wybuchu i sama nalicza statystyki oraz rozgłos.
- **VCN tower Maverick** dodaje śmigłowiec na wolnym lądowisku VCN w Downtown, gdy zbliżysz się do budynku poza misją.
- **Island VCPD colors** przypisuje policyjnemu Maverickowi kolor przy pierwszym wykryciu. Dół kadłuba jest biały, a środek złoty na zachodzie i zielony na wschodzie. Przelot nad drugą wyspę nie zmienia koloru.
- **VCPD searchlight** steruje reflektorem helikopterów pościgowych. ON (domyślnie) zostawia decyzję grze. OFF wyłącza reflektor także w następnych pościgach. Czerwone światło nawigacyjne działa nadal.
- Trafienia rekrutów z broni palnej, także z auta, zwiększają licznik uszkodzeń helikoptera pościgowego. Sam rozkaz ataku nie zadaje obrażeń.

W pościgu gra używa modelu `polmav`. Gdy model nie wczyta się w ciągu 3 sekund, może użyć `chopper`. Maszyny pościgowe mają maksymalnie 500 HP i rozpoczynają upadek po 350 punktach obrażeń od ostrzału lub po śmierci pilota. Wybuch obsługuje gra. Zmiany pościgu są niezależne od przełącznika kolorów.

Paczki min na mapie i z menu korzystają z dwóch warstw poświaty granatu o promieniu większym o 25% i jasności zwiększonej do 150% poprzedniej wartości z limitem pełnej jasności. Po postawieniu mina pozostaje bez poświaty.

Obejście awarii przy rzucie działa niezależnie od opcji zaopatrzenia. Przyciskiem strzału Vic stawia minę przed sobą na ziemi. Mina uzbraja się po 1,4 s i odejściu na ponad 3 m. Po uzbrojeniu reaguje również na Vica. Możesz postawić do 8 min. Znikają po 3 minutach lub gdy oddalisz się na ponad 180 m.

## Funkcje i ograniczenia

W **Movement** są osobne przełączniki **Super Speed** i **Super Jump**. NumPad 4 wyłącza, 6 włącza, a 5 przełącza. Poniżej każdego przełącznika ustaw mnożnik od 50% do 400%. 100% odpowiada zwykłej wartości. Prędkość działa przy klawiszach ruchu trainera (domyślnie WASD). Skok korzysta z przycisku skoku gry. **Jump force** mnoży impuls, więc dwukrotna siła nie odpowiada dwukrotnej wysokości. **Airbreak speed**, hydraulika auta i ustawienia Quake mają osobne wartości. Nawigację strzałkami można włączyć w **Trainer Settings > Controls > Arrow keys in menu**.

- Player > Wanted level > Max Most Wanted Level zmieniasz przez 4 i 6 w zakresie 0-6. Przyciskiem 5 ustawiasz wybrany poziom. Keep max stars go utrzymuje. Restore game limit przywraca poprzedni limit, gdy gra go w międzyczasie nie zmieniła.
- **Player > Skins** zawiera 14 strojów Vica i 146 modeli postaci. Wyjdź z auta, zakończ misję, wyłącz lot i wróć do zwykłej kamery. **Restore Vic** przywraca ostatni zapamiętany strój Vica lub domyślny model.
- **Spawn & manage** zawiera katalog 109 pojazdów, 146 postaci i 356 obiektów. Silnik i kontrola typu modelu mogą odrzucić tworzenie części pojazdów. Zdalne sterowanie jest eksperymentalne.
- Despawn pomija zajęte pojazdy i ponownie użyte uchwyty. Nowe auta są zwalniane do ruchu z myślą o garażach. Gra może je usunąć po oddaleniu. Warunki konkretnej misji nadal obowiązują.
- Vehicles obejmuje ochronę opon, wzmocnienie i odporność na uszkodzenia. Strong vehicle nie gwarantuje braku deformacji. Pełna naprawa korzysta z procedur garażowych aut i motocykli. Pozostałe klasy mają naprawę HP.
- Weapons zawiera 36 pozycji. W **Weapons > Ammo & aiming** No Recoil tłumi drgania kamery, również z innych źródeł. No Spread ustawia celność postaci na 100. Inne składowe rozrzutu, w tym rozrzut śrutu, mogą pozostać.
- Teleports zawiera 105 miejsc i 99 balonów. Włącz Airbreak przed teleportem do balonu. Trainer ustawia gracza 8 m przed balonem na jego wysokości, wczytuje scenę na zewnątrz i zgłasza model do kolejki ładowania, jeśli go brakuje, i czeka do 10 sekund na obiekt utworzony przez 99RED. Numery 53 i 54 wymagają wejścia do Vice Point Mall. Znak [?] oznacza brak wiarygodnego stanu skryptu.
- Dostępne są również kamera, HUD, czas, pogoda, ruch uliczny, skróty i 90 wpisów Mission Loader. Uruchomienie skryptu nie przygotowuje stanu fabuły. Testuj na osobnym zapisie.
- Sygnatury są wyszukiwane przy uruchomieniu. Aktualizacja gry może wymagać nowych wzorców, zmian struktur lub katalogów. Kontroler sprawdza EXE oraz trasę GPS z Fort Baxter do Vice Point. Zgodność skryptów wymaga testów w grze.

## Kolor znacznika gracza

Wybierz **Camera & HUD > HUD & radar > Player blip color**. Zmień kolor klawiszami NumPad 4 i 6, żeby strzałka gracza była widoczna na białych obszarach minimapy. Domyślny kolor to pomarańczowy. Wybierz **Default game blip**, żeby o kolorze decydowała gra lub inny mod. Trainer zapamięta wybór.

Strzałka gracza pojawia się nad innymi ikonami. **Player blip outline** domyślnie dodaje cienki czarny obrys w obu trybach minimapy. Duża mapa ma własną kolejność rysowania.

## Graphics

Przed wczytaniem zapisu otwórz **Settings > Graphics > Screen Format** w menu głównym gry. Strzałkami wybierz **Fullscreen Windowed** i zatwierdź klawiszem **Enter**. Okno bez ramek wypełni bieżący monitor. Wybierz natywną rozdzielczość monitora, żeby uniknąć skalowania. Gra zapisuje tryb Windowed, a wtyczka pamięta wybór okna bez ramek w `%LOCALAPPDATA%\Shad0w Menu\VCS\screen-format.txt`. Żeby wrócić, wybierz **Windowed** lub **Fullscreen** i zatwierdź.

W **F7 > Graphics** włącz **Scene effects**. Wyłącz ten przełącznik, żeby porównać obraz z oryginałem bez utraty ustawień. Własne efekty D3D9 inspirowane [SkyGfx-VCS](https://github.com/gta191977649/SkyGfx-VCS) działają na obrazie sceny przed rysowaniem interfejsu. Materiały i odbicia pozostają po stronie gry.

| Ustawienie | Działanie |
| --- | --- |
| Colour preset / Colour strength | Neutral zachowuje paletę gry. PS2 ociepla obraz, PSP podkreśla chłodne barwy, Cinema łączy chłodne cienie z ciepłymi światłami. LSD płynnie zmienia kolory i faluje obraz. Suwak reguluje siłę wybranej stylizacji. |
| LSD speed | 0% zatrzymuje cykl. Colour strength reguluje intensywność całego efektu LSD. |
| LSD pulse / LSD neon | Fragmenty obrazu na przemian rosną i maleją. Drugi suwak dodaje różowe i turkusowe kontury. Oba efekty dotyczą tylko sceny, bez zmian modeli, kolizji i HUD-u. |
| Radiosity / Bloom | Poświata zależna od pory dnia i pogody oraz miękka otoczka wokół jasnych punktów. Każdy efekt można wyzerować osobno. |
| Sharpen / Vignette / Film grain | Wyostrzenie krawędzi, przyciemnienie rogów i animowane ziarno filmu. |
| Trails / Trail strength | Domieszka poprzedniej klatki. Zmiana stylu i reset urządzenia czyszczą historię obrazu. |
| YCbCr display / Reset graphics | Symulacja ograniczonego zakresu wideo. Dwukrotne potwierdzenie resetu przywraca ustawienia tej strony i wyłącza efekty. |

## Radio

W pojazdach, w tym w radiowozach, nazwy stacji wyświetla gra. Pieszo trainer korzysta z jej czcionki i nazw w języku gry. W razie niedostępności tych funkcji pieszo pojawi się komunikat trainera.

![Wybór sterowania radiem](radio.png)

**Radio > Sync stations** - Przenosi stację między pojazdami. Po wyjściu z auta wyłączone radio piesze pozostaje wyłączone. W pojazdach służb włącz też Unlock service radio. Zsynchronizowane samochody korzystają z zegara stacji.

**Match car volume** ustawia pieszo głośność muzyki z auta. Suwak pokazuje Auto. Po wyłączeniu wraca poprzednia wartość. Opcja działa niezależnie od synchronizacji stacji.

**On-foot radio** włącza muzykę pieszo. Starszy profil zachowuje ostatnią stację, a radio piesze początkowo jest wyłączone. Możesz je też włączyć, wybierając stację pieszo. **On-foot volume** reguluje głośność od 0 do 100% co 5 punktów. Domyślnie to 35%. Każda stacja zaczyna w losowym miejscu po uruchomieniu gry. Gdy wracasz do stacji, słyszysz bieżący fragment audycji. Odtwarzacz gry i zapasowy odtwarzacz MP3 korzystają z tego samego zegara.

**Radio > Mute police chatter** wycisza komunikaty dyspozytora i szum policyjnego radia pieszo i w pojazdach. Syreny, dialogi i stacje muzyczne zachowują swoją głośność. Opcja jest domyślnie wyłączona. Trainer zapamiętuje wybór.

**Radio > Unlock service radio** odblokowuje zwykłe stacje w radiowozach, ambulansach, wozach strażackich i innych pojazdach z policyjną radiostacją. Zmieniaj stację tak jak w zwykłym aucie lub wybierz ją z listy w Radio. Radio taksówek pozostaje bez zmian. Opcja jest domyślnie wyłączona i zapisywana niezależnie od Mute police chatter.

Domyślnie pieszo kółko zmienia broń, a **Alt + kółko** zmienia stację. Możesz to zmienić w **Radio > Wheel mode**. Zamknij menu, żeby użyć kółka. Trainer korzysta ze strumienia gry, a w razie jego niedostępności z pliku MP3 w katalogu Audio. Między skrajnymi stacjami jest pozycja wyłączenia. W samochodzie sterowanie przejmuje radio pojazdu.

| Wheel mode | Kółko myszy pieszo |
| --- | --- |
| Both | Zmiana broni i stacji razem |
| Lock station | Zmiana broni. Stacja pozostaje zablokowana do zmiany trybu. Wciąż możesz wyłączyć On-foot radio |
| Lock weapon | Zmiana stacji bez przełączania broni kółkiem |
| Alt + wheel | Kółko zmienia broń, Alt z kółkiem zmienia stację |

## Crosshair Fix

Crosshair Fix dopasowuje korektę pionu do FOV, proporcji obrazu i skali HUD. Przy strzale w dół w Airbreak linia testu trafienia może zostać wyrównana do kamery. W Operations.log szukaj `realigned=1` oraz `reprojected=1`. Miejsce trafienia i widoczny ślad pocisku wymagają sprawdzenia w grze.

Trainer sprawdza pozycje przed teleportem, tworzeniem i usuwaniem encji oraz Airbreak. Błędne indeksy sektorów trafiają do istniejącej ścieżki awaryjnej gry. Dziennik Operations.log w katalogu profilu zapisuje ostatnie operacje, wraz z PID i czasem od uruchomienia systemu.
