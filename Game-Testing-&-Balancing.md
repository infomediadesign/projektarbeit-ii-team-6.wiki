# Testplanung

Bei allen funktionellen, technischen und “usabality/operability“ Tests werden wir uns an den Qualitätskriterien der ISO 25010 orientieren. Dabei werden wir unser Spiel nach den unten beschriebenen Kriterien, mithilfe des “Black Box Testings“, iterativ durchsuchen. Also innerhalb des Spiels, mit denselben Mitteln, die ein normaler Spieler hätte, nach Fehlern suchen. Dann wenn Fehler gefunden werden diese dokumentierens, dass Problem an die Programmierer weiterleiten und sobald das Problem gefixt wurde dieselbe Stelle wieder Testen. Wir werden das “Black Box Testing“ anwenden da wir der Überzeugung sind, so die Fähigkeiten unseres Teams am effektivsten anwenden zu können, da beispielsweise beim “White Box Testing“ ein tieferes Verständnis des Source Codes auch bei den Testern von Nöten ist. Im Gegensatz dazu kann beim “Black Box Testing“ unsere Momentane Arbeitsteilung erhalten werden. Anschließend an Tests durchgeführt durch unser Team, werden wir nach dem Prinzip der “Usability Expert Evaluation“ außenstehende Personen unser Spiel Testen lassen. Wir werden zwar keinen Zugriff zu tatsächlichen Usability Experten haben, dennoch ist dieses Prinzip hilfreich, um auf Probleme am Spiel Aufmerksam zu machen die unserem Team alleine eventuell nicht aufgefallen sind und Menschen unser Spiel testen zu lassen die eine Außenstehende Perspektive mitbringen. 

Das Balancing wird ähnlichen Prinzipien folgen. Wir werden unter Beachtung aller unten aufgelisteten Balancing-Faktoren durch Berechnungen versuchen, eine balancierte Grundbasis zu schaffen. Anschließend wird diese Grundbasis iterativ durch “Black Box Testing“ getestet und erweitert, unter der Prämisse, den Spielspaß zu maximieren.

## Testing

### Main Menu

• Functional suitability 
> • Start<br>
> • Settings<br>
> • Exit<br>

• Operability/Usability<br>
> • Ist alles intuitiv und verständlich<br>

### General

• Reliabilty
> • Spiel speichern<br>
> • Spielcrash<br>
>> • Werden Daten gesichert?<br>

> • Stresstest (Spiel überlasten)<br>
>> • Mehrere Stunden laufen lassen<br>
>> • Oft auf einen Knopf drücken etc.<br>

• Operability
> • UI tests<br>
>> • Zeigt das UI das an was soll?<br>
>> • Ist es gut verständlich?<br>

> • Tutorial?<br>
>> • Wird der Spieler gut in die Mechaniken der Level eingeführt?<br>

> • Usability<br>
>> • Ist die Tastenbelegung intuitiv?<br>
>> • Weiß man immer was zu tun?<br>

> • Performance Efficiency<br>
>> • Wie viel FPS hat das Spiel?<br>
>> • Wie viel GPU/CPU/RAM braucht das Spiel?<br>

> • Security <br>
>> • Können private Daten verloren gehen?<br>

> • Compatibility<br>
>> • Funktioniert das Spiel mit verschiedener Peripherie<br>
>>> • Testen von verschiedenen Geräten<br>
>> • Funktioniert das Spiel während anderer Programme offen sind?<br>
>>> • Discord, Teamspeak, Spotify, Chrome, Steam etc.<br>

> • Maintainability<br>
>> • Wie schnell lassen sich Dinge im code ändern<br>

> • Transferability<br>
>> • Funktioniert das Game auf anderen OS?<br>


### Erkunden

• Functional suitability 
> • Kisten öffnen<br>
> • Upgrades wählen<br>
> • Sauerstoff Abzug<br>
> • Funktionieren alle Funktionen des Altars?<br>
> • Stimmen die Hitboxen?<br>
> • Sehen alle Tiles richtig aus?<br>
> • Funktionieren die Animationen für Gegner?<br>
>> • Sehen sie aus, wie sie aussehen sollen?<br>
>> • Werden sie zum richtigen Zeitpunkt abgespielt?<br>

> • Funktionieren die Animationen für den Charakter?<br>
>> • Sehen sie aus, wie sie aussehen sollen?<br>
>> • Werden sie zum richtigen Zeitpunkt abgespielt?<br>

> • Machen die Fallen Schaden?<br>
> • Funktionieren die Druckplatten?<br>
> • Funktioniert das Abbauen von Bloodcrystals?<br>
> • Kann man am Anfang NICHT über Matschboden laufen?<br>
> • Kann man mit den Magischen Stiefeln LANGSAM über den Matschboden laufen?<br>

### Kampf

• Functional suitability 
> • Triggern die Kämpfe?<br>
> • Waffen wechseln<br>
> • Kann man Attacken benutzen?<br>
>> • Wird die passende Animation zu jeder Attacke angezeigt?<br>
>> • Wird schaden richtig berechnet?<br>

> • Sauerstoff Abzug während kampf?<br>
> • Funktionieren die Animationen für Gegner?<br>
>> • Sehen sie aus, wie sie aussehen sollen?<br>
>> • Werden sie zum richtigen Zeitpunkt abgespielt?<br>

> • Funktionieren die Animationen für den Charakter?<br>
>> • Sehen sie aus, wie sie aussehen sollen?<br>
>> • Werden sie zum richtigen Zeitpunkt abgespielt?<br>

### Hub

> • Funktioniert der Fahrstuhl richtig?<br>
> • Spawnt man, wenn man stirbt am richtigen Ort im Hub?<br>
> • Spawnt man, wenn man extractet am richtigen Ort im Hub?<br>
> • Kann man mit allen NPCs interagieren<br>
>> • Tun die NPCs das was sie tun sollen?<br>

> • Sind die Animationen der NPCs richtig?<br>
> • Sind alle Hitboxen richtig?<br>
> • Sehen alle Sprites, Tiles richtig aus?<br>

### Balancing

• Ökonomie 
> • Bekommt man genug aber nicht zu viele Bloodcrystals<br>
> • Passen die Kosten von Items und Upgrades im Vergleich zur Menge and Bloodcrystals die man bekommt?<br>

• Kampf
> • Sind Gegner so stark/schwach, dass mehrere davon hintereinander getötet werden können sie auf Dauer aber eine Bedrohung darstellen<br>
> • Macht der Nebel so viel Schaden das man sich im Kampf beeilen sollte aber nicht so viel dass man zu oft während eines Kampfes durch den Nebel stirbt.<br>

• Erkunden
> • Macht der Nebel so viel Schaden das man sich beeilen muss, ab und zu durch ihn stirbt es aber nicht zu schwer ist. <br>
> • Nebel soll in späteren Leveln mehr Schaden machen und so deren Schwierigkeit steigern, jedoch nur so sehr, dass das Level immer noch machbar ist.<br>
> • Dinge die hierbei beachtet werden müssen:<br>
>> • Levelgröße, Movementspeed, Nebeldmg<br>

> • Platzierung von Kisten und Upgrades<br>

• Waffen/Rüstungen
> • Waffen und Rüstungen sollten alle ungefähr gleich gut sein/eine Daseinsberechtigung haben<br>
> • Dropchance<br>

• Zahlen
> • Zahlen aller Mechaniken die etwas mit dem Kampfsystem zutun haben oder mit dieses in irgend einer Weise beeinflussen so balancen, dass das Spiel anspruchsvoll und spaßig ist. <br>

### Zeitplan

Da unser Spiel zum jetzigen Zeitpunkt (01.07) noch nicht soweit ist, auf funktioneller und technischer Ebene getestet zu werden, wird sich die nächsten Wochen hauptsächlich mit dem Balancing beschäftigt. Die oben erwähnte balancierte Grundbasis soll bis zum 29.07 fertiggestellt werden und ab da konstant am balancing durch Testen weitergearbeitet werden. Funktionelle und Technische Tests werden anhand von Annahmen geplant, wann welche zu testenden Mechaniken vorliegen werden.

• Balancing
> • bis 29.07 (balancierte Grundbasis)
> • bis zum Projektende

• Main Menu
> • bis 05.08

• General
> • bis 12.08

• Hub
> • bis 19.08

• Erkunden
> • bis 28.08

• Kampf
> • bis 11.09


