Der automatisierte Empfang und das Erstellen der Wetterbilde funktioniert nun über die Scripte. Folgender Fehler wurde behoben: 
Die Zeile im Script "receive_and_process_satellite.sh"

sudo timeout $6 rtl_fm -f ${2}M -s 48k -g 45 -p 16 -r 48 -E deemp -F 9 - | sox -t raw -r 48k -e s -b 16 -c 1 -V1 - $3.wav rate 11025

muss heißen: 

sudo timeout $6 rtl_fm -f ${2}M -s 48k -g 45 -p 16 -r 48k -E deemp -F 9 - | sox -t raw -r 48k -e s -b 16 -c 1 -V1 - $3.wav rate 11025

Hier war die Angabe der Sampelrate im ersten Befehl mit -r 48 fehlerhaft und musste heißen -r 48k