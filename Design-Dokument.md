# Setting und Narrative

Wild West / Fantasy
Eine Abenteurer Gilde hat eine mysteriösen Dungeon gefunden, indem es unfassbar wertvolle Blutkristalle gibt. Der Spieler wird von der Gilde angeheuert, um in den Dungeon zu gehen und zu plündern. 
In den Minen herrscht ein tödlicher roter Nebel, die Gilde versucht den Spieler davon zu überzeugen, dass er der Auserwählte ist und das Schicksal ihn dazu auserkoren hat, den Dungeon zu bezwingen. Nach jedem Tod des Spielers, geht diese Scene von vorne los und man spielt eine gänzlich neue Person. Die Gilde lockt so Mitarbeiter an, um diese davon zu überzeugen in den tödlichen Dungeon zu gehen.
Die meisten anderen Minenarbeiter sind bei dieser Gilde, der Spieler der Gilde erst neulich beigetreten. Alle NPCs sind schon lange ein Teil der Abenteurer Gilde. Durch Upgrades, die der Spieler in der Mine findet, werden alle anderen Minenarbeiter besser ausgestattet. So findet der Spieler hin und wieder Minenarbeiter und deren Loot. (Schatzkisten = Tote Minenarbeiter).

# Gameplayloop

Upgraden und Equipen: Spieler startet immer im Dorf (Hub). In diesem gibt es verschiedene NPCs, die dem Spieler permanente Upgrades etc. bieten: 
-	verbessern der Stats des Spielers (dauerhaft)
-	in der Mine gefundene Blueprints umwandeln (Können nun in der Mine als reguläre Waffen gefunden werden)
-	Einkaufen von consumables
-	Verbessern der Attribute von gefundenen Waffen (dauerhaft)

Der Spieler kann zu jedem Zeitpunkt die Mine betreten und so einen Run starten

Mine: Spieler looten Blutkristalle für Upgrades und suchen Waffen zum Bekämpfen der Gegner. Die Mine ist unterteilt in viele Stages, Gegner werden von Stage zu Stage stärker und der Loot besser, zudem gibt es einen tödlichen, von Stage zu Stage stärker werdenden Nebel, der dem Spieler konstant Schaden zufügt. Alle x Stages betritt der Spieler einen neuen Minenabschnitt, hier kann der Spieler sich entweder dazu entscheiden, die Mine durch ein Loren System zu verlassen, um seinen Loot zu sichern (und starte wieder im Dorf), oder aber weiterzugehen, um noch mehr Loot zu bekommen. Wenn der Spieler sich entscheidet die Mine zu verlassen kassiert die Firma alle Waffen und Upgrades ein, die Blutkristalle kann der Spieler nach Bedarf ausgeben. Beim Tod des Spielers verliert dieser sämtlichen momentan gehaltenen Loot und respawnt im Dorf, ein Teil des Loots kann bei der Leiche des Spielers in der Mine gerettet werden, bei erneutem vorzeitigen Tod despawnt die Leiche.
Durch viele Runs wird der Spieler langsam stärker und kann immer tiefer in die Mine vordringen.

# Level Design / Gameplay 

