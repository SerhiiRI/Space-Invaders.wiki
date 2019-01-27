### RPi, informacje na start

Jako pierwsze zostają zaimportowane biblioteki oraz zadeklarowane zmienne globalne. Następuje sprawdzenie, pod który port zostało podłączone arduino, by dopiero po tym odpalić główny blok kodu.

```Python
isConnection = False
try:
   ser = serial.Serial("/dev/ttyACM0",9600)
   isConnection = True
   print("Connected to port ttyACM0")
except:
   try:
       ser = serial.Serial("/dev/ttyACM1",9600)
       isConnection = True
       print("Connected to port ttyACM1")
   except:
       try:
           ser = serial.Serial("COM3",9600)
           isConnection = True
           print("Connected to port COM3")
       except:
           print("Brak polaczenia z portem.")

if isConnection:
   main()
```
Na początek wywołane zostanie nowe okno terminala, i za pomocą narzędzi ”xdotool” zasymulowano wpisanie komend odpalających skrypt wywołania gry oraz zmiany rozmiaru okna na jej potrzeby.

Kolejne polecenia konfigurują piny odpowiedzialne za włączanie wiatraka. Podczas nadania napięcia na GPIO 21, tranzystor npn przełączy odprowadzenie napięcia ze źródła 5V tym samym zamykając obwód i uruchamiając wiatrak. 


Rys. Podłączenie wiatraka do RPi

<img width=300 src="https://github.com/SerhiiRI/Space-Invaders/blob/master/images/image3.png">


Aplikacja działa wielowątkowo by spełniać nadane wymagania, dlatego też funkcja odpowiadająca za odczytanie serial portu jak i ta odświeżająca stan diod oraz LCD działają po wywołaniu ich z pomocą poleceń ThreadPool z biblioteki Threading.

Sam LCD korzysta z biblioteki AdaFruit_CharLCD, która wymaga jedynie wskazanie, które piny do czego są podłączone. Funkcja ”.message” przyjmuje wartość tekstową, później wyświetlaną na wyświetlaczu.


Rys. Podłączenie LCD

<img width=300 src="https://github.com/SerhiiRI/Space-Invaders/blob/master/images/image16.png">

```Python
# Raspberry Pi pin configuration:
lcd_rs        = 25#GPIO
lcd_en        = 24#GPIO
lcd_d4        = 23#GPIO
lcd_d5        = 17#GPIO
lcd_d6        = 18#GPIO
lcd_d7        = 22#GPIO
lcd_backlight = 2

# Define LCD column and row size for 16x2 LCD.
lcd_columns = 16
lcd_rows    = 2

# Initialize the LCD using the pins above.
_lcd = LCD.Adafruit_CharLCD(lcd_rs, lcd_en, lcd_d4, lcd_d5, lcd_d6, lcd_d7, lcd_columns, lcd_rows, lcd_backlight)
```

Oba wywołane wątki działają asynchronicznie w pętli. Ich zatrzymaniem zajmują się wcześniej zadeklarowane zmienne globalne _LiSTENING oraz _TEMP. Dopóki ich wartości trzymają w sobie wartość True, pętla będzie nieskończona, a wątki się nie zamkną.

Pętla w wątku głównym zatrzymuje się w momencie oczekiwania na wartość wprowadzaną z klawiatury, a oczekuje jedynie ”0”, które zamknie cały program. Wyłączenie wątków odbędzie się w momencie, gdy globalna zmienna ”_PROSESS” przyjmie wartość False. Zakończy to pętlę i wątki zarazem, w ten sposób, że funkcja dobiegnie końca. Ustawią one globalne zmienne ”_LISTENING” oraz ”_TEMP” na False, co da znać programowi głównemu, że może bezpiecznie zakończyć swoją część.

```Python
def main():
   open('gamestatus','w').write('1')
   id_cmd='xdotool getactivewindow'
   id_cmd = subprocess.run(id_cmd.split(' '), stdout=subprocess.PIPE)
   id_cmd = str(id_cmd.stdout)
   global _WINID
   _WINID = id_cmd[2:-3] #Window id
  
   GPIO.setmode(GPIO.BCM)
   GPIO.setup(21, GPIO.OUT)
   GPIO.output(21, GPIO.LOW)
  
   global _PROCESS
   global _LISTENING
   global _TEMP
   global _pool1
   global _pool2
   global _menuInput
  
   _pool1.apply_async(readArdu)
   _pool2.apply_async(readTemp)
  
   os.system('xdotool key ctrl+alt+t')
   time.sleep(1)
   path = os.getcwd()
   os.system('xdotool type \'cd {}\''.format(path))
   os.system('xdotool key Return')
   os.system('xdotool type \'python3 si_run.py\'')
   os.system('xdotool key Return')
  
   _lcd.clear()
   _lcd.message('Run the game!')
  
   while _menuInput!='exit':
       print()
       print("0. Exit")
       try:
           _menuInput = int(input())
       except:
           print('-')
       if _menuInput == 0:
           quitapp()
   GPIO.output(21, GPIO.LOW)
   print('App closed.')
   _lcd.clear()
   _lcd.message('App closed.')
   time.sleep(2.0)
   _lcd.clear()
```
### RPi, Link Listen!
Funkcja ”readArdu()”, wywoływana w osobnym wątku służy do odczytywania serial portu, na który nadaje Arduino. Po zadeklarowaniu zarówno swoich jak i globalnych zmiennych, zacznie się wykonywać pętla while do momentu, w którym globalna ”_PROSESS” zwraca True. By pętla nie pożerała masakrycznej ilości zasobów, a zarazem nie było opóźnień w odczycie kliknięć, czas przerwy został ustawiony na 3ms. Do tego posłużyła biblioteka time z funkcją sleep.

Odczytywanie podobnie jak w Arduino odbywa się po znaku. Pierwszy warunek sprawdza czy jest coś nadanego na porcie. Jeśli tak to do zmiennej tymczasowej ”tmp” wpisywany jest owy znak, po konwersji na string. Pierwsze dwa znaki wskazują na bajtowy zapis, dlatego też sprawdzamy znak trzeci i jeśli nie jest to ”\”, zostaje on dopisany do zmiennej ”data”. W przeciwnym razie jeśli ”data” nie jest pusty, program sprawdza czym są dwa pierwsze znaki. Po dopasowaniu wzorca wykonuje odpowiednie instrukcje. 

Dla wzoru komunikatu ”s-”, do pliku ”bright”, wpisany jest trzeci znak ze zmiennej ”data”, czyli wartość liczbowa natężenia światła.

Dla wzoru komunikatu ”b-”, symulowany jest przycisk, z pomocą narzędzi xdotool wywoływanych z terminala. Znak wysyła Arduino, dlatego wystarczy podać to co zostanie przechwycone. Python pozwala na realizację komend z poziomu terminala za pomocą biblioteki ”os”, np. os.system(”xdotool key a”).

Wyjście z pętli i zatrzymanie procesu odbywa się po odczytaniu przez while zmiennej ”_PROCESS” jako False. W ten zmienną ”_LISTENING”, również ustawi na False by proces główny wiedział, że jeden z wątków się zakończył.



```Python
def readArdu():
   global _PROCESS
   global _LISTENING
   tmpBright = ''
   data = ''
   print(">>Start Listening.")
   while _PROCESS:
       #  on rpi
       time.sleep(0.003)
       if ser.inWaiting()>0:
           tmp = str(ser.read())
           if tmp[2]=='\\':
               if data:
                   mode = data[0]+data[1]
                   if(mode=='s-'):
                       try:
                           if tmpBright != data[2]:
                              tmpBright = data[2]
open('bright','w').write(data[2])
                       except:
                           print('Open faild')
                   elif(mode=='b-'):
                       try:
os.system('xdotool key {}'.format(data[2]))
                       except:
                           print('Press faild')
               data = ''
           else:
               data = data + tmp[2]
   _LISTENING = False
   print('Stop Listening')
```
### RPi, Pan życia i temperatury:
Pobieranie temperatury odbywa się na żądanie. by zaoszczędzić pracy, drugi wątek co 500ms wysyła również stan diod odzwierciedlając ilość życia gracza oraz odświeża informację na ekranie LCD.

Mowa o funkcji ”readTemp()”. Podobnie jak poprzednia, deklaruje swoje zmienne oraz wskazuje globalne i podobnie jak ostatnio działa dopóki globalna ”_PROCESS” zwraca True. Stan zdrowia, punktów oraz przeciwników odczytany zostaje z pliku wymiany ”DATA”. Zajmie się tym funkcja split. 

Diody życia, co 500ms są wygaszane z pomocą wiadomości ”c-” i zaraz potem zapalane w odpowiedniej konfiguracji, na co pozwala prfix ”l-” z dopisanymi numerami diod. Zapobiega to błędom, które czasem wynikają z obciążenia RPi. 

