Diese Seite ist eine Sammlung von Aufgaben, die noch nicht in Übungsblätter umgesetzt wurden.

## Welche Fähigkeiten werden aktuell unterstützt?
* EV3-Display
* Fahren
* Abstand messen (0/1, präzise)
* Gyro(?)
* Helligkeit messen (Mono/Stereo)
* Nachrichtenversand

## Licht und Schatten
* **Anzahl Roboter**: 1
* **Roboter-Fähigkeiten**: Helligkeissensor, EV3-Display
* **Zusammenfassung**: Wenn es zu hell wird, kneift der Roboter die Augen zusammen; wenn es zu dunkel wird, schläft er ein.
* **Aufbau**: Der Roboter steht und und seine Helligkeitssensoren werden mit Licht angestrahlt oder mit der Hand abgedeckt.
* **Ablauf**:
  * Das Programm wird gestartet.
  * Ein waches Gesicht erscheint auf dem Display.
  * Falls es sehr hell wird: Der Roboter kneift die Augen zusammen.
  * Falls es sehr dunkel wird: Der Roboter schläft ein ("zzz").
* **Herausforderung 1**: Schnell reagieren.
* **Herausforderung 2**: Zwischenschritte einführen ("Augen halb zusammengekniffen").

## Wand-Ping-Pong
* **Anzahl Roboter**: 1
* **Roboter-Fähigkeiten**: Fahren, Abstandssensor
* **Zusammenfassung**: Der Roboter fährt ohne Zusammenstoß zwischen zwei Wänden hin und her.
* **Aufbau**: Im Abstand von etwa 1 Meter werden zwei breite Gegenstände platziert. Vor Beginn des Programms wird der Roboter gerade auf einen der Gegenstände ausgerichtet.
* **Ablauf**:
  * Das Programm wird gestartet.
  * Der Roboter fährt geradeaus, bis er einen Gegenstand erkennt, der weniger als 5cm entfernt ist.
  * Der Roboter fährt ein Stück zurück.
  * Der Roboter dreht sich auf der stelle um 180°.
  * Beginne bei 2.
* **Herausforderung 1**: Kein Unfall - Der Roboter darf mit keinem Gegenstand zusammenstoßen!
* **Herausforderung 2**: Saubere Drehung - Wie lange schafft kann der Roboter auf einer Linie hin- und herfahren?
* **Herausforderung 3**: Speed - Wie viele Runden (= Hin&Zurück) schafft der Roboter in 1 Minute?

## Partner-Wand-Ping-Pong
* *Variante von Wand-Ping-Pong, bei der sich die Roboter abwechseln**
* **Herausforderung**: Die Roboter werden in zwei Gruppen entwickelt und müssen danach zusammenspielen.

## Insel und Klippe
* **Anzahl Roboer**: 1
* **Roboter-Fähigkeiten**: Fahren, Helligkeitssensor
* **Zusammenfassung**: Der Roboter stromert über eine Insel/Hochebene und darf dabeit nicht ins Wasser/herunter-fallen.
* **Aufbau**: Insel: Mit schwarzem Klebeband abgegrenzter Bereich auf dem Boden.
* **Ablauf**:
  * Das Programm wird gestartet
  * Der Roboter fährt beliebig umher, ohne die Insel/die Hochebene zu verlassen
  * Wenn der Roboter über eine Futterstelle (bspw. in Rot) fährt, wird ein Zähler hochgesetzt.
* **Herausforderung 1**: Die Insel darf nicht verlassen werden
* **Herausforderung 2**: Die Hochebene darf nicht verlassen werden
* **Herausforderung 3**: Eine Menge von Futterstellen o.ä. möglichst schnell abfahren.

## Rennstrecke
* *Variation von Insel/Klippe, bei der der Roboter einen Strecke abfahren soll.*