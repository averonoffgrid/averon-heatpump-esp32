# Audyt CHPC i projekt migracji AVERON

Status: analiza statyczna, nie jest to firmware gotowe do sterowania sprężarką. Nie modyfikuje zainstalowanych pakietów ESPHome.

## Materiał źródłowy

CHPC_firmware.ino (2438 linii, V1.6), CHPC_firmware_rev2.0.ino (3042 linie, V2.0W, zmiany przypisywane Waldkowi), README, schemat PCB v1.3, BOM, zdjęcia montażowe i prototypów, schemat rozmieszczenia czujników, archiwum Gerber (inwentaryzacja, nie DRC). Oryginał: https://github.com/gonzho000/chpc . Nagłówki obu programów: copyright Gonzho 2018–2019, GPL-3.0-or-later. Zachować informacje o autorstwie i licencję przy publikacji pochodnego kodu; nie publikować niepotrzebnych danych użytkownika ani archiwum w całości.

## Porównanie

| Parametr | V1.6 | V2.0W |
|---|---:|---:|
| Maks. nastawa | 45°C | 55°C |
| Domyślna nastawa CO | 26,5°C | 21,5°C |
| Min. dolne źródło | -8°C | 1°C |
| Min. ssanie | -7°C | -10°C |
| Maks. woda gorąca | 50°C | 55°C |
| Min. karter po 5 min | 30°C | 24°C |
| Limit szacowanej mocy | 1170 | 2000 |
| Blokada startu po zasilaniu | 300 s | 90 s |
| Min. postoju | 300 s | 900 s |
| Min. pracy | 3600 s | 600 s |
| Wyprzedzenie pompy zimnej | brak | 45 s |
| Dobieg pompy zimnej | brak | 60 s |
| Dobieg pompy gorącej | 3000 s | 3000 s |
| EEV pełne/półkroki | 4 fazy | 8 faz |
| EEV max | 480 | 500 |
| EEV oczekiwanie/min. robocza | 47/52 | 50/70 |
| EEV precyzyjne zamknięcie/otwarcie | 50/60 s | 4/7 s |

Waldek dodaje CWU, sezon lato/zima, bufor, rewersję 4D, sekwencje pompy, menu, EEPROM, półkroki i refaktoryzację EEV. CWU: domyślne 40°C, histereza 2 K, interwał 2 h, maks. cykl 1 h, wymuszenie poniżej 32°C. Bufor: start wg góry, stop wg dołu. Nie kopiować żadnego limitu jako zatwierdzonego dla DNK28FDEMT. INVERTER_COMPRESOR (zakomentowany, l.39, 1983) wyłącznie pomija wykrycie braku startu; nie reguluje obrotów. Procent w l.2158 dotyczy EEV.

## Problemy do poprawy (numery linii V2.0W)

- l.1930–1947: Irms × 220 daje jedynie przybliżenie mocy pozornej; nie nadaje się do wyznaczania mocy rzeczywistej/COP inwertera. Progi minimalnej mocy (l.560, 2639, 2334) nie są wiarygodnym potwierdzeniem pracy sprężarki przy modulacji. Po odczycie limitu EEPROM (l.1693) próg pochodny nie jest przeliczany w tym miejscu.
- l.2327–2335: flagi decyzji EEV liczone przed aktualizacją T_EEV_dt. l.1437–1454: delay(50) ogranicza szybkość względem zadeklarowanego 20 ms; l.1190–1212 i 2245–2247: blokujące ponowienia pomiarów i sygnalizacja błędu. Usunąć blokujące operacje z pętli regulacji.
- l.2435–2447 i l.1342: logika grzałki karteru nadal istnieje, ale w aktywnym BOARD_TYPE_G fizyczne wyjście steruje zaworem CWU.
- l.2503–2520 i 2721–2728: drugi etap startu nie sprawdza ponownie żądania, wszystkich limitów i rzeczywistego przepływu. Górna pompa startuje po ustawieniu flagi sprężarki. W nowym projekcie konieczne potwierdzenie przepływu i gotowości po obu stronach wymienników przed startem.
- l.2650–2685: flaga CWU zmienia pozycję zaworu podczas możliwej pracy sprężarki. l.2733–2743: STOP i przełączenie 4D zlecane razem; brak potwierdzenia postoju i sekwencji wyrównania ciśnień przed przełączeniem. Nowa maszyna stanów.
- l.2752: porównywanie bezwzględnych znaczników millis() ryzykowne po przepełnieniu (~49,7 dnia dla 32 bit). Użyć odejmowania unsigned.
- l.2627–2632: kontrole delta T pomp wyłączone w komentarzu. Nie ma pomiaru przepływu i ciśnień. l.2201–2236: wykrywanie -127 nie obejmuje wszystkich przypadków błędnych lub nieaktualnych pomiarów. Wymagać świeżych wartości i blokady przy braku obowiązkowego czujnika.
- l.2092–2098: reset zeruje czasy; nie może omijać blokady ponownego rozruchu. l.1773–1778: błędne MAGIC powoduje nieskończoną pętlę zamiast diagnostyki z bezpiecznym stanem.
- TODO z nagłówka: ciągła praca pompy górnego obiegu w chłodzeniu niezaimplementowana; zakres ochron i chłodzenie wymagają weryfikacji. Nie uznawać kodu za zwalidowany eksploatacyjnie na naszym sprzęcie.

