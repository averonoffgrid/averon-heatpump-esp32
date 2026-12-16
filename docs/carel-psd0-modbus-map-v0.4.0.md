# CAREL PSD0022400 — AVERON Modbus map v0.4.0

Based on CAREL Power+ user manual +0300050EN, rev. 2.3, §§ 5.13–5.15, 7.1–7.3, 8.1. [Manual](https://i-acs.co.uk/store/documentation/datasheets/carel/%2B0300050EN.pdf). Addresses are zero-based, slave 1, 19200 8N2, FC03/FC04 reads, FC06 writes. The live package uses FC03 and FC06. Register labels and ranges below describe implemented firmware behavior, not a validated compressor profile. There are 51 configuration registers, 4 command registers, 37 read-only status registers. Reserved addresses omitted.

## Implementation and limits

- All 92 registers polled automatically. 13 contiguous blocks of up to 16 registers. Fast status 100–111 every 1 s; other live telemetry 2 s; network diagnostics 5 s; settings/history 30 s, nominal after completion. No offline polling suppression. Actual periods depend on response times.
- 49 number entities: 48 configuration parameters plus frequency setpoint. Non-optimistic readback. Individual writes require explicit single-use arming within 60 s, fresh identity 4022, stopped motor, inhibited STO, no autotuning, valid ranges and mode-specific constraints. No queued writes restored on reboot. No automatic write retries.
- Additional buttons: STOP (100=0), alarm reset (101=1 then 0, after confirming serial settings unchanged). Confirmation is register readback, not assurance that the fault has disappeared. STO alarm is expected to persist while STO is open.
- No RUN, reverse operation, factory reset, autotuning, or edits to communication registers 30–32. R8 may only be set to zero; R29 cannot be set to zero. R6/R7 and R102 checked against current frequency limits. R45 checked against rated current, R4 checked against motor mode. AC-only parameters restricted to applicable modes.
- R46 Rs is phase-to-phase resistance per CAREL §4.2 (not half that value). R49 intentionally raw because the manual's printed scale is inconsistent with its example. R114 signed, other words interpreted unsigned as previously implemented. The limits of the inverter are not the safe limits of a specific motor.
- In case of communication failure do not rely on the last known binary status flags; check connectivity and age. Numeric values cleared on sustained status loss or repeated group failures. Hardware STO is mandatory independent of software. Use only with disconnected motor and no output loads for bench tests.
- This package has passed static source checks, not ESPHome compilation or bench validation yet. Verify all readings against the known snapshot before attempting any write. Do not copy previous motor settings to SIAM without validated profile.

| Address | Label | Manual access | Display unit | Raw multiplier | v0.4.0 controls / display bounds |
|---:|---|---|---|---:|---|
| 0 | Tryb sterowania silnikiem | R/W | kod/RAW | 1 | number; 0–2, krok 1 |
| 1 | Czestotliwosc bazowa | R/W | Hz | 0.1 | number; 25–500, krok 0.1 |
| 2 | Napiecie bazowe | R/W | V | 1 | number; 25–500, krok 1 |
| 3 | Prad znamionowy silnika | R/W | A | 0.1 | number; 5.6–22.5, krok 0.1 |
| 4 | Wspolczynnik mocy | R/W | kod/RAW | 0.01 | number; 0–1, krok 0.01 |
| 5 | Limit pradu | R/W | % | 0.1 | number; 0–200, krok 0.1 |
| 6 | Maksymalna czestotliwosc | R/W | Hz | 0.1 | number; 0–500, krok 0.1 |
| 7 | Minimalna czestotliwosc | R/W | Hz | 0.1 | number; 0–500, krok 0.1 |
| 8 | Zezwolenie na obroty wsteczne | R/W | kod/RAW | 1 | number; 0–1, krok 1 |
| 9 | Redukcja predkosci - prog temperaturowy | R/W | °C | 1 | number; 0–10, krok 1 |
| 10 | Czestotliwosc zabroniona | R/W | Hz | 0.1 | number; 0–500, krok 0.1 |
| 11 | Pasmo zabronione | R/W | Hz | 0.1 | number; 0–500, krok 0.1 |
| 12 | Profil predkosci F1 | R/W | Hz | 0.1 | number; 0–500, krok 0.1 |
| 13 | Profil predkosci F2 | R/W | Hz | 0.1 | number; 0–500, krok 0.1 |
| 14 | Profil predkosci F3 | R/W | Hz | 0.1 | number; 0–500, krok 0.1 |
| 15 | Przyspieszenie 1 | R/W | Hz/s | 0.1 | number; 0–50, krok 0.1 |
| 16 | Przyspieszenie 2 | R/W | Hz/s | 0.1 | number; 0–50, krok 0.1 |
| 17 | Przyspieszenie 3 | R/W | Hz/s | 0.1 | number; 0–50, krok 0.1 |
| 18 | Przyspieszenie 4 | R/W | Hz/s | 0.1 | number; 0–50, krok 0.1 |
| 19 | Opoznienie 1 | R/W | s | 1 | number; 0–600, krok 1 |
| 20 | Opoznienie 2 | R/W | s | 1 | number; 0–600, krok 1 |
| 21 | Opoznienie 3 | R/W | s | 1 | number; 0–600, krok 1 |
| 22 | Tryb profilu predkosci | R/W | kod/RAW | 1 | number; 0–3, krok 1 |
| 23 | Hamowanie | R/W | Hz/s | 0.1 | number; 0–50, krok 0.1 |
| 24 | Kod czestotliwosci przelaczania | R/W | kod/RAW | 1 | number; 0–2, krok 1 |
| 25 | Redukcja czestotliwosci przelaczania | R/W | kod/RAW | 1 | number; 0–1, krok 1 |
| 26 | Konfiguracja przekaznika | R/W | kod/RAW | 1 | number; 0–8, krok 1 |
| 27 | Alarm PTC zezwolenie | R/W | kod/RAW | 1 | number; 0–1, krok 1 |
| 28 | Opoznienie alarmu PTC | R/W | s | 1 | number; 0–600, krok 1 |
| 29 | Timeout komunikacji | R/W | s | 1 | number; 0–600, krok 1 |
| 30 | Kod baudrate | R/W | kod/RAW | 1 | read only; transport locked |
| 31 | Kod parzystosci | R/W | kod/RAW | 1 | read only; transport locked |
| 32 | Adres bazowy | R/W | kod/RAW | 1 | read only; transport locked |
| 33 | Tryb zatrzymania | R/W | kod/RAW | 1 | number; 0–1, krok 1 |
| 34 | Flying restart | R/W | kod/RAW | 1 | number; 0–1, krok 1 |
| 35 | Podbicie V/f | R/W | % | 0.1 | number; 0–25, krok 0.1 |
| 36 | Korekta czestotliwosci V/f | R/W | % | 0.1 | number; 0–100, krok 0.1 |
| 37 | Korekta napiecia V/f | R/W | % | 0.1 | number; 0–100, krok 0.1 |
| 45 | Prad magnesujacy | R/W | A | 0.1 | number; 0–22.5, krok 0.1 |
| 46 | Rezystancja stojana Rs miedzyfazowa | R/W | Ω | 0.001 | number; 0–38.5, krok 0.001 |
| 47 | Rezystancja wirnika | R/W | Ω | 0.001 | number; 0–38.5, krok 0.001 |
| 48 | Indukcyjnosc Ld Ls | R/W | mH | 0.1 | number; 0–613, krok 0.1 |
| 49 | Wspolczynnik rozproszenia RAW | R/W | kod/RAW | 1 | number; 0–250, krok 1 |
| 50 | Indukcyjnosc Lq | R/W | mH | 0.1 | number; 0–613, krok 0.1 |
| 51 | Czas magnesowania | R/W | ms | 1 | number; 0–30000, krok 1 |
| 53 | Limit pradu regeneracji | R/W | % | 0.1 | number; 0–200, krok 0.1 |
| 54 | Limit pradu kontroli przepiecia | R/W | % | 0.1 | number; 0–200, krok 0.1 |
| 55 | Wzmocnienie Kp | R/W | % | 0.1 | number; 0.1–200, krok 0.1 |
| 56 | Czas Ti | R/W | ms | 1 | number; 1–1000, krok 1 |
| 57 | Prad startowy | R/W | % | 0.1 | number; 0–100, krok 0.1 |
| 58 | Limit czestotliwosci pradu startowego | R/W | % | 0.1 | number; 0–100, krok 0.1 |
| 100 | Polecenie RUN STOP odczyt | R/W | kod/RAW | 1 | STOP only (0) |
| 101 | Polecenie RESET odczyt | R/W | kod/RAW | 1 | alarm reset only (1→0) |
| 102 | Zadana czestotliwosc | R/W | Hz | 0.1 | number; 0–500, krok 0.1 |
| 103 | Stan polecenia autotuning | R/W | kod/RAW | 1 | read only; autotune inhibited |
| 104 | Stan falownika kod | R | kod/RAW | 1 | sensor |
| 105 | Kod alarmu | R | kod/RAW | 1 | sensor |
| 106 | Rejestr statusu | R | kod/RAW | 1 | sensor |
| 107 | Rejestr predkosci | R | kod/RAW | 1 | sensor |
| 108 | Czestotliwosc silnika | R | Hz | 0.1 | sensor |
| 109 | Prad silnika | R | A | 0.1 | sensor |
| 110 | Moc silnika | R | kW | 0.01 | sensor |
| 111 | Napiecie silnika | R | V | 1 | sensor |
| 113 | Napiecie szyny DC | R | V | 1 | sensor |
| 114 | Temperatura falownika | R | °C | 1 | sensor |
| 115 | Czas pod napieciem | R | h | 1 | sensor |
| 116 | Czas pracy napedu | R | h | 1 | sensor |
| 117 | Czas pracy od alarmu | R | h | 1 | sensor |
| 118 | Licznik energii reszta | R | kWh | 0.1 | sensor |
| 119 | Licznik energii MWh | R | MWh | 1 | sensor |
| 120 | Adres sieciowy | R | kod/RAW | 1 | sensor |
| 121 | Adres DIP | R | kod/RAW | 1 | sensor |
| 122 | Kod bledu Modbus | R | kod/RAW | 1 | sensor |
| 123 | Licznik bledow Modbus | R | kod/RAW | 1 | sensor |
| 124 | Kod aktualnej czestotliwosci przelaczania | R | kod/RAW | 1 | sensor |
| 125 | Czestotliwosc przed rampa | R | Hz | 0.1 | sensor |
| 126 | Czestotliwosc po rampie | R | Hz | 0.1 | sensor |
| 132 | Czestotliwosc wirnika | R | Hz | 0.1 | sensor |
| 134 | Tetnienia szyny DC | R | V | 1 | sensor |
| 137 | Historia alarm 1 | R | kod/RAW | 1 | sensor |
| 138 | Historia alarm 2 | R | kod/RAW | 1 | sensor |
| 139 | Historia alarm 3 | R | kod/RAW | 1 | sensor |
| 140 | Historia alarm 4 | R | kod/RAW | 1 | sensor |
| 141 | Wersja bootloadera | R | kod/RAW | 1 | sensor |
| 142 | Wersja firmware kod | R | kod/RAW | 1 | sensor |
| 143 | Checksum firmware | R | kod/RAW | 1 | sensor |
| 144 | Wersja sterowania silnikiem | R | kod/RAW | 1 | sensor |
| 145 | Numer seryjny slowo 1 | R | kod/RAW | 1 | sensor |
| 146 | Numer seryjny slowo 2 | R | kod/RAW | 1 | sensor |
| 147 | Numer seryjny slowo 3 | R | kod/RAW | 1 | sensor |
| 148 | Numer seryjny slowo 4 | R | kod/RAW | 1 | sensor |
| 149 | Identyfikator sprzetu | R | kod/RAW | 1 | sensor |

## Status decoding

R104: 0 stopped, 1 running, 2 alarm. R105 alarm code 16 indicates inhibited drive via open STO. R106 flags decoded for bits 0,1,2,3,4,5,7,8,9,11. R107 flags decoded for bits 0 (inverted completion),1,2. R118 × 0.1 kWh + R119 × 1000 kWh is cumulative energy. Both time counters are 16-bit words; do not infer true lifetime after possible resets or wraparound.

Excluded reserved addresses: 38–44, 52, 59, 112, 127–131, 133, 135–136. No request outside the documented implemented address blocks.
