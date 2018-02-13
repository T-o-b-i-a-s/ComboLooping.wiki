# Verzögerter Bolus, Multiwave-Bolus – wie mache ich das?
Der OpenAPS-Algorithmus unterstützt keinen parallel laufenden verzögerten Bolus oder Multiwave-Bolus. Über folgende Varianten kannst Du aber Dein Ziel erreichen:
* Stelle auf dem **Aktionen-Tab** in AndroidAPS vor dem Essen als **temporäres Ziel** “Bald essen” mit **Ziel 80** für mehrere Stunden ein. Die Dauer sollte sich an der Dauer orientieren, die auch ein verzögerter Bolus haben würde. 
Dann die **vollständigen Kohlenhydrate der Mahlzeit eingeben**, allerdings nicht die vom Bolusrechner vorgeschlagenen Werte direkt übernehmen. Sofern ein Multiwave-ähnlicher Bolus abgegeben werden soll, mit der Kohlenhydrat-Eingabe den sofort wirkenden Anteil als Bolus abgeben. Je nach Mahlzeit muss der Algorithmus nun eine **sehr hohe temporäre Basalrate** abgeben, um dem Blutzucker-Anstieg entgegen zu wirken. Hier sollte sehr vorsichtig mit den Sicherheits-Beschränkung der Basalrate (Max IE/h, Maximale Basal-IOB) experimentiert und diese ggf. temporär verändert werden.

![Temporäres Ziel](https://github.com/T-o-b-i-a-s/ComboLooping/blob/master/resources/Temporaeres_ziel.png?raw=true)

* Alternativ kann auf dem **Aktionen-Tab** im AndoidAPS ein **Profilwechsel** mit der Dauer des verzögerten Bolus und einem entsprechend **erhöhten Prozentsatz** erfolgen. Dazu muss kein weiteres Profil (z.B. in Nightscout) vorhanden sein. 
Den richtigen Prozentsatz kann man über die durchschnittliche Basalrate im gewählten Zeitraum und die benötigte Insulinmenge berechnen. Ein gewünschter verzögerter Bolus von 4 IE über 4 Stunden bei einer Basalrate von 0,5 IE/h würde also eine temporäre Basalrate von **300%** erfordern.

![Temporäre Basalrate](https://github.com/T-o-b-i-a-s/ComboLooping/blob/master/resources/300_prozent_Basalrate.png?raw=true)

# Alarme bei der Bolus-Abgabe
* Stellt AndroidAPS fest, dass in derselben Minute ein identisch hoher Bolus bereits gegeben wurde, wird die **Bolusabgabe mit identischen Werten verhindert**. Daher einfach kurz warten und die Bolusabgabe **nach zwei Minuten nochmal versuchen**.
* Hintergrund ist ein **Sicherheitsmechanismus**, der kontinuierlich die Bolushistorie der Pumpe ausliest, um das Insulin on Board (IOB) korrekt berechnen zu können, selbst wenn ein Bolus direkt über die Pumpe abgegeben wurde. Hier müssen nicht unterscheidbare Einträge verhindert werden.

![Doppelbolus](https://raw.githubusercontent.com/T-o-b-i-a-s/ComboLooping/f9c56c930dc564c1649cd8e3764e077ffc02c5ef/resources/Doppelbolus.png)

* Dieser Mechanismus ist auch für eine zweite Fehlerursache verantwortlich: Wenn während der Nutzung des Bolus-Rechners ein weiterer Bolus über die Pumpe abgegeben wird und sich dadurch die **Bolus-Historie verändert**, ist die Grundlage der Bolus-Berechnung falsch und der Bolus wird abgebrochen.

![Abgebrochener Bolus](https://raw.githubusercontent.com/T-o-b-i-a-s/ComboLooping/f9c56c930dc564c1649cd8e3764e077ffc02c5ef/resources/History_changed.png)

# Katheter wechseln
* Im Gegensatz zum üblichen Vorgehen nutzt AndroidAAPS/Combo nicht die "Katheter füllen" Funktion der Pumpe, sondern befüllt den Katheter mit Hilfe eines normalen Bolus, der nicht in der Historie auftaucht. Das hat den Vorteil, dass dadurch keine aktuell laufende temporäre Basalrate unterbrochen wird.
* Somit zum Wechseln des Katheters zunächst den alten Katheter entfernen und den neuen anschließen, aber noch nicht setzen.
* Auf dem **Aktionen-Tab** im AndoidAPS über den Knopf "**Vorfüllen/Füllen**" die Menge an Insulin einstellen, die zum Befüllen nötig ist und den Füllvorgang starten. Sollte die Menge nicht reichen, den Vogang ggf. wiederholen. 
* Anschließend den neuen Katheter setzen.

# Ampulle wechseln
* Der Wechsel der Ampulle kann nicht über AndroidAAPS erfolgen, sondern muss wie bisher **direkt über die Pumpe** durchgefürht werden.
* Dazu durch langes Drucken auf **Closed Loop** auf dem Home-Bildschirm von AndroidAAPS **Pausiere Loop für 1h** auswählen
* Nun Pumpe vom Körper trennen, Tastensperre deaktivieren, Pumpe in **Stop** setzen und **Ampulle wechseln** auswählen.
* Ampulle wie bisher asutauschen und wenn nötig Katheter neu setzen.
* Anschließend durch langes Drücken auf **Pausiert** wieder **Forsetzen** wählen.

# Pumpe ablegen
* Durch langes Drucken auf **Closed Loop** auf dem Home-Bildschirm von AndroidAAPS **Trenne Pumpe** für die gewünschte Dauer auswählen.
* Nun kann die Pumpe abgelegt werden, die Basalrate ist auf 0% gesetzt.
* Nach dem erneuten Anlegen der Pumpe durch langes Drücken auf **Pausiert** wieder **Forsetzen** wählen. 
