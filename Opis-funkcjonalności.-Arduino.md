
# Arduino Uno:
### Arduino Uno, przyciski sterowania

Arduino w tym projekcie będzie odgrywało rolę pada do konsoli. Do realizacji tej części posłużyły nam trzy przyciski podłączone do płytki

Rys. Połączenie przycisków z Arduino

<img width=300 src="https://github.com/SerhiiRI/Space-Invaders/blob/master/images/image5.png">

Jak widać powyżej, przyciski są podłączone za pomocą przewodów czerwonych wychodzących z cyfrowych pinów 2, 3 i 4, zaś niebieskie odprowadzają napięcie do masy (GND). Wciśnięcie przycisku tworzy przerwanie obwodu. 

Program dla Arduino jest zbudowany z dwóch modułów, ”Setup” oraz ”Loop”. W pierwszym wprowadzamy wartości początkowe, czyli wszystko co ma się wykonać po uruchomieniu bądź zresetowaniu Arduino. Reszta programu odczytująca wskaźniki oraz wykonująca funkcje odbywa się w pętli, którą musimy sterować nasłuchując przerwań oraz serial portu.

Zanim program dotrze do metody setup deklaruję tablicę typu String o nazwie ”key”, do której podaję znaki ”a”, ”d” oraz ”j”. Będą to sygnały przekazywane na serial port, które odczyta Raspberry Pi. Na podobnej zasadzie dodano tablicę typu integer o nazwie ”btn” przechowującą numery pinów 2, 3 i 4 połączonych z przyciskami.

```C
int btn[3] = {2,3,4};
String key[] = {"a", "d", "j","-"};

void setup() {
  for(int i = 0; i<3; i++){
      pinMode(btn[i], INPUT_PULLUP);
      pinMode(led[i], OUTPUT);
    }
 }
```

Pętla ”loop” jest główną częścią arduino, odpowiedzialną za możliwość sterowania. Na chwilę obecną interesuje nas funkcja ”ReadKeyboard()”:

```C
void loop() {
       ReadKeyboard();
}

void ReadKeyboard(){
  if(digitalRead(btn[0])==0){pressBtn(0);}
  else if(digitalRead(btn[1])==0){pressBtn(1);}
  else if(digitalRead(btn[2])==0){pressBtn(2);}
}

void pressBtn(int x){
    Serial.println("b-" + String(key[x]));
    delay(50);
}
```
W funkcji następuje sprawdzenie, który z przycisków zwrócił stan ”0”, czyli przerwanie. Następnie wywołuje metodę ”pressBtn()”, z podanym numerem przycisku (literka w tablicy ”Key”).

Finalna metoda wysyła na serial port wiadomość, czyli prefix ”b-” z dołączoną literka z tablicy ”key”. Prefix pozwoli na odseparowanie przez Raspberry wciśniętego przycisku od innych wiadomości. By nie wyrzuciło dziesiątek wciśnięć na raz, program zatrzymuje się na 50ms.

Po stronie Raspberry również działa pętla. Nasłuchuje serial port o numerze 9600 i reaguje na rozpoznany prefix. Więcej o tym nieco później.

### Arduino Uno, Odbieranie poleceń
W pętli programu, wymagane jest coś co będzie sterowało pewnymi elementami. W tym projekcie są to wiadomości z serial portu. Z odpowiednim prefixem, Arduino jest w stanie rozszyfrować proste polecenia i wykonać jakieś działania.

Dostępu do komunikacji z serial portem to jedna linia kodu na starcie programu (w ”setup”) czyli   ”Serial.begin(9600);”. Ta funkcja wskazuje na jaki port ma zostać wysłana wiadomość i z jakiego odczytywana. Zostanie też wysłana informacja na serial port z prfixem ”i-” (i- info) o tym, że arduinko ruszyło.

```C
int btn[3] = {2,3,4};
String key[] = {"a", "d", "j","-"};

void setup() {
  //Wskazanie serial portu 
  Serial.begin(9600);
  for(int i = 0; i<3; i++){
      pinMode(btn[i], INPUT_PULLUP);
      pinMode(led[i], OUTPUT);
    }

  //Wiadomość wysłana na serial port
  Serial.println("i-Start program.");
 }
```
Wiadomości nadchodzące posiadają swój prefix (który sami ustalamy), czyli dwa pierwsze znaki określające typ wiadomości. Na tej podstawie nasza funkcja wykona odpowiednie działanie. 

