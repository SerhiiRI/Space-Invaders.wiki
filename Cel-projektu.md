### Charakterystyka problemu

Arduino Uno, czyli pierwsza część projektu. Urządzenie to posłuży za kontroler do konsoli, którą jest Raspberry Pi. Zadania jakie czekają do zrealizowania to:
1. Pobieranie i wysyłanie wciśniętego przycisku,
2. Wyświetlanie punktów życia za pomocą diod,
3. Pobieranie intensywności światła.

Projekt tworzy całość dopiero, gdy oba urządzenia ze sobą współpracują. Arduino wyśle na serial port informacje potrzebne do sterowania elementami po stronie Raspberry i odwrotnie. Zadania Raspberry Pi 3 B+:
1. Nasłuchiwanie i reagowanie na wiadomości z serial portu,
2. Kontrola wiatraka na podstawie temperatury CPU,
3. Emulacja przycisków odebranych z Arduino,
4. Zapisywanie i odczytywanie plików wymiany,
5. Przekazanie informacji o natężeniu światła,
6. Obsługa LCD 2x16.
