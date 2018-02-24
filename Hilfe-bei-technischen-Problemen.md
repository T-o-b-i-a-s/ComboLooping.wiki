# Warum klappt das Koppeln mit der Pumpe in der App “ruffy” nicht?
Das kann mehrere Ursachen haben. Probiere folgende Schritte aus:
1. Lege eine **frische bzw. volle Batterie** in die Pumpe ein. Siehe Abschnitt zur Batterie unten.
Achte darauf, dass die Pumpe direkt neben dem Smartphone liegt.
1. Lösche bereits verbundene Geräte im Bluetooth-Menü der Pumpe:  **BLUETOOTH-EINSTELLUNGEN / VERBUND. GERÄT / ENTFERNEN**, bis dort **KEIN GERÄT** erscheint.
1. Lösche eine bereits per Bluetooth verbundene Pumpe im Handy: Unter Einstellungen / Bluetooth das gekoppelte Gerät “SpiritCombo” entfernen
1. Starte nun ruffy auf dem Handy und gehe ins Bluetooth-Menü der Pumpe zum Menüpunkt **GERÄT HINZUFÜGEN / VER. HERSTELLEN**. Drücke mit der einen Hand auf **CONNECT!** in ruffy und bestätige mit der anderen direkt danach den Verbindungsaufbau an der Pumpe: **STARTEN**. Hier ist das **Timing wichtig**, wenn es nicht klappt ggf. nochmal mit kürzerem oder längerem Abstand zwischen beiden Aktionen probieren.
1. Starte das Handy einmal komplett neu.
1. Falls die Pumpe das Handy überhaupt nicht als möglichen Kommunikationspartner anzeigt, ist der Bluetooth-Stack Deines Smartphones vermutlich nicht kompatibel mit der Pumpe. Stelle sicher, dass Du wirklich ein relativ neues LineageOS ≥ 14.1 oder Android ≥ 8.1 (Oreo) nutzt. Falls möglich, probiere eventuell ein anderes Smartphone aus.
Eine Liste der bereits erfolgreich eingesetzten Smartphones findest Du unter [AAPS Phones](https://docs.google.com/spreadsheets/d/1gZAsN6f0gv6tkgy9EBsYl0BQNhna0RDqA9QGycAqCQc/edit#gid=698881435).

# Pumpe nicht erreichbar. Was kann ich dagegen tun?
## Alarmierung zur Nicht-Erreichbarkeit der Pumpe aktivieren
* Stelle sicher, dass in AndroidAPS unter **Einstellungen / Lokale Alarme** der **Alarm, wenn Pumpe nicht erreichbar ist** eingeschaltet ist und setze **Pumpe ist nicht erreichbar Grenze [Min]** auf **31 Minuten**. 
* Diese Dauer ist lang genug, um das Handy mal versehentlich auf dem Tisch liegen zu lassen, wenn man den Raum verlässt. Auf der anderen Seite ist es gerade etwas länger als eine temporäre Basalrate und wart damit rechtzeitig, wenn die Therapie nicht planmäßig weitergeführt werden kann.

## Erreichbarkeit der Pumpe wieder herstellen
* Wenn AndroidAPS einen “**Pumpe ist nicht erreichbar**” Alarm meldet, hebe zunächst die Tastensperre auf und **drücke irgendeine Taste auf der Pumpe** (z.B. "Nach unten" Knopf). Sobald dann das Display der Pumpe wieder leer ist, drücke **AKTUALISIEREN** auf dem Combo Tab in AndroidAPS. Meistens klappt dann die Kommunikation wieder.
* Wenn das nichts hilft, starte Dein Smartphone neu. Nach dem Neustart wird AndroidAPS und ruffy wieder aktiviert und eine neue Verbindung mit der Pumpe aufgebaut.
* Die Tests mit unterschiedlichen Smartphones lassen vermuten, dass bestimmte Smartphones öfter den “Pumpe nicht erreichbar” Fehler auslösen als andere. Unter [AAPS Phones](https://docs.google.com/spreadsheets/d/1gZAsN6f0gv6tkgy9EBsYl0BQNhna0RDqA9QGycAqCQc/edit#gid=698881435) sind erfolgreich getestete Smartphones aufgeführt. 

## Ursachen und Folgen häufiger Kommunikationsfehler 
* Bei Telefonen mit **wenig Speicher** (oder **aggressiven Energiespareinstellungen**) wird AndroidAPS häufig beendet. Du erkennst das daran, dass die Bolus- und Rechner-Schaltflächen auf dem Startbildschirm beim Öffnen von AAPS nicht angezeigt werden, weil sich das System gearde initialisiert. Dies kann beim Start falsche "Pumpe-nicht-erreichbar-Alarme" auslösen. Im Feld "Letzte Verbindung" der Combo-Registerkarte kannst Du überprüfen, wann AndroidAPS zuletzt mit der Pumpe kommuniziert hat.

![Pumpe nicht erreichbar](https://github.com/T-o-b-i-a-s/ComboLooping/blob/master/resources/Pumpe_nicht_errecihbar.png?raw=true)

![Pumpe nicht erreichbar](https://github.com/T-o-b-i-a-s/ComboLooping/blob/master/resources/Pumpe_nicht_errecihbar_ComboTab.png?raw=true)

* Außerdem kann durch diesen Fehler die **Batterie der Pumpe schneller entleert werden**, da das Basalprofil beim Neustart der App von der Pumpe ausgelesen wird. 
* Zudem erhöht es die Wahrscheinlichkeit, den Fehler hervorzurufen, der dazu führt, dass die Pumpe alle eingehenden Verbindungen zurückweist, bis eine Taste an der Pumpe gedrückt wird.

# Abbruch einer temporären Basalrate scheitert
Gelegentlich kann AndroidAPS eine TBR CANCELED-Warnung nicht automatisch abbrechen. Dann muss entweder im AndroidAPS-Combo-Reiter auf Aktualisieren gedrückt werden oder der Alarm auf der Pumpe bestätigt werden.

# Rund um die Pumpen-Batterie
## Batterie wechseln
* Nach einem “**Batterie fast leer**” Alarm sollte möglichst schnell die **Batterie gewechselt** werden, um immer genügend Energie für eine zuverlässige Bluetooth-Kommunikation mit dem Smartphone zu haben.
* Auch nach dem **Batterie fast leer** Alarm kann die Pumpe -insbesondere mit hochwertigen Batterien- meist eine ganze Zeit weiter betrieben werden. Dabei sollte man allerdings immer schon eine volle Ersatzbatterie parat haben.
* AUf der **Startseite von AndroidAAPS** lange auf **Closed Loop** drücken und dann **Loop unterbrechen für 1h" auswählen.
* Kurz abwarten, bis AndroidAPS den Befehl an die Pumpe weiter gegeben hat und das Bluetooth-Sysmbol auf der Pumpe wieder verschwunden ist.

![Bluetooth aktiv](https://github.com/T-o-b-i-a-s/ComboLooping/blob/master/resources/Compo.png?raw=true)

* Nun kann die Tastensperre an der Pumpe aufgehoben, die Pumpe in den Stop-Modus versetzt, eine eventuell abgebrochene temporäre Basalrate bestätigt und die Batterie gewechselt werden.
* Anschließend die Pumpe wieder in den Run-Modus stellen.
* Nun auf der Startseite von AndroidAPS Wieder lange auf **Unterbrochen** drücken und **Fortsetzen** wählen. Mit dem Eintreffen des nächsten Blutzucker-Werts stellt AndroidAPSdann eine ggf. erforderliche temporäre Basalrate wieder ein.

## Batterietyp und Ursachen kurzer Batterielebensdauer
* Da die intensive Bluetooth-Kommunikation viel Energie verbraucht, nutze nur hochwertige Batterien wie Energizer Ultimate Lithium, die “power one” aus dem “großen” Accu-Chek Service Pack oder Eneloop-Batterien, falls es aufladbare Akkus sein sollen.

![Energizer](https://github.com/T-o-b-i-a-s/ComboLooping/blob/master/resources/energizer-l91aa---image.jpg?raw=true)
![OnePower](https://github.com/T-o-b-i-a-s/ComboLooping/blob/master/resources/PowerOne.png?raw=true)

Typische Lebensdauer verschiedener Batteritypen:
* Energizer Ultimate Lithium: 4 bis 5 Wochen
* Power One Alkaline (Varta) from the servcie pack: 2 bis 3 Wochen
* Eneloop Akkus (BK-3MCCE): 2 bis 5 Tage

Sollte die Lebenszeit der Batterie deutlich kürzer als die oben angegebenen Zeiten sein, prüfe bitte folgende mögliche Fehlerursachen:
* Es gibt einige Varianten der verschraubbaren Batteriekappe der Combo Pumpe, die den Stromkreislauf teilweise kurzschließen und sich damit die Batteriern sehr schell entleeren. Die Kappen ohne dieses Problem kann man an den goldenen Metall-Kontakten erkennen. 
* Wenn die Uhrzeit einen kurzen Batteriewechsel nicht “überlebt”, ist vermutlich der Kondensator defekt, der während einer kurzen Stromunterbrechung die Uhrzeit weiterlaufen lässt. In diesem Fall hilft nur ein Austausch der Pumpe durch Roche, was während der Garantiezeit kein Problem ist.
* Auf manchen Smartphones wird die AndroidAPS App häufig geschlossen, um Erergie oder RAM zu sparen. Dann wird AndroidAPS bei jedem Aufuf neu initialisiert, baut eine BluetoothVerbindung zur Pumpe auf und liest die aktuelle Basalrate und die Bolus-Historie ein. Das verbraucht sehr viel Batterie und sorgt für eine kurze Batterie-Lebensdauer. Um diesem Fehler auf die Sur zu kommen, aktiviere unter **Einstellungen** die Option **Logge App-Start in NS**. Dann wird im angeschlossenen Nightscout jeder Neustart von AndroidAPS angezeigt.

# Zeitumstellung Sommer-/Winterzeit
* Aktuell unterstützt der Combo-Treiber noch keine automatische Anpassung der Uhrzeit der Pumpe.
* Ohne Anpassungen wird Wwhrend der Nacht einer Sommer-/Winterzeit-Umstellung die Uhrzeit des Smartphones aktualisiert, die Uhrzeit der Pumpe bleibt jedoch unverändert. Dadurch kommt es zur Umstellungszeit nachts um 3 Uhr zu einem Alarm wegen abweichenden Uhrzeiten zwischen den Systemen.
* Möchtest Du in der Nacht nicht geweckt werden, deaktiviere am Abend vor der Zeitumstellung die automatische Sommer-/Winterzeit-Umstellung auf dem Handy und gleiche am nächsten Morgen die Zeiten manuell an.