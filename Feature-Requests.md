
# Kicad
1. Schaltung mit 2 FET's um den ESP32 selbständig in den Programmiermodus zu bringen. 
Durch die Kombination der beiden Steuersignale DTR und RTS werden die beiden Signale EN=Reset und Boot=IO0 erzeugt, die in der korrekten Reihenfolge das Board in den Programmiermodus setzen, das Programm flashen und dann anschliessend ein Reset ausführen

Beispiele
https://www.mikrocontroller.net/attachment/379008/ESP-WROOM32-Breakout_v12.pdf

2. Kondensatoren für Rotary-Encoder von 1uf auf 200F ändern

3. Pulldown Widerstände R5 und R6 für Neopixel ändern von 100k auf 10k ändern.
