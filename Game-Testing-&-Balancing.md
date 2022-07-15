# Testplanung

Bei allen funktionellen, technischen und “usabality/operability“ Tests werden wir uns an den Qualitätskriterien der ISO 25010 orientieren. Dabei werden wir unser Spiel nach den unten beschriebenen Kriterien, mithilfe des “Black Box Testings“, iterativ durchsuchen. Also innerhalb des Spiels, mit denselben Mitteln, die ein normaler Spieler hätte, nach Fehlern suchen. Dann wenn Fehler gefunden werden diese dokumentierens, dass Problem an die Programmierer weiterleiten und sobald das Problem gefixt wurde dieselbe Stelle wieder Testen. Wir werden das “Black Box Testing“ anwenden da wir der Überzeugung sind, so die Fähigkeiten unseres Teams am effektivsten anwenden zu können, da beispielsweise beim “White Box Testing“ ein tieferes Verständnis des Source Codes auch bei den Testern von Nöten ist. Im Gegensatz dazu kann beim “Black Box Testing“ unsere Momentane Arbeitsteilung erhalten werden. Anschließend an Tests durchgeführt durch unser Team, werden wir nach dem Prinzip der “Usability Expert Evaluation“ außenstehende Personen unser Spiel Testen lassen. Wir werden zwar keinen Zugriff zu tatsächlichen Usability Experten haben, dennoch ist dieses Prinzip hilfreich, um auf Probleme am Spiel Aufmerksam zu machen die unserem Team alleine eventuell nicht aufgefallen sind und Menschen unser Spiel testen zu lassen die eine Außenstehende Perspektive mitbringen. 

Das Balancing wird ähnlichen Prinzipien folgen. Wir werden unter Beachtung aller unten aufgelisteten Balancing-Faktoren durch Berechnungen versuchen, eine balancierte Grundbasis zu schaffen. Anschließend wird diese Grundbasis iterativ durch “Black Box Testing“ getestet und erweitert, unter der Prämisse, den Spielspaß zu maximieren.

## Testing

