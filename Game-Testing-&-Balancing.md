# Testplanung

Bei allen funktionellen, technischen und “usabality/operability“ Tests werden wir uns an den Qualitätskriterien der ISO 25010 orientieren. Dabei werden wir unser Spiel nach den unten beschriebenen Kriterien, mithilfe des “Black Box Testings“, iterativ durchsuchen. Also innerhalb des Spiels, mit denselben Mitteln, die ein normaler Spieler hätte, nach Fehlern suchen. Dann wenn Fehler gefunden werden diese dokumentierens, dass Problem an die Programmierer weiterleiten und sobald das Problem gefixt wurde dieselbe Stelle wieder Testen. Wir werden das “Black Box Testing“ anwenden da wir der Überzeugung sind, so die Fähigkeiten unseres Teams am effektivsten anwenden zu können, da beispielsweise beim “White Box Testing“ ein tieferes Verständnis des Source Codes auch bei den Testern von Nöten ist. Im Gegensatz dazu kann beim “Black Box Testing“ unsere Momentane Arbeitsteilung erhalten werden. Anschließend an Tests durchgeführt durch unser Team, werden wir nach dem Prinzip der “Usability Expert Evaluation“ außenstehende Personen unser Spiel Testen lassen. Wir werden zwar keinen Zugriff zu tatsächlichen Usability Experten haben, dennoch ist dieses Prinzip hilfreich, um auf Probleme am Spiel Aufmerksam zu machen die unserem Team alleine eventuell nicht aufgefallen sind und Menschen unser Spiel testen zu lassen die eine Außenstehende Perspektive mitbringen. 

Das Balancing wird ähnlichen Prinzipien folgen. Wir werden unter Beachtung aller unten aufgelisteten Balancing-Faktoren durch Berechnungen versuchen, eine balancierte Grundbasis zu schaffen. Anschließend wird diese Grundbasis iterativ durch “Black Box Testing“ getestet und erweitert, unter der Prämisse, den Spielspaß zu maximieren.

## Testing