Na LCD wysłane zostaną dane o ilości przeciwników oraz żyć za pomocą funkcji message z biblioteki AdaFruit. W wypadku, gdy życia będą wartością zero, wyświetli się napis ”Game Over” oraz liczba zdobytych punktów.

Krok przedostatni to pobranie temperatury i tu z pomocą przychodzi biblioteka psutil oraz GPIO. Pierwsza z pomocą funkcji ”sensors_temperatures()” pobiera wartość cieplną CPU i w wypadku, gdy przekroczy 50⁰C, pin GPIO 21 zostaje ustawiony na HIGH co znaczy tyle, że daje napięcie. W przeciwnym razie LOW by wyłączyć. Sam wiatrak podłączony jest do napięcia 5V, czyli do pinu numer 2. GPIO 21 połączone zostało z tranzystorem PNP, spełniającym rolę włącznika. Przy włączonym GPIO 21, tranzystor PNP zamyka obwód, wiatrak dostaje napięcie.

Na koniec zostaje wysłana wiadomość ”p-” wywołująca pomiar natężenia światła przez Arduino, które zostanie nadane na serial port i odczytane w ”readArdu()”. Podobnie jak poprzednio, po wyjściu z pętli globalna ”_TEMP” otrzyma wartość False, co pozwoli programowi głównemu na zakończenie działania.

Dla automatyzacji, przy zamknięciu gry, z wykorzystaniem xdotool zamykamy drugi terminal (tam gdzie była gra), a następnie aktywowany zostanie terminal pierwszy, do którego wpisane zostanie 0. Zakończy to cały program. 


```Python
def readTemp():
   global _PROCESS
   global _LISTENING
   global _TEMP
   global _pool1
   global _pool2
   global _menuInput 
   global _lcd
   global _WINID
   fan = False
   life = 0
   maxTemp = 50
   info = ['0','0','0']
   sendMsg('t-')
   time.sleep(0.7)
  
   print(">>Start Temp Reading.")
   while _PROCESS:
       try:
           filedata = open('DATA').read()
           quitme = open('gamestatus').read()
           if quitme[0] == '0':
               print(">>Game quit.")
               os.system('xdotool key ctrl+c')
               os.system('xdotool type \'exit\'')
               os.system('xdotool key Return')
               os.system('xdotool windowactivate {}'.format(_WINID))
               os.system('xdotool key 0')
               os.system('xdotool key Return')
       except:
           filedata = '0;0;0'
                  
       filedata = filedata.split(';')
       if len(filedata)==3:
           info[0] = filedata[0] #life
           waitme = 0.1
           if info[0] == '3':
               life = 3
               time.sleep(waitme)
               sendMsg('c-')
               time.sleep(waitme)
               sendMsg('l-','123')
               time.sleep(waitme)
           elif info[0] == '2':
               life = 2
               time.sleep(waitme)
               sendMsg('c-')
               time.sleep(waitme)
               sendMsg('l-','23')
               time.sleep(waitme)
           elif info[0] == '1':
               life = 1
               time.sleep(waitme)
               sendMsg('c-')
               time.sleep(waitme)
               sendMsg('l-','3')
               time.sleep(waitme)
           elif info[0] == '0':
               life = 0
               time.sleep(waitme)
               sendMsg('c-')
               time.sleep(waitme)
               sendMsg('t-')
               time.sleep(0.7)               
           if info[1] != filedata[1]:
               info[1] = filedata[1] #score
           if info[2] != filedata[2]:
               info[2] = filedata[2] #enemies
  
       temp = psutil.sensors_temperatures()
       temp = temp['cpu-thermal']
       temp = temp[0]
       temp = temp[1]
       if temp>=maxTemp and fan==False:
           GPIO.output(21, GPIO.HIGH)
           fan = True
       elif temp<maxTemp and fan==True:
           GPIO.output(21, GPIO.LOW)
           fan = False
       _lcd.clear()
       if life:
           _lcd.message('Life: {}  T:{}\nEnemies: {}'.format(life,temp,info[2]))
       else:
           life = -1
           _lcd.message('Game Over\nYour Score: {}'.format(info[1]))
           time.sleep(5)
       sendMsg('p-','')
       time.sleep(0.5)
      
   _TEMP = False   
   fan = False
   print('Stop Temp Loop')
```
