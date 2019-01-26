### Oprogramowanie

Główna architektura aplikacji zawiera kod oraz programy napisane w różnych językach, stosowanych pod konkretne zadanie, dla konkretnego środowiska interpretacji czy też wymagań sprzętowych. Tak, według ostatniego założenia, wykorzystujemy C-podobny język do pisania kodu, dla kompilacji pod platformę Arduino.

Kolejnym wybranym językiem dla rozwiązywania szeregu problemów był python.	Jako główny język uruchamiania oraz kontroli projektu język przedstawia cały szereg narzędź w postaci zewnętrznych lub integrowanych bibliotek czy mechanizmów abstrakcji (np. GPIO) sprzętem lokalnym lub zdalnym (odczytywania COM-porta. (inaczej serial-porta)) cyfrowe sygnały układu Arduino modeli UNO.

Dla oprogramowania samego ”Space Invader” oraz wzywania demonów był wykorzystywany język funkcyjnego paradygmatu, polegającym na czystym oraz leniwym lambda-liczeniu. Język pozwolił opisać bezbłędne wykonywanie szeregu obliczeń oraz dekoracji z wykorzystywaniem importowanych bibliotek dla I/O (input / output) operacyj w środowisku terminalu Linux.

### Informacje o sprzęcie.

Do projektu zostały wykorzystane dwa urządzenia, Arduino Uno oraz Raspberry Pi B+, znajdujące się na obrazach poniżej. Zaś na kolejnej stronie znajdują się dodatkowo użyte elementy.

- Arduino Uno
  - Dane techniczne: Zasilanie 5V, Taktowanie: 16MHz, Piny cyfrowe: 14(w tym 6 wyjść PWM), Analogowe piny: 6, Pamięć: 32KB, Mikrokontroler: ATmega328P, USB typ B, Przycisk reset.
- Raspberry Pi 3 B+
  - Dane techniczne: Zasilanie 5V, 2.5A, Pamięć RAM: 1 GB, CPU: Quad Core, 1.4 GHz, Piny cyfrowe: 40, Karta microSD, Ethernet, Moduł WiFi, Interfejs USB: 4x USB, Bluetooth, Port HDMI, Interfejs I2C, Interfejs UART, Interfejs SPI, Interfejs LCD, Interfejs kamery.
- Fotorezystor x1
- Wyświetlacz LCD 2x16 x1
- Potencjometr x1
- Przycisk x4
- Rezystor 10kΩ x1
- Rezystor 330Ω x3
- Diody zielona, żółta i czerwona x1
- Wiatrak 5V x1
- Tranzystor PNP
