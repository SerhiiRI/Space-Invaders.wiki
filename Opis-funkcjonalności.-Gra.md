### Ogólny opis

 Haskell - czysto funkcyjny język programowania nazwany tak w cześć amerykańskiego matematyka Haskella Carriego. Dla kompilacji języka był wykorzystywany GHC(The Glasgow Haskell Compiler) oraz go wersja interpretatora GHCI, która idzie w zbiorem narzędzi oraz bibliotek w zestawie pakietu instalacyjnego “Haskell Platform”.

Jako IDE dla danego języka był wykorzystywany Spacemacs z dołączonym pakietem haskell narzędzi, który jest nieco ulepszoną wersją edytora GNU\Emacs.
Python - wieloparadygmalny język programowania wysokiego poziomu. Dla interpretacji kodu źródłowego był wykorzystywany

python-interpreter(PVM) o wersji 3.6. oraz nakładki konsolowe ipython oraz python.
Środowiskiem końcowym występuje Raspbian Stretch, wersji Linux Kernel 4.14. 
A kubek z którego ja piłem kawę kiedy to pisałem był wyprodukowany w Chinach, pod zamówienia firmy “THC” z miejscem siedziby w Kijowie.

Dołączona lista bibliotek Haskell-a:
- [ansi-terminal](http://hackage.haskell.org/package/ansi-terminal)
- [terminal-size](http://hackage.haskell.org/package/terminal-size)

Dołączona lista bibliotek Pythona-a:
- [Adafruit_Python_CharLCD](ttps://github.com/adafruit/Adafruit_Python_CharLCD)
- [raspberry-gpio-python](https://pypi.org/project/RPi.GPIO/)
- psutil

Głównymi metodami w grze są funkcje:
- main
- menu
- finishGame
- mainLoop
- level


**main** - jest początkowym punktem startowym. podobnie do metody main z Języków Java, C, C#. Funkjca zadaje konfiguracje dla odłączenia buforów(standardowo 512 B) dla I/O danych. Oraz funkcja odpala główne menu gry w ciele podobnego do try-catch instrukcji imperatywnego języka instrukcji “catch”. Funkcja jaką pierwszy argument pobiera funkcję którą będzie wykonywała menu, jako drugi parametr - handler obsługi błędów.

**menu** - wobec swojej celi, którą ona wykonuje według użytkownika, czyli renderowania graficznego przedstawienia menu oraz wyboru z której listy decyzyjnej; funkcja wykonuje poszczególne kosmetyczne działania dla terminali, jak np ukrycia kursoru func. hideCursorPoint z biblioteki ANSI narzędzi, oraz zapamiętywanie trybu ECHO(niewidoczność symbolów) okna terminalu, otrzymania potocznego rozmiaru okna, oraz parsowania(wyciągania danych z monady) go do tupli, oraz obsługę rozmiaru okna(przypadek kiedy okno za małe i wyjścia z programu).

Główną działalnością tej części kodu jest zbierania (ustawienia) danych konfiguracyjnych oraz odpalenia funkcji Level lub obsługa wyjścia z gry.

**level** - funkcja służy zbiornikiem konfiguracyj dostarczonych z menu głównego lub z poprzednio wygranego poziomu, który był odpalony w pętli mainLoop. która tak naprawde przedstawia poziom dla grania(patrzeć niżej). Func. Level wykonuje funkcje konfiguracji dwóch typów danych z pojedynczymi konstruktorami danych. 

- _Setting_ z polami 
  - health - ilość życia na poziom dla gracza
  - offset - odstęp statków przeciwników
  - score  - ilość zebranych punktów (co 10 każdy poziom)
  - window - rozmiar okna(typ Dimension)
  - rndgen - randomowy generator (w związku z determinizmem języka generator trzeba trzymać w pamięci)
  - file_DATA - plik na potrzeby python-konfiguracji 
  - file_bright - ścieżka do pliku z param. jasności
  - file_key - plik z wciśniętym klawiszem 

- _LoopSetting_ z polami: 
  - (counter, animSTG, cospi) - liczniki dla odliczania np Animacji czy zdarzenia
  - (track, down) - liczniki dla wyznaczeń miejsca polożenia statków w terminalu. Pola potrzebne do obliczeń

<img width=300 src="https://github.com/SerhiiRI/Space-Invaders/blob/master/images/image2.png">

### Główna pętla
**mainLoop** - główna pętla zmiany stanów, czyli sama gra. W pierwszej kolei ta pobiera i rozlicza, czy robi krokową decyzje o tym w jakim miejscu muszą znajdować się statki kosmiczne. funkcja mainLoop przedstawia sobą zbiór zmian dla poszczególnych komponentów gry, oraz natychmiastowe renderowania i obsługę ich. 
Jaką argument funkcja pobiera zmienne typu loopSetting, dla wspierania licznikowego mechanizmu pod zapotrzebowania np. animacji czy zmiany wektoru na osi położenia statków. Np. Pole cospi zmiennej typu loopSetting, która w przypadku dochodzenia granicy, zmienia swój stan o -1. Następnym argumentem jest zmienna typu Setting, pola której wykonują przechowywania danych stosowanych do wymiany z otoczeniem, stosującym do ogólnej konfiguracji samej iteracji pętli oraz poszczególnych argumentów. 
Kolejnymi dwóma argumentami występuje statek użytkownika oraz lista statków wrogów. Sam statek jest przedstawiony w postaci typu danych Ship, w modulu Ships.
Typ danych Ship przedstawiony jednym klasem-konstruktorem Ship z poszczególnymi polami:

Ship (
- point - też typ danych(Point) przedstawionych tuplem typu (Int, Int) dla X oraz Y osi
- viewShip - co jest listą z wyglądem statka
- shipSprite - kolider, reprezentacja fizycznego obj.
- viewBullet - lista z wyglądem strzału.
- bullets - stek dla konstruktorów typu Bullet.
- lifes - liczba pozostałych żyć

) 

mainLoop, pobierając poszczególne argumenty, najpierw definiuje i zmienia pod trwały cykl pętli własnej stan pól loopSetting. Wewnętrzne zmiany zapisane do lokalnych zmiennych, później po liczeniu zwróconych, lub inaczej powiedzieć “wpakowanych” nadal do funkcji dla wywoływania kolejnej iteracji lub przekazania innym funkcjom.
Mimo logiki, jak np. strzały z broni, czy wyliczania trajektorii przesunięcia wróżych statków, funkcja wykonuje pobierania klawisza od gracza nie zatrzymując przy tym pętli

<img width=800 src="https://github.com/SerhiiRI/Space-Invaders/blob/master/images/image8.png">

Problem zatrzymania pętli w punkcie pobierania symbolu z klawiatury stal prawie głównym momentem o decyzji wybrania architekturnej modeli programu. Ten problem rozwiązywała funkcja hReady, modułu System.IO, która dopytywała o gotowości standardowego strumienia stdin. Dla kontroli pobierania symbolów sterowalnych z klawiatury, była stworzona funkcja ifReadyDo. Która zależnie od pustości (czyli wskazówki System.IO.hReady) odsyłała obróconego w Maybe monade pobranego przez użytkownika, symbol. 

<img width=800 src="https://github.com/SerhiiRI/Space-Invaders/blob/master/images/image20.png">

keyboardController(wywolana w pętli mainLoop) - funkcja, jaką argumenty, przyjmuje rozmiar okna w konstruktorze danych Vector.Dimension, symbol, statek gracza(Ships.Ship). Ogólnym przeznaczeniem jest wybór, oraz kontrola(wewnętrzna funkcja inSection), która sprawdza czy jest statek w polu pierwszego argumentu, czyli rozmiaru okna, oraz przesuwa statek o miejsce według kontroli z boku użytkownika.
Po wykonywaniu działań nad statkami, zaczyna się renderowania głównych elementów. Takich jak statek gracza oraz wróże statki, razem ze strzałami. Również w zbiór funkcyj które wykonują odrysowania komponentów, działają funkcji które wykonują czyszczenia powierzchni terminalu w odpowiednich miejscach z celu zaoszczędzania potrzebnych na to dzialania zasobów.
Wszystkie te funkcję są przeliczone w importowanym z początku pliku main.hs.
Po ukończeniu działalności, mainLoop zapisuje aktualizowane dane Setting czy LoopSetting dla dalniejszych iteracyj i też podejmuje decyzje o tym co dalej wykonywać, decydując o stanach listy przeciwników oraz stanie gracza.

<img width=800 src="https://github.com/SerhiiRI/Space-Invaders/blob/master/images/image6.png">

**Lista funkcyj głównego modułu(main):**
- finishGame
- main
- exit
- level
- mainLoop
- keyboardController
- ifReadyDo

**Moduł Ships (/Library/Ships)**

Moduł zawiera funkcje związane bardziej ze zmianą stanów typów danych w trakcie gry. Większość, funkcyj wykorzystuję główna pętla gry mainLoop. 

Zawartość modułu:
- Bullet(Bullet) - eksportowany jeden konstruktor typu Bullet
- Ship(Ship) - eksportowany jeden konstruktor typu Ship
- defaultUserShip
- defaultBulletView
- defaultUserSprite
- defaultShip
- renderShipM
- addBulletStack
- addBulletOnEnemyStack
- renderBulletCountM
- renderEnemyBullets
- renderGamerBullets
- renderLifeCountM
- clearBetweenEnemyShips
- clearEnemyShips
- runAndCleanBullet
- getShipsLimitersPoint
- moveEnemyShips
- createEnemyShipTemplate
- renderAllEnemyShips
- intersectEnemyShips
- killing

**Moduł Vector (/Library/Vector)**

Moduł zawiera typy danych do przechowywania miejscowości komponentów według rozmiarów terminalu. Też moduł zawiera funk. do renderowania meni oraz go zawartości.

Zawartość modułu:
- Point(Point) - eksportowany jeden konstruktor typu Point
- Dimension(Dimension) - eksport. konstruktor typu Dimension
- X - typ, równy klasie typów Int
- Y - typ, równy klasie typów Int
- parseWindow
- clearScreenToBegin
- textIntro - odrysowania meni
- textFinish - odrysowania komunikatu finishGame
- isCompatibleWindow

Komunikacja z zarządzającym programem na pythonie. 
Sposobem komunikacji, między dwoma programami są pliki danych statystycznych z gry(/DATA), statusu gry (/gamerstatus) i również jasności (/bright). 

_/Data_ - zapisy do pliku odbywają sie węwnątrz funkcji mainLoop. Dane zapisywane do pliku trafiają w notacji “3;40;4”, czyli “<życia>;<punkty gry>;<liczba przeciwników>”

_/bright_ - plik odczytywany po stronie gry, który zawiera w sobie liczbę, która wskazuje teraźniejsze oświetlenia mieszkania, według którego jest pobierany kolor dla statków.

_/gamerstatus_ - zapis do pliku odbywa się po wyjściu z menu głównego. Gra zapisuje do pliku wartość “0”, dla wysłania do python-programu odpowiedniego sygnału.