Top down, tile based. 
Zufällig platzierte Blutkristallvorkommen, enthalten eine zufällige Anzahl an Blutkristallen, Anzahl wird visuell angedeutet. An Wänden können ebenfalls Blutkristalle spawnen. Der Spieler kann diese mit einer Spitzhacke looten. Des Weiteren hat der Spieler eine Schaufel, mit der er tiles aus Erde aus dem Weg räumen kann.
In der ersten Stage spawned am Eingang immer eine zufällige Waffe.
In jedem Minenabschnitt gibt es eine mindest-und-maximal Anzahl an Gegnern die spawnen können, wird von Abschnitt zu Abschnitt mehr. Gegner spawnen zufällig platziert und laufen eine simple Route ab, bei Sichtkontakt mit Spieler laufen sie auf diesen zu und bei einer Distanz von ≤ 1 Tile beginnt der Kampf, Kämpfe gegen mehrere Gegner sind möglich. Wenn der Spieler sich im Kampf befindet und andere Gegner Sichtkontakt haben aber sich noch nicht im Kampf befinden, bewegen sich diese jede Kampfrunde x TIles auf den Spieler zu bis sie dem Kampf beitreten. Besiegte Gegner droppen ebenfalls Blutkristalle (Anzahl abhängig von Gegnertyp), allerdings weniger als richtige Vorkommen.
An manchen Stellen im Level gibt es Fackeln, die der Spieler mit Streichhölzern anzünden kann und erstellt so eine safe Zone in der er keinen Schaden bekommt.
Es können mit einer geringen dropchance Schatzkisten spawnen, die Waffen-und-Rüstungsblueprints enthalten. In jedem Minenabschnitt gibt es festgelegte Waffen und Rüstungen die so (und auch nur in diesem Abschnitt) gefunden werden können, stärkere Waffen und Rüstungen in späteren Abschnitten. Diese können nicht direkt benutzt werden, sondern müssen zum blueprint NPC gebracht werden und können anschließend in der Mine gefunden werden. Ideen für Orte an denen die Chests spawnen könnten:
-	Unter Vorkommen, Chest kommt zum Vorschein, wenn Vorkommen abgebaut wurde
-	Hinter brüchigen Wänden, diese können mit Spitzhacke zerstört werden, dahinter befindet sich ein kleiner Raum mit Chest
-	Einfach Random im Level, bewacht von Gegnern	
-	Zum ausgraben unter lockerer Erde

Waffen und Rüstungen zum Ausrüsten spawnen zufällig platziert in Levels, immer bei einem Toten adventurer.
Brüchige Wände: geringe spawnchance, Dahinter befindet sich immer etwas Wertvolles: Großes Vorkommen, treasure chest, toter adventurer mit Waffe oder Rüstung, Upgrade
Alle x Stages wenn ein neuer Minenabschnitt betreten wird gibt es eine Lore mit der der Spieler zurück an die Oberfläche kann, diese wird von Gegnern bewacht, sodass der Spieler keine Chance hat sollte er mit der Lore die Mine betreten. Nur bei neuem Minenabschnitt für mehr Tragweite von Entscheidungen, Spieler muss vorausplanen, kann dafür sorgen, dass man versucht durch die Stages durchzurennen um zur nächsten Lore zu kommen.
Idee: Am Ausgang teaser für Loot im nächsten Level, wenn sich ein Blueprint in der nächsten Stage befindet könnte es aus dem Ausgang leuchten oder so. Um nochmal mehr den Gamble Aspekt auszuspielen.
Seltenes Event: Riesiges Vorkommen, benötigt lange zum abbauen und enthält eine sehr große Menge an Blutkristallen. Sobald der Spieler anfängt dieses abzubauen spawnen Gegner, welche den Spieler attackieren, endlos in einem bestimmten Zeitintervall, bis der Spieler das Vorkommen abgebaut hat.
Shop, immer beim Übergang in den nächsten Minenabschnitt könnte es einen Shop geben, der Consumables verkauft.
Refill Heiltrank bei jedem neuen Minenabschnitt, vielleicht sogar bei jeder Stage und Nebelschaden ist sehr hoch, um jeder einzelne Stage zeitlich begrenzt zu machen damit der Spieler sich mehr dafür entscheiden muss für was er in einer Stage geht.

