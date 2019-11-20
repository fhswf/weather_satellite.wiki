Der Empfang auf Raspi läuft! 
Beim Erstellen der .wav files muss mit "sox" ein Resampling durchgeführt werden, damit "wxtoimg" die Audiofiles lesen kann (Inkompabilität zwischen Windows und Unix? wxtoimg ist ein unter Windows erstelltes Programm und möglicherweise nicht mit den Unix-wavefiles kompatibel). 
Das wird unter "sox" mit "rate 11025" gemacht. Wenn alle aufgezeichneten Audiofiles mit "sox input.wav output.wav rate 11025" resampelt werden, kann "wxtoimg" diese files lesen und gibt ein Bild wieder!