![Zeitplan](https://cdn.discordapp.com/attachments/976066442384539688/995338684041810000/Zeitplan.png)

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

# Erstellung von Testkombinationstabellen, Test Tree und Test Flow Diagramme inkl. Kurzbeschreibung/Herleitung

## Testkombinationstabellen
![Teskombinationtabelle](https://cdn.discordapp.com/attachments/905830757598126110/996747237747069048/Testkombinationstabelle.png)
## Test Tree
![TestTree](https://cdn.discordapp.com/attachments/976066442384539688/995357124840411166/TestTree.png)
## Test Flow Diagramme
![TestFlowDiagramm](https://cdn.discordapp.com/attachments/976066442384539688/995361977612369930/TestFlowDiagramme.png)

# Umfragen Auswertung

## Umfrage zum Kampfsystem
Alle Fragen konnten mit 1 = Trifft überhaupt nicht zu bis 5 = Trifft voll zu beantwortet werden.

> • Frage 1: Ich habe durch den Tutorial Text eine gute Vorstellung bekommen, wie das Kampfsystem funktioniert.
>> • Die Antworten befanden sich alle im Bereich „trifft voll zu“. Daraus schließen wir das der Beschreibungstext des Kampfsystems gut geeignet ist für unser Kampf – Tutorial.

> • Frage 2: Ich konnte die Beschreibungen der Statuseffekte gut verstehen und weiß genau was diese in einem Kampf bewirken.
>> • Auswertung: Auch hier befanden sich die Antworten alle im Bereich „trifft voll zu“. Daher können die Beschreibungen der Statuseffekte so im Spiel bleiben.

> • Frage 3: Die Statuseffekte erscheinen mir zu komplex.
>> • Auswertung: Hier fallen die Ergebnisse zwischen „trifft nicht zu“ und eine Antwort befindet sich in der Mitte. Die Statuseffekte scheinen also tendenziell die richtige Komplexität zu besitzen benötigen allerdings noch ein wenig feinschliff.

> • Frage 4: Ich schätze die Statuseffekte als in etwa gleich stark ein.
>> • Auswertung: Auswertung: Die Antworten befinden sich bei Frage 4 fast alle im „trifft nicht zu“ Bereich und wir können sehen warum. Die Zahlen sind noch nicht sonderlich balanciert und die Statuseffekte fallen in ihrem Power-Level teilweise stark auseinander. Daher müssen die Zahlen der Statuseffekte noch stark überarbeitet werden.

> • Frage 5: Ich konnte die Beschreibungen der Waffen gut verstehen und weiß genau was diese in einem Kampf bewirken.
>> • Auswertung: Alle Antworten befinden sich im „trifft voll zu“ Bereich. Also können die Beschreibungstexte der Waffen so im Spiel verwendet werden

> • Frage 6: Die Attacken der Waffen erscheinen mir zu komplex.
>> • Auswertung: Alle Antworten befinden sich im „trifft nicht zu“ Bereich. Daher scheint die Komplexität der Attacken der Waffen gut zu sein.

> • Frage 7: Ich schätze die Waffen als in etwa gleich stark ein
>> • Auswertung: Hier fallen die Antworten sehr gemischt aus. Es wurden alle Bereiche ausgewählt, tendenziell aber mehr im „trifft nicht zu“ Bereich. Daher muss auch hier wohl noch etwas an den Zahlen gearbeitet werden.



## Umfrage zum Charakter Art Style

## Umfrage zum Environment Art Style
Alle Fragen konnten mit 1 = Trifft überhaupt nicht zu bis 5 = Trifft voll zu beantwortet werden.

### Fragen zum HUB:
> Frage1: Ich empfand die Spannung zwischen dem Hub und der Mine als passend

88% aller befragten wählten 4 (68%) oder 5 (20%). Hiermit ist gezeigt, dass die beiden Umgebungen zueinander passen.

> Frage2: Das Hub erinnerte mich an Western

Auch hier wählten 88% alle befragten 4 (24%) oder 5 (64%). Daraus lässt sich schließen, dass das Western Gefühl schon sehr gut rüberkommt. Einige wenige jedoch stimmten für 2 und 3. Also werden noch einige Kleinigkeiten die zum Westernsetting beitragen hinzugefügt.

> Frage3: Häuser mit Saloon Türen machen den Eindruck als könnte man sie betreten
> Frage4: Häuser ohne Türen (nur schwarz) machen den Eindruck als könnte man sie betreten

Ein Großteil der befragten empfand bei beiden Türvarianten, dass sie betretbar wären. Jedoch soll bei beiden dieser Eindruck nicht entstehen. Hier muss also noch nachgearbeitet werden.

> Frage5: Ich empfand, dass das Hub genug Props hat und nicht "leer" aussieht

Hier haben nur noch 64% alle befragten für 4 oder höher gestimmt. Weniger als bei den Vorherigen Aussagen. Auch hier ist es also das Ziel nachzuarbeiten und das Hub mit etwas mehr Gegenständen zu füllen.

> Frage6: Ich empfand die Kakteen als stimmig

Diese aussage wurde zu 92% mit 4 oder 5 bewertet. Demnach bleiben die Kakteen wie sie sind und es werden eventuell mehr hinzugefügt.

> Frage7: Ich empfand, dass der Art Style des Hubs zu dem der Mine passt

Hier antworteten 76% mit 4 oder 5 (44%). Dies ist ein zufriedenstellendes Ergebnis und es werden keine großen Veränderungen am Art Style getätigt

> Frage8: Ich empfand die Farbwirkung des Hubs als in sich schlüssig und passend

84% aller befragten antwortete für 4 oder höher davon 56% für 5. Auch dieses Ergebnis zeigt, dass in diesem Bereich keine weiteren Grundlegenden Änderungen Notwendig sind.

### Fragen zum MINE:

> Frage9: Auch wenn das Leuchten des Spielers und der Fackeln nicht im Pixelstil ist, empfinde ich es als passend

Intern gab es einige Diskussionen über abgestufte oder stufenlose radiale Verlauf. Wir haben uns dann auf stufenlose geändert und so den Pixelartstil gebrochen. Dieser Stilbruch scheint laut Ergebnissen 4 (24%) und 5 (56%) scheint dieser Stilbruch angemessen und wir daher so beibehalten.

> Frage10: Ich empfinde, dass die Steinbauten (Statuen, und andere Gebilde aus Stein) gut in das Level passen

88% aller Befragten stimmten für 4 oder höher. Der Stil der Steinbauten wird daher beibehalten und eventuell weiter ausgeführt.

> Frage11: Ich empfinde, dass die Farben der Steinbauten (Statuen, und andere Gebilde aus Stein) gut zu den anderen Farben der Mine passen

„Nur“ noch 74% aller Befragten stimmten hier für 4 oder höher. Das heißt, dass nochmal über eine leichte Anpassung der Farben nachgedacht wird.

> Frage12: Der große schwebende rote Kristall schafft den Eindruck als könnte dort etwas sein.

96% aller befragen stimmten hier für 4 oder höher (davon 76% für 5) Dieses Element wird in Zukunft also dafür benutzt um die Aufmerksamkeit des Spielers auf sich zu ziehen und ihn so zu lenken.

> Frage13: Ich empfinde, dass sich der Matschboden gut in den Steinboden einfügt.

80% aller befragten stimmten hier für 4 oder höher. Auch hier wird also vorerst keine weitere Arbeit geleistet und der Matschboden als „fertig“ angesehen.

> Frage14: Die Stacheln im Matschboden erwecken den Anschein, als würden sie dem Spieler Schaden zufügen

Die Befragten lieferten bei dieser Aussage ein sehr durchwachsenes Ergebnis.
1 (8%) 2 (24%) 3 (16%) 4 (20%) 5 (32%). Es wird also noch nicht genug klar, dass diese Zacken gefährlich sind. Demnach wird hier noch nachgearbeitet.

> Frage15: Die allgemeine Farbwirkung in der Mine wirkt auf mich stimmig

100% aller befragten stimmten für 4 oder höher, davon 64% für 5. Dies ist das deutlichste Ergebnis dieser Umfrage. Die Farben werden also beibehalten und nicht weiter verändert.
