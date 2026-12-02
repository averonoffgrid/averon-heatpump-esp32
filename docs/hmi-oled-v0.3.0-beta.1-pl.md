# AVERON HMI OLED 128×128 – v0.3.0-beta.1

Pakiet dodatkowy `packages/averon-hmi-oled-v0.3.0-beta.1.yaml` dopisz do listy files istniejących siedmiu pakietów. Nie zastępuje żadnego z nich. ESPHome 2026.10.1: interfejsy API sprawdzone statycznie; kompilacja i testy sprzętowe nadal wymagane. Font Roboto Mono jest pobierany przez ESPHome z Google Fonts podczas przygotowania kompilacji.

## Podłączenie

Adafruit 4741 SSD1327 (0x3D), Adafruit 4991 + mechaniczny PEC11 z przyciskiem (0x36). Wspólna magistrala expansion_bus: SDA GPIO3, SCL GPIO2, GND, 3.3 V. Nie stosować 5 V ani 24 V na magistrali. Zweryfikować prąd zasilania, pull-up i spadki napięć. Urządzenia podłączyć przed startem; OLED oznaczony FAILED podczas inicjalizacji wymaga restartu.

## Obsługa

Obrót: wybór jednego z 7 ekranów lub pozycji menu. Krótki przycisk: wejście do menu, wejście do edycji / zakończenie edycji. Obrót w edycji zmienia istniejącą encję HA natychmiast. Długi przycisk: powrót; przy Kasuj TEST długi przycisk kasuje wyłącznie model, przy wyłączonym zezwoleniu, wymuszeniu awarii i RUN feedback. 30 s bezczynności w menu: ekran główny; 120 s: ekran wyłączony. Pierwszy ruch lub przycisk budzi ekran. 32 pozycje, trzy na raz. Odwrócenie enkodera z HA. Brak sprzętowego RUN i zapisu CAREL. Sześć nastaw modelu zapamiętywanych, tryby i zezwolenia nie są przywracane. Wartości temperatur rzeczywistych wyłącznie z przypisanych sensorów; brak wartości jako --. Nie ma jeszcze rzeczywistych HP/LP, SH, COP, napędu EEV ani pełnego menu parametrów eksploatacyjnych.

## Rozszerzenia

- OLED 4741 i enkoder 4991 z PEC11.
- DS2482-100 0x18 lub MIKROE-1892 (DS2482-800, lokalne substitutions averon_ow_chip: ds2482-800, averon_ow_address: "0x18"; sprawdzić zworki, wybrać 3.3 V). Tylko kanał 0 w aktualnej wersji.
- ADS1115 0x48; MCP23017 0x20. A0/A1: pomiar pętli z rezystorem 150 Ω tylko przez odpowiednio zabezpieczony tor. GPA0..7: niskonapięciowe styki, nie wejścia 24 V.
- DS18B20 trzyprzewodowo, do wodnych i umiarkowanych temperatur; dla tłoczenia i wysokich temperatur PT1000 z odpowiednią sondą i przetwornikiem. Czujniki przylgowe dociskać i izolować cieplnie, sprawdzić zakres przewodu oraz średnicę rur. Nie stosować jako jedynego zabezpieczenia.
- PCA9685 i FRAM opcjonalne: obecnie wyłącznie diagnostyka ACK; nie są konieczne do HMI.
- Czujniki ciśnienia, przepływu, napęd EEV, izolowane tory wejść/wyjść oraz niezależne zabezpieczenia dobierać po ustaleniu parametrów hydrauliki i chłodnictwa.

## Testy

Sprawdzić kompilację i zajętość Flash/RAM, skan I2C, stan błędów, kierunek obrotu, krótkie/długie naciśnięcie, budzenie, timeout i synchronizację HA. Symulacja przy odłączonych urządzeniach wykonawczych. Pełny bufor SSD1327 ma 8192 B; przy 100 kHz natywna transmisja może blokować pętlę około sekundy lub dłużej. Odświeżanie ograniczono do zmian z enkodera (maks. raz na sekundę) i okresowo co 5 s; przed fizycznym sterowaniem trzeba zmierzyć opóźnienia i rozważyć transfer częściowy, szybszą magistralę po weryfikacji wszystkich urządzeń lub osobny HMI. Brak testu czasu reakcji zabezpieczeń. OLED ACK nie potwierdza prawidłowej treści wyświetlanej.