Gameplay an sich nicht sonderlich fordernd, looten und gameplay in level recht simpel, tiefe kommt von konstanten Entscheidungen, die der Spieler zu treffen hat. Sollten versuchen die verschiedenen Ressourcen an unterschiedliche Orte zu bekommen aber von denselben Spieler Ressourcen abhängig zu machen, damit dieser sich konstant dafür entscheiden muss was gerade wichtiger ist und wofür er gehen sollte. 
Generelles Map-Design: mehrere aneinandergekettete Räume mit recht linearem Weg zum Ausgang, diese Main Räume sind gefüllt mit Bloodcrystals, von ihnen Spreizen sich immer mal wieder Zwischenräume ab, die Loot enthalten, versperrt von abzubauenden Steinen. Raum mit Upgrades, Raum mit Waffen, Raum mit Crystals, irgendwie visuell anteasern was je in einem Raum drin ist (Welcher Waffentyp, Upgradetyp), so können Spieler dann abschätzen was in einer Stage das wertvollste für sie ist, dafür gehen und nicht genug Zeit für alles haben.
Offene Frage: Wo genau spawnt welche Ressource
Ressourcen in Leveln -> Crystals(Vorkommen, Gegner; Spitzhacke), adventurer->Waffen/Rüstungen(können einfach random im Level spawnen), Upgrades(), Blueprints() 

# Kampsystem

Jede Kampfrunde besteht aus drei Aktionen, beide Parteien wählen gleichzeitig ihre Aktionen aus und führen sie auch gleichzeitig durch. Es gibt zwei verschiedene Arten von Attacken, schnelle und starke. Schnelle Attacken benötigen eine Aktion, starke Attacken benötigen zwei oder sogar drei Aktionen. Spieler können jederzeit zwei Waffen bei sich führen und diese innerhalb eines Kampfes durch das Verwenden einer Aktion wechseln.
Jede Waffe hat schnelle sowie starke Attacken, synergiert aber unterschiedlich gut mit diesen. Schnelle und Starke Waffen können mit ihren Angriffen Effekte übertragen, die vom jeweils anderen Waffentyp ausgelöst werden können. Das Ziel eines Kampfes ist es, unterschiedliche Synergien und Effekte der unterschiedlichen Waffen und Angriffstypen auszulösen und dabei das Aktionssystem clever auszunutzen. 
Beispiel: Ein Dolch, der mit einer schnellen Attacke einen stapelbaren Effekt auf den Gegner überträgt, der von einer starken Attacke ausgelöst wird und extra Schaden anrichtet. Der Spieler nutzt die erste Kampfrunde, um zweimal diese Attacke zu benutzen und so zweimal den Effekt auf den Gegner legt, die dritte Aktion nutzt er, um zu seinem starken Zweihandschwert zu wechseln. In der zweiten Kampfrunde benutzt er alle drei Aktionen für einen Angriff, zusammen mit dem Zusatzschaden des Dolch-Effektes wird der Gegner besiegt.
Gegner haben vorhersagbare Angriffsmuster. Ein Golem wird so gut wie immer eine starke Attacke benutzen und ein Goblin (oder ähnliches) immer schnelle. So können geübte Spieler um die Gegnertypen herumspielen. 
Es gibt verschiedenste defensive Optionen: 
-	einfache Blocks, die während der Aktion in der sie ausgeführt werden Schaden negieren.
-	Schnelle Angriffe die den Schaden des Gegners für gewisse Zeit reduzieren
-	Starke Angriffe, die in den auflade-Aktionen Schaden negieren.
Defensive Optionen werden unterschiedlich gut gegen starke oder schnelle Angriffe funktionieren. So gibt es immer die Möglichkeit für einen perfekt ausgespielten Kampf, indem der Spieler so gut wie keinen Schaden nimmt. Die Schwierigkeit liegt nun darin, herauszufinden was jeder Gegner macht, zwei Waffen zu finden die gut zusammen funktionieren und sich für jeden Gegner die perfekte Strategie zu suchen.

# Consumables

Dynamit zum sofortigem Abbau von Vorkommen und zerstören von brüchigen Wänden.
Streichhölzer
Healing
Drill, zum abbauen der riesen Vorkommen

# Ressourcen und Upgrades