![Zeitplan](https://cdn.discordapp.com/attachments/976066442384539688/999650116040413254/Zeitplan.png)

### Balancing

Testen Zeitaufwand: bis 03.08
Auswerten Zeitaufwand: bis 05.08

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

### Main Menu

Testen Zeitaufwand: bis 07.08
Auswerten Zeitaufwand: bis 12.08

• Functional suitability 
> • Start<br>
> • Settings<br>
> • Exit<br>

• Operability/Usability<br>
> • Ist alles intuitiv und verständlich<br>

### General

• Reliabilty

Testen Zeitaufwand: bis 13.08
Auswerten Zeitaufwand: bis 14.08

> • Spiel speichern<br>
> • Spielcrash<br>
>> • Werden Daten gesichert?<br>

> • Stresstest (Spiel überlasten)<br>
>> • Mehrere Stunden laufen lassen<br>
>> • Oft auf einen Knopf drücken etc.<br>

• Operability

Testen Zeitaufwand: bis 15.08
Auswerten Zeitaufwand: bis 19.08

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

### Hub

Testen Zeitaufwand: bis 20.08
Auswerten Zeitaufwand: bis 22.08

• Functional suitability 
> • Funktioniert der Fahrstuhl richtig?<br>
> • Spawnt man, wenn man stirbt am richtigen Ort im Hub?<br>
> • Spawnt man, wenn man extractet am richtigen Ort im Hub?<br>
> • Kann man mit allen NPCs interagieren<br>
>> • Tun die NPCs das was sie tun sollen?<br>

> • Sind die Animationen der NPCs richtig?<br>
> • Sind alle Hitboxen richtig?<br>
> • Sehen alle Sprites, Tiles richtig aus?<br>

### Erkunden

Testen Zeitaufwand: bis 25.08
Auswerten Zeitaufwand: bis 29.08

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

Testen Zeitaufwand: bis 3.09
Auswerten Zeitaufwand: bis 11.09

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


# Erstellung von Testkombinationstabellen, Test Tree und Test Flow Diagramme inkl. Kurzbeschreibung/Herleitung

## Testkombinationstabellen
![Teskombinationtabelle](https://cdn.discordapp.com/attachments/905830757598126110/996747237747069048/Testkombinationstabelle.png)
## Test Tree
Wir haben die 4 Testbereiche unseres Spiels anhand der 4 Szenen die unser Spiel anzeigen kann: Das Hauptmenü, die Optionen, das Dungeon und das Hub. Innerhalb dieser Szenen werden dann alle Notwendigen Dinge wie Sound, Grafik, Steuerung etc. getestet.

<br>

![TestTree](https://cdn.discordapp.com/attachments/976066442384539688/999650923334881390/TestTree.png)
## Test Flow Diagramme
Die beiden Testflow Diagramme zeigen zwei der Mechaniken von Crimson Mine. Zum einen die Upgrades durch die der Spieler neue Bereiche in den Level betreten kann. Zum anderen die Hauptressource des Spiels, die Blutkristalle.

<br>

![TestFlowDiagramm](https://cdn.discordapp.com/attachments/976066442384539688/999651302848086056/TestFlowDiagramme.png)

# Umfragen Auswertung

## Umfrage zum Kampfsystem

Den Befragten wurde Zugang zu den entsprechenden Passagen im Design Dokument gewährt.
Alle Fragen konnten mit 1 = Trifft überhaupt nicht zu bis 5 = Trifft voll zu beantwortet werden.

> Frage 1: Ich habe durch den Tutorial Text eine gute Vorstellung bekommen, wie das Kampfsystem funktioniert.

Auswertung: Die Antworten befanden sich alle im Bereich „trifft voll zu“. Daraus schließen wir das der Beschreibungstext des Kampfsystems gut geeignet ist für unser Kampf – Tutorial.

> Frage 2: Ich konnte die Beschreibungen der Statuseffekte gut verstehen und weiß genau was diese in einem Kampf bewirken.

Auswertung: Auch hier befanden sich die Antworten alle im Bereich „trifft voll zu“. Daher können die Beschreibungen der Statuseffekte so im Spiel bleiben.

> Frage 3: Die Statuseffekte erscheinen mir zu komplex.

Auswertung: Hier fallen die Ergebnisse eher auf „trifft nicht zu“ und eine Antwort befindet sich in der Mitte. Die Statuseffekte scheinen also tendenziell die richtige Komplexität zu besitzen benötigen allerdings noch ein wenig feinschliff.

> Frage 4: Ich schätze die Statuseffekte als in etwa gleich stark ein.

Auswertung: Auswertung: Die Antworten befinden sich bei Frage 4 fast alle im „trifft nicht zu“ Bereich und wir können sehen warum. Die Zahlen sind noch nicht sonderlich balanciert und die Statuseffekte fallen in ihrem Power-Level teilweise stark auseinander. Daher müssen die Zahlen der Statuseffekte noch stark überarbeitet werden.

> Frage 5: Ich konnte die Beschreibungen der Waffen gut verstehen und weiß genau was diese in einem Kampf bewirken.

Auswertung: Alle Antworten befinden sich im „trifft voll zu“ Bereich. Also können die Beschreibungstexte der Waffen so im Spiel verwendet werden

> Frage 6: Die Attacken der Waffen erscheinen mir zu komplex.

Auswertung: Alle Antworten befinden sich im „trifft nicht zu“ Bereich. Daher scheint die Komplexität der Attacken der Waffen gut zu sein.

> Frage 7: Ich schätze die Waffen als in etwa gleich stark ein

Auswertung: Hier fallen die Antworten sehr gemischt aus. Es wurden alle Bereiche ausgewählt, tendenziell aber mehr im „trifft nicht zu“ Bereich. Daher muss auch hier wohl noch etwas an den Zahlen gearbeitet werden.

Auswertung insgesamt: Die Beschreibungstexte der Waffen und Statuseffekte, sowie der Tutotial Text zum Kampfsystem sind gut verständlich und können so im Spiel verwendet werden. Das Balancing der Waffen und Statuseffekte untereinander ist noch nicht ganz ausgereift. Im Nachgespräch mit einigen Befragten wurde deutlich, dass vorallem der Statuseffekt "Kälte" zu viel Schaden reduziert, dies wurde angepasst. Ansonten erfolgt noch Playtesting, um inbalance der Waffen und Statuseffekte zu identifizieren.

## Umfrage zum Charakter Art Style
Alle Fragen konnten mit 1( = Stimme überhaupt nicht zu) bis 5 (= Stimme voll zu) beantwortet werden.


> Frage 1: Ich empfinde, dass der Hauptcharakter (roter Kasten) stark hervorsticht.

Viele Leute haben auf diese Frage mit 1(47,1%) oder 2 (23,5%) geantwortet, keiner hat mit 5 geantwortet und es waren ein paar gemischte Antworten in der Mitte mit 3 (11,8%) und 4 (17,6%). 
Für uns ist das ein positives Ergebnis, da es unser Ziel war einen eher „normal“ aussehenden Hauptcharakter zu erstellen. In der Story ist es ein wichtiger Punkt, dass der Charakter kein besonderer zu sein scheint, deswegen wird  das vom Design reflektiert.


> Frage 2: Ich empfinde, dass sich alle Charaktere voneinander unterscheiden. 

Viele Leute haben auf diese Frage mit 5 (58,8%) oder 4 (29,4%) geantwortet, keiner hat mit 1 oder 2 geantwortet und es waren ein paar die 3 (11,8%) antworteten.
Auch das ist ein positives Ergebnis für uns, da wir natürlich wollten, dass man die NPC´s, die eine Interaktionsmöglichkeit geben und Gameplay relevant sind, sich voneinander unterscheiden. 


> Frage 3: Ich kann mir vorstellen, dass alle Charaktere aus dem gleichen Spiel kommen.

Der größte Anteil an antworten war 5 (88,2%) und der Rest war 4 (11,8%). 
Das ist ein sehr gutes Ergebnis, da es uns zeigt, dass unser Charakterdesign stimmig untereinander ist. Mit dem Kontext der vorherigen Frage wissen wir, aber auch das sich unsere Charaktere gut unterscheiden, obwohl sie stimmig wirken.

> Frage 4: Dieser Charakter könnte ein Wissenschaftler sein.

Das Ergebnis ist gemischt ausgefallen mit der Mehrheit bei 3 (41,2%) und bei 4 (29,4%). Die anderen Antworten liegen bei 1 (5,9%), 2 (5,9%) und 5 (17,6%). 
Auch wenn die Antworten eher zu einer Zustimmung tendieren, kann man nicht davon reden, dass der gewünschte Effekt an die Leute gekommen ist. Hier muss das Design überarbeitet werden und mehr Elemente eines Wissenschaftlers gezeigt werden.


> Frage 5: Dieser Charakter könnte eine Händlerin sein.

Das Ergebnis ist gemischt ausgefallen mit der Mehrheit bei 3 (41,2%) und bei 2 (29,4%). Die anderen Antworten liegen bei 5 (5,9%), 4 (17,6%). 
Hier ist dieses Ergebnis keine Überraschung, da dieses Design eher eine nicht gewöhnliche Händlerin darstellt. Ihr Design wird wahrscheinlich etwas angepasst, damit es mehr erkennbar wird, dass mit ihr verhandelt, werden kann. Vieles wird durch ihr Haus gezeigt, wodurch es klarer werden könnten, dass sie eine Händlerin ist. 


> Frage 6: Dieser Charakter könnte ein Schmied sein.

Der größte Anteil an Antworten war 5 (52,9%) und 4 (35,3%). Ein kleiner Rest war bei 3 (11,8%).
Hier ist das Ergebnis positiv und der gewünschte Effekt kam rüber.


> Frage 7: Dieser Charakter könnte ein Bänker sein.

Der größte Anteil an antworten war 5 (41,2%) und 4 (41,2%). Ein kleiner Rest war bei 3 (11,8%) und 2 (5,9%).
Hier ist das auch Ergebnis positiv und der gewünschte Effekt kam rüber, aber nicht so ideal, wie bei der vorherigen Frage.


> Frage 8: Diese zwei Charaktere kann ich gut auseinanderhalten.

Ein sehr ausgeglichenes Ergebnis  die Antworten 2, 3 und 4 (29,4%) wurden gleich oft gewählt und ein paar Mal 5 (11,8).
Ein zu ausgeglichenes Ergebnis, was nicht gewünscht wurde. Es wird nochmal an den NPC´s gearbeitet werden müssen, da sie sich nicht genug vom Hauptcharakter unterscheiden.

> Frage 9: Ich erkenne, dass sich in diesem GIF der Character heilt.

Der größte Anteil an Antworten war 5 (76,5%). Ein kleiner Rest war bei 3 (11,8%) und 2,4 (5,9%).
Ein gutes Ergebnis und zeigt uns, dass wir in die richtige Richtung gehen.



> Frage 10: Ich könnte mir vorstellen diesen Gegner im Spiel anzutreffen.

Der größte Anteil an antworten war 5 (70,6%) und 4 (23,5%). Ein kleiner Rest war bei 3 (5,9%).
Ein gutes Ergebnis, um abzuschätzen, wie gut welche Designs in das Spiel passen. Mit Skeleten gehen wir in eine gute Richtung.


> Frage 11: Ich könnte mir vorstellen diesen Gegner im Spiel anzutreffen

Der größte Anteil an antworten war 5 (70,6%). Ein kleiner Rest war bei 4 (11,8%), 3 (11,8%) und 2 (5,9%).
Ein gutes Ergebnis, um abzuschätzen, wie gut welche Designs in das Spiel passen. Mit dem Slime gehen wir in eine gute Richtung, aber nicht so ideal, wie beim Skelett.


> Frage 12: Ich könnte mir vorstellen diesen Gegner im Spiel anzutreffen

Der größte Anteil an antworten war 5 (82,4%). Ein kleiner Rest war bei 4 (11,8%) und 3 (5,9%).
Ein gutes Ergebnis, um abzuschätzen, wie gut welche Designs in das Spiel passen. Mit der Fledermaus gehen wir in eine sehr gute Richtung.

Umfrage Insgesamt: Allgemein gab es ein positives Feedback zu der Umfrage, dabei sind die Gegnerdesigns besonders positiv aufgefallen. Anhand dessen können wir schon sagen, dass unsere Gegnerdesigns gut ins Spiel passen und wir weiter in diese Richtung gehen sollten. Zu unserer ersten Kampfanimation gab es auch größtenteils sehr positives Feedback, also gehen wir zumindest mit dieser Animation in die richtige Richtung. Wir werden uns an diese Animation richten was Lesbarkeit angeht. Bei den NPC’s gab es auch hauptsächlich gutes Feedback, aber es gibt zwei Fälle die tendenziell ein eher schlechtes Feedback hatten. Das sind der Wissenschaftler und der namenlose NPC der unserem Maincharacter ähnelt die schlechten Fälle. Bei dem Wissenschaftler war es bei fielen nicht klar, dass es sich um einen Wissenschaftler handelt, also werden wir es anpassen. Bei dem namenlosen NPC handelt es sich um einen anderen Arbeiter, welche im Hub stehen sollen, deswegen die Ähnlichkeit. Trotzdem sollten sie sich nicht zu sehr ähneln, deswegen wird das Design auch angepasst.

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

Hier antworteten 76% mit 4 (32%) oder 5 (44%). Dies ist ein zufriedenstellendes Ergebnis und es werden keine großen Veränderungen am Art Style getätigt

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

Auswertung Insgesamt: Die Umfrage brachte größtenteils positive Ergebnisse ein. 3 Dinge sollten aber unbedingt geändert werden und einige weitere Dinge, wenn genug Zeit übrigbleibt. Zu den Dingen die auf jeden Fall geändert werden müssen zählen der Fahrstuhl im Hub. Einige befragte meldeten sich privat bei uns und sagten, dass es unnatürlich und falsch aussehe wie die Holzbalken auf Erde die aus dem nichts kommt stehen.  Außerdem werden die Türen der Häuser im Hub mehr wie verschlossene Türen aussehen und die Spikes in der Mine mehr nach einer Gefahr aussehen. Wenn dann noch genug Zeit übrig ist, werden weitere Deko Elemente für das Hub und die Mine designt um mehr Variation zu erzeugen. 

# Balancingaspekte für die rundenbasierten Kampfmechaniken des Gameprojekts

Das Grundsätzliche Balancing Konzept wurde bereits in der Testplanung beschrieben, die konkrete Herangehensweise wird nun weiter ausgeführt. (Alle hier erwähnten Gegner und Waffen sind im Design Dokument zu finden).

Für das Balancing in Crimson Mine sind 2 Faktoren zu beachten: Das Balancing der Stärke des Spielers im Verhältniss zu den Gegnern und das Balancing der Waffen untereinander.

Balancing der Gegner:
Für die Herstellung der balancierten Grundbasis haben wir uns zunächst überlegt, wie viele Runden ein Kampf in etwa dauern sollte. Wir haben uns darauf festgelegt, dass ein Kampf zwischen 2 und 10 Runden dauern sollte. Einfache Kämpfe gegen schwächere Gegner um die 2-5 Runden und Kämpfe gegen stärkere oder sogar Boss-Gegner um die 5-10 Runden. Demenstprechend haben wir Leben an die Gegner verteilt und uns darauf festgelegt, dass alle Waffen ungefähr 25 Schaden die Runde verursachen sollten. So dauert ein Kampf gegen eine Fledermaus (50 Leben) in der Regel 2 RUnden und ein Kampf gegen einen Pflanzenimp (200 Leben) 8. 

Der angerichtete Schaden von Gegnern ist in der Regel recht gering. Die meisten Gegner werden einen festen Schadenswert haben den sie pro Runde anrichten. Da der Spieler sehr vielen Gegnern gegenüberstehen wird, können die meisten Gegner nciht sonderlich stark sein. Ziel ist es, dass Spieler durch Skill so effektiv wie möglich sich durch viele Gegner Kämpfen, um dabei so wenig Schaden zu erhalten wie möglich, so dass der Spieler dazu in der Lage ist einige Wenige stärkere Gegner zu bekämpfen, die selten in den Leveln vorkommen. So haben Skelette, Fledermäuse, Schleime etc. einen Schadenswert von 5-10 die Runde. Im Gegensatz dazu sollen Bossgegner tatsächliche Bedrohungen darstellen, und einen ähnlichen Schaden pro Runde wie der Spieler anrichten. Hier wird Playtesting erfolgen, um die genauen Schadenswerte der stärkeren Gegner festzulegen. Spieler sollen wenn sie zu viel Schaden an bisherigen Gegnern genommen haben, zu wenige Upgrades besitzen oder den Kampf schlecht spielen diesen verlieren und ansonten Gewinnen. 

Dies wird durch die Upgrades gebalanced, wenn der Spieler bei einem Bossgegner ankommt wird er schon einige Upgrades genommen haben. Wie viele Upgrades ein Spieler besitzen wird, wenn er jeweils bei einem Gegner ankommt werden wir durch Playtesting ermitteln, sobald das Spiel soweit programmiert ist. Dann können wir demensprechend den Gegnern Rüstungswerte geben oder ihre Leben anheben, um die Spielbalance nicht zu brechen. Spieler werden rasant durch die Upgrades stärker, um die Rundenanzahl von 2-10 aufrechtzuerhalten werden wir also Gegnern mehr Leben und Rüstung geben, abhängig davon wie viele Upgrades Spieler im Schnitt bei jeweiligen Gegner besitzen.

Balancing der Waffen:
Wie bereits erwähnt werden die Waffen ungefähr 25 Schaden die Runde verursachen. Dieses Prinzip funktioniert allerdings nur bedingt, da wir viele verschiedene Strategien in den Waffen haben. Einerseits gibt es die Feuer und Blut Waffen, die darauf ausgelegt sind so viel Schaden wie möglich anzurichten, wohingegen die Wasser Waffen Schaden von Gegnern reduzieren und einfrieren können. Daher wäre es nicht gebalanced, wenn die Wasserwaffen genauso viel Schaden anrichten wie beispielsweise die Feuerwaffen. Daher sind die 25 Schaden die Runde nur ein ungefährer Richtwert, der je nach Strategie der Waffe abweichen kann. Waffen die auf Schaden ausgelegt sind sollen also mehr Schaden anrichten als Waffen die defeniver sind. So sind auch die 5-10 Runden nur ein ungefährer Richtwert, der abweichen kann. Schadensfokussierte Waffen werden vermutlich etwas schneller Kämpfe beenden als Defensive Waffen. So sollen Schadensfokussierte Waffen mehr Risiko besitzen als defensivere, da man zwar mehr Schaden anrichtet aber auch verletzlicher ist, wohingegen defensive Waffen sehr viel Sicherheit in Kämpfen bringen, dafür die Kämpfe aber länger dauern und man somit mehr Nebelschaden erhält. 