By lepiej wszystko uporządkować zerknijmy na funkcje wykonujące się w pętli.

```C
void loop() {
  GetSerialData();
       ReadMessage();
       ReadKeyboard();
}
```

Jako pierwsza wykonana zostanie funkcja składająca wiadomość czyli ”GetSerialData()”. Zerknijmy na nią.

```C
void GetSerialData(){
  if(Serial.available()>0){
    char serialData = Serial.read();
    serialRead += serialData;
    info[0]=true;
    delay(10);
  }else{
    if(info[0]){
      info[1]=true;
    }
  }
}
```
Jeśli pojawi się sygnał na serial porcie zostanie spełniony warunek, który pobierze pojedynczy znak i dopisze go do zmiennej o nazwie ”serialRead” oraz ustawi pierwszą wartość w tablicy o nazwie ”info” na true. Obie zmienne zadeklarowane zostały przed metodą ”setup”.

```C
int btn[3] = {2,3,4};
String key[] = {"a", "d", "j","-"};
String serialRead="";
bool info[] = {false, false};
```

Po odczekaniu 10ms, pętla się powtórzy i dopisywane będą kolejne znaki do momentu aż trafi na pustkę. Wykona się wtedy warunek alternatywny, w którym jeśli warunek mówiący, że pierwsza wartość w ”info” to true, druga też przyjmie true. Jest to niezbędne dla późniejszej funkcji, która dzięki temu rozpozna, że czytanie zostało zakończone i może zacząć interpretować wiadomość.

Tą funkcją jest ”ReadMessage()”, czyli następna po ”GetSerialData()”.

```C
void ReadMessage(){
  if(info[0] && info[1]){
    String tmp = ":(";
    int caseme = 0;
    tmp = String(serialRead[0]) + String(serialRead[1]);
    if(tmp == "l-"){caseme = 1;}else
    if(tmp == "t-"){caseme = 3;}else
    if(tmp == "p-"){caseme = 4;}else
    if(tmp == "c-"){caseme = 5;}
    switch (caseme) {...} //switch, o którym później
    serialRead = "";
    info[0]=false;
    info[1]=false;
  }
}
```

Po spełnieniu warunków, zadeklarowana została tymczasowa zmienna ”tmp”, do której przypisane zostaną dwa pierwsze znaki wiadomości. Tuż pod nią zadeklarowano zmienną dla liczb typu całkowitego o nazwie ”caseme”, służącą do przechowania numeru działania dla bloku switch. Szereg warunków porównuje otrzymany typ wiadomości ze wzorcem i w przypadku dopasowanie, wpisuje do zmiennej ”caseme” odpowiednią wartość liczbową. Ta zaś w bloku switch wskazuje działanie. 

Na koniec ”serialRead” oraz ”info” wracają do wartości początkowych, by port mógł być dalej odczytywany.

Jeśli chodzi o nadanie komunikatu to służy do tego jedna linia kodu ”Serial.println("Message");”.

### Arduino Uno, Diody życia

Poza przyciskami umieszczone zostały również diody oraz czujnik natężenia światła. Skupmy się pierwej na diodach.

Rys. Połączenie ledów z Arduino

<img width=300 src="https://github.com/SerhiiRI/Space-Invaders/blob/master/images/image11.png" >


Diody dodatkowo wymagają podłączenia oporników przed powrotem do masy. W tym module użyto rezystory o mocy 330ohm. Zasilanie poszczególnych diod wychodzi z cyfrowych pinów 5, 6 i 7, podłączonych kolejno do zielonej, żółtej i czerwonej diody.

Nim program przejdzie do ”setup”, zadeklarowana zostanie tablica typu integer o nazwie ”led” do której trafią numery pinów 5, 6 i 7.

```C
int btn[3] = {2,3,4};
int led[3] = {5,6,7};
String key[] = {"a", "d", "j","-"};
String serialRead="";
bool info[] = {false, false};
```

Dla fajnego efektu, po włączeniu arduino w diody zaświecą się kolejno po czym wygasną, a odpowiada za to kilka linii kodu w ”setup”.