Bloodcrystals haben verschiedene Qualitätsstufen. In jedem Minenabschnitt gibt es eine Festgelegte Qualistufe, wird von Abschnitt zu Abschnitt größer. Bessere Upgrades können erst mit besseren Bloodcrystals freigeschaltet werden.
Verbesserbarer Heiltrank, vielleicht auch mit extra Ressource (Corrupted Tree von dem Man eine Rote Frucht) oder einfach käuflich verbesserbar in hub
Upgrades: Upgrades, die je mit einem Schadenstyp skalieren. Wenn der Spieler ein Upgrade findet, sucht er sich einen der Schadenstypen aus und bekommt darauf ein Upgrade, oder Upgrade ist immer festgelegt ein Typ.

# Spezial Fähigkeiten

* Schwimmen: Es könnten Abschnitte einer Stage von einem Fluss blockiert werden oder eine kleine Insel sich in einem See befinden, wo mehr Loot ist und man nur durch eine Schwimmen-Fähigkeit hinkommt.
* Klettern: Es könnte höhergelegene Abschnitte geben, die man nur durch Klettern erreichen kann.
* Graben: Wände mit sichtbar anderer Erde davor, mit Graben-Fähigkeit kann man sich drunter durchgraben und kommt in einen kleinen Extra Raum.

# UI

![](https://cdn.discordapp.com/attachments/961576903850991617/972871899644301382/UI.gif)

> **Lebensleiste:** Besteht aus HP (rot) und Sauerstoff (Grau)

![](https://cdn.discordapp.com/attachments/961576903850991617/972853017688813588/HPBar2.png)

> **Waffenslots:** Haben 2 unterschiedliche größen. (Groß = Diese Waffe wird von dem Charakter geführt | Klein = Diese Waffe trägt der Charakter bei sich und kann jederzeit zu dieser wechseln.) **Waffen wechseln standarthaft mit E**

![](https://cdn.discordapp.com/attachments/961576903850991617/972871598682042439/Waffenslot.gif)

> **Inventar:** 5 Slots die der Spieler mit consumables belegen kann. **Items werden mit den Tasten 1-5 benutzt**

![](https://cdn.discordapp.com/attachments/961576903850991617/972853018024349766/Inventar.png)

> **Blutkristall Anzeige:** Zeigt die Anzahl an Blutkristallen die der Spieler bei sich trägt an.

![](https://cdn.discordapp.com/attachments/961576903850991617/972853018234077234/kristall.png)

# Artstyle

### Color Palette:

![](https://cdn.discordapp.com/attachments/961576903850991617/972877717097832508/CrimsonMineColorPaletteBig.png)

### Charakter:

![](https://cdn.discordapp.com/attachments/908031977431646228/972870481319460874/Sprite-0005.png)

* Konzeptart für 2D (Dialogfenster)
* 16 x 32 Pixel
* Ohne Outlines
* Farben: Beige- und Erdtöne kombiniert mit Rot

![Walkingcycle](https://cdn.discordapp.com/attachments/908031977431646228/973209583524933672/Smallerdudall-Sheet-Recovered-Recovered.png)

![](https://cdn.discordapp.com/attachments/961576903850991617/972860134655143986/TopDownShopKeeper1.png)

* Konzeptart für Topdown
* 16 x 24 Pixel
* Ohne Outlines
* Farben: Beige- und Erdtöne kombiniert mit Rot

### Environment:

![](https://cdn.discordapp.com/attachments/961576903850991617/972869539484270662/UI_Mockup.gif)

* Tilesize: 16 x 16 Pixel
* Stil: Eher "realistisch" und "Körnig". Keine großen einfarbigen Flächen. Dafür aber viel Textur.
* Nebel: Wolkenartige Flächen die sich langsam über den Boden bewegen (Von Links nach Rechts und umgekehrt)

# Steuerung

![](https://cdn.discordapp.com/attachments/961576903850991617/972868300684021841/keybinds.png)