## Port

- Zachować algorytmy żądania CO, bufora, CWU i koncepcję histerezy EEV; rozdzielić żądanie, stan rzeczywisty i sprzętową zgodę.
- KAmod ESP32-C3 DIN: GPIO2 SCL, GPIO3 SDA; UART GPIO20 RX, GPIO21 TX, GPIO10 DE/RE. GPIO8 LED komunikacji; potwierdzić fizycznie rozbieżność oznaczenia OUT1/GPIO7 przed podłączeniem obciążeń. Cztery wyjścia niskostronne, bezpośrednio nie do 230 V.
- I2C wewnątrz szafy: DS2482-100 lub DS2482-800 (ESPHome ds248x od 2026.8), zasilane trzyprzewodowo DS18B20 do pomiarów wodnych; RTD/PT1000 lub inne właściwe sondy i kondycjonowanie dla wysokich temperatur; ADS1115 + zabezpieczone tory 4–20 mA dla HP/LP; MCP23017 + wejścia izolowane/stopnie wykonawcze. Nie wykorzystywać GPIO expander jako niezależnego obwodu bezpieczeństwa. EEV: sterownik zgodny z typem zaworu i zasilaniem, awaryjne zamykanie zgodnie z DTR, nie z wyjść GPIO.
- Układ studnia czerpalna/zrzutowa: jedna pompa obiegowa studni, bez pompy głębinowej. Nie zakładać dodatkowej pompy górnego źródła bez zatwierdzenia hydrauliki; potwierdzenie przepływu po stronie odbiornika jest nadal wymagane. Tryby odzysku ciepła wymagają osobnej mapy zaworów i logiki kierunków.
- CAREL PSD0022400: dokument +0300050EN rel.2.3, https://i-acs.co.uk/store/documentation/datasheets/carel/%2B0300050EN.pdf , rozdz.5.13, 7.2–7.3. Rej.100 run/stop; 102 częstotliwość 0,1 Hz; 104 stan 0 stop/1 run/2 alarm; 105 alarm; 108 częstotliwość; 109 prąd; 110 moc silnika; 125/126 nastawa przed/po rampie; 149 identyfikacja (4022). Rej.29 timeout komunikacji, 0 wyłącza ochronę. Weryfikacja rzeczywistej wersji i parametrów przed zapisami. Nie mylić mocy silnika z mocą pobraną z sieci; do COP całego systemu licznik energii i przepływ z delta T.
- 0% = żądanie stop; dodatnie zapotrzebowanie przeliczyć na częstotliwość w zatwierdzonej obwiedni pracy, z rampą, ograniczeniem prądu, ciśnień i temperatur; bez założenia liniowej mocy cieplnej. Nie ustalać min/max Hz bez danych sprężarki.
- SH = temperatura ssania minus temperatura nasycenia z ciśnienia LP; SC = temperatura nasycenia z HP minus temperatura cieczy; odpowiednia charakterystyka czynnika, ciśnienie absolutne i dew/bubble dla mieszanin. Historyczne delta T z CHPC pozostaje diagnostyką.
- Maszyna stanów: OFF/LOCKOUT → PRECHECK → przygotowanie zaworów i przepływu → przygotowanie EEV → START_REQUEST → potwierdzenie RUN → RUNNING → STOP_REQUEST → potwierdzenie postoju → POSTRUN → LOCKOUT. FAULT z każdego stanu; awaria z priorytetem nad czasem min. pracy. Oddzielić awaryjne zatrzymanie sprzętowe od zwykłego stopu Modbus.
- Sterownik lokalny bez HA. Nie przywracać automatycznie RUN po resecie. Aktualizacja OTA tylko przy potwierdzonym bezpiecznym postoju. HA do nastaw, diagnostyki i żądań, nie bezpośredniego sterowania wyjściami.

## Etapy i weryfikacja

1. Zweryfikować Modbus w trybie read-only, wersję, mapę i skalowanie na egzemplarzu.
2. Port algorytmu zapotrzebowania i maszyny stanów w C++, testy na symulowanych wejściach bez wyjść.
3. Rozszerzenia pomiarowe, kalibracja, świeżość i obsługa błędów.
4. Testy sprzętowe I/O z odłączoną sprężarką, EEV na stanowisku.
5. Dopiero po zatwierdzeniu obwodów ochrony, hydrauliki, modelu EEV, czynnika i danych sprężarki — kontrolowane zapisy Modbus i uruchomienie przez osobę kompetentną.

Niezależna ochrona HP, ochrona termiczna, odpowiednio zaprojektowana funkcja STO/odłączenia oraz ochrona przed zamarzaniem i brakiem przepływu pozostają obowiązkowe. STO nie zastępuje odłączenia zasilania przy pracy serwisowej. Pakiet testowy LED z timeoutem 30 s jest wskaźnikiem diagnostycznym, nie mechanizmem bezpieczeństwa.