```C
void setup() {
  Serial.begin(9600);
  for(int i = 0; i<3; i++){
      pinMode(btn[i], INPUT_PULLUP);
      pinMode(led[i], OUTPUT);
    }
  Serial.println("i-Start program.");

  //zapalenie diod z odstępem w czasie
  for(int i = led[0]; i<=led[2]; i++){
    digitalWrite(i, HIGH);
    delay(50);
  }
  
  //Diody świecą przez chwilę
  delay(100);

  //Wygaszenie diod
  for(int i = led[0]; i<=led[2]; i++){
    digitalWrite(i, LOW);
  }
}
```

Nadszedł czas na opisanie caseów w bloku ze switchem. Po odczytaniu typu wiadomości, czyli dwóch pierwszych znaków z serial portu, nastąpi identyfikacja za pomocą instrukcji warunkowych. W momencie napotkania wzorca ”l-”, zmienna ”caseme” przyjmie liczbę 1, co w rezultacie odpali ”case 1”.


```C
case 1:
  for(int i = 2; i<=4; i++){
     for(int j = 1; j<=3; j++){
         if(String(serialRead[i]).toInt()==j || String(serialRead[i]).toInt()== j+4){
             LedSwitch(j-1);
         }  
     }
  }
  break;
```

Powyższa instrukcja uruchamia pętlę w pętli, która sprawdza kolejne trzy znaki w wiadomości z portu, po dwóch pierwszych wskazujących typ. Mówiąc w prost sprawdza znak trzeci, czwarty i piąty, po czym zamienia je na liczby całkowite i zapala bądź gasi wskazaną diodę zależnie od aktualnego jej stanu (gasi jak włączona i włącza jak zgaszona). Zajmuje się tym funkcja ”LedSwitch()” przyjmująca numer diody od 0 - 2.

```C
void LedSwitch(int x){
    if(digitalRead(led[x])==0){
         digitalWrite(led[x], HIGH);
    }else{
         digitalWrite(led[x], LOW);
    }
}
```
Ten sposób pozwala ustalić logikę po stronie Raspberry. Wystarczy nadać wiadomość zaczynając od typu ”l-” i dodać numer diody która ma zmienić swój stan. Może być pojedyncza bądź więcej. Program je rozszyfruje. Jednak podanie tej samej diody dwa lub trzy razy, tyle samo zmieni jej stan.

Dla diod zostały jeszcze dwie funkcje, a właściwie instrukcja case 3 rozpoznana jako ”t-”i funkcja ”reset()” będąca również osobną instrukcją case 5, rozpoznawaną jako ”c-”. ”Reset()” wygasza wszystkie diody.
```C
case 3:
   reset();
   cor = 0;
   for(int i = 0; i<=4; i++){
      delay(100);
      LedSwitch(i-cor);
      if(i==2){
          LedSwitch(0); cor = 2;
      }
   }
   break;
```

Dzięki tej skomplikowanej instrukcji, diody zaświecą się po kolei po czym po kolei wygasną, jednak przy zapaleniu ostatniej, to jest trzeciej diody, gaśnie pierwsza. Tworzy to efekt wężyka. Reset na początku wygasza wszystkie diody. 


Arduino Uno, Sensor światła:

Rys. 5. Połączenie fotorezystora z Arduino
<img width=300 src="https://github.com/SerhiiRI/Space-Invaders/blob/master/images/image7.png">

Zasilanie podłączone zostało do nóżki fotorezystora. Do drugiej nóżka podpięto rezystor 10ohm, a wyjście poprowadzono do masy (GND) oraz wejścia analogowego A0.

Pobieranie natężenia światła odbywa się po odczytaniu wiadomości zapoczątkowanej ”p-” i w zasadzie tyle. Następuje przekierowanie do case 4.

```C
// Dodano przed funkcją setup
// Pierwsza wartość to numer wejścia analogowego
// Druga wartość to wartość zwracana z sensora
int sensor[] = {0, 0};

case 4:
  sensor[1] = analogRead(sensor[0]);
  Serial.println("s-" + String(sensor[1]));
  break;
```

Wywołane zostaje czytanie z wejścia analogowego, wpisanie wartości do zmiennej i wpisanie jej na serial port. 

