<img width="720" alt="grafik" src="https://github.com/user-attachments/assets/bce4edae-4eb7-4640-82a9-6d2fc0eed49f" /><br>

7E00=2 erwartet die Regelung die Leistungswerte über Smart Home: Die Verbrauchsdaten zur Eigenstromnutzung werden über ein Smart Home System an die Wärmepumpenregelung übertragen.

B060 = Phase 1<br>
B061 = Phase 2<br>
B062 = Phase 3<br>

Die Struktur sind 3 Byte insgesamt.<br>
1x 16 Bit Wert mit der PV-Leistung (Überschuss) in 0,01kW.<br>
Byte 3 ist der Status: 0 = OK / 1 = Fehler / 6 = nicht vorhanden

