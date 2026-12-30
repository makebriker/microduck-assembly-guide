# Microduck HD-1910: Bauanleitung in Bildern

Der Roboter Microduck mit 15 Feetech-Servos HD-1910, Schritt für Schritt: Beine, Rumpf, Hals und Kopf. Jedes Servo ist nummeriert, jedes Kabel und jede Schraube ist zu sehen.

Sprache: [English](README.md) · **Deutsch** · [Español](README.es.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [简体中文](README.zh.md)

[Drehbare 3D-Version](https://makebriker.github.io/microduck-assembly-guide/#de) · [PDF zum Drucken](pdf/microduck-hd1910-de.pdf)

> Maschinelle Übersetzung, noch nicht von Muttersprachlern geprüft. Bei Unklarheiten gilt der englische Text.

> **Von uns noch nicht an echter Hardware gebaut: UNVERIFIED (nicht geprüft).** Die Positionen stammen aus den 3D-Dateien. Die Reihenfolge folgt kissqys Fotos einer echten HD-1910-Ente und der Anleitung von kryakva. Kabelwege, Platinen und Akku sind nur ungefähr gezeichnet.

![Microduck HD-1910](img/cover.webp)

**Gelbe Nummer** = Servo, an dem du gerade arbeitest. **Weiße Nummer** = schon eingebautes Servo. **Gestrichelte Nummer** = Servo hinter anderen Teilen. **Rot** = Schrauben. **Magenta** = Kabel. **◎** = Kugellager. **⎯** = Servokabel. **✓** = so sieht es fertig aus. Links und rechts gelten aus Sicht der Ente.

## Inhalt

- <a href="#S">**Servos einrichten**</a>: <a href="#S1">S1</a> <a href="#S2">S2</a> <a href="#S3">S3</a> <a href="#S4">S4</a> <a href="#S5">S5</a> <a href="#S6">S6</a> <a href="#S7">S7</a> <a href="#S8">S8</a>
- <a href="#R">**Rechtes Bein**</a>: <a href="#R1">R1</a> <a href="#R2">R2</a> <a href="#R3">R3</a> <a href="#R4">R4</a> <a href="#R5">R5</a> <a href="#R6">R6</a> <a href="#R7">R7</a>
- <a href="#L">**Linkes Bein**</a>: <a href="#L1">L1</a> <a href="#L2">L2</a> <a href="#L3">L3</a> <a href="#L4">L4</a> <a href="#L5">L5</a> <a href="#L6">L6</a> <a href="#L7">L7</a>
- <a href="#T">**Rumpf und Hüften**</a>: <a href="#T1">T1</a> <a href="#T2">T2</a> <a href="#T3">T3</a> <a href="#T4">T4</a> <a href="#T5">T5</a> <a href="#T6">T6</a> <a href="#T7">T7</a> <a href="#T8">T8</a> <a href="#T9">T9</a> <a href="#T10">T10</a> <a href="#T11">T11</a>
- <a href="#H">**Hals und Kopf**</a>: <a href="#H1">H1</a> <a href="#H2">H2</a> <a href="#H3">H3</a> <a href="#H4">H4</a> <a href="#H5">H5</a> <a href="#H6">H6</a> <a href="#H7">H7</a> <a href="#H8">H8</a> <a href="#H9">H9</a> <a href="#H10">H10</a> <a href="#H11">H11</a> <a href="#H12">H12</a> <a href="#H13">H13</a>

## Servonummern

![10–14, 20–24, 30–34](img/servo-map.webp)

Gib jedem Servo seine Nummer, **immer nur einem auf einmal**, klebe ein Etikett darauf und stelle es vor dem Einbau auf die Mitte, **2048**. Schreibe nie eine Nummer, solange zwei Servos mit gleicher Nummer am selben Kabel hängen. Wie das geht, zeigen die Schritte S1–S8.

| Servo | Gelenk | Horn zeigt |
|---|---|---|
| **10** | rechte Hüfte, drehen | nach unten |
| **11** | rechte Hüfte, seitlich | nach vorn |
| **12** | rechte Hüfte, vor/zurück | zur Mitte der Ente |
| **13** | rechtes Knie | zur Mitte der Ente |
| **14** | rechter Knöchel | nach außen |
| **20** | linke Hüfte, drehen | nach unten |
| **21** | linke Hüfte, seitlich | nach vorn |
| **22** | linke Hüfte, vor/zurück | zur Mitte der Ente |
| **23** | linkes Knie | zur Mitte der Ente |
| **24** | linker Knöchel | nach außen |
| **30** | Hals, vor/zurück | nach links |
| **31** | Kopf, nicken | nach links |
| **32** | Kopf, drehen | nach unten |
| **33** | Kopf, seitlich neigen | nach vorn |
| **34** | Schnabel | nach links |


## Verkabelung

![HUB → 10–14, 20–24, 30–34 → HAT](img/wiring.webp)

- Vom HUB gehen vier Zweige ab: **10 → 11 → 12 → 13 → 14**, **20 → 21 → 22 → 23 → 24**, **30 → 31 → 32 → 33 → 34 → HAT** und der Lagesensor **IMU (Nummer 200)**. Welcher Zweig in welche HUB-Buchse kommt, ist egal.
- Die beiden Buchsen an einem Servo sind gleich: Jede kann der „Eingang“ sein.
- Pins am HD-1910: **1 Signal, 2 V, 3 Masse**. Beim XL330 ist die Reihenfolge umgekehrt. Verwende also nie ein XL330-Kabel oder einen Adapter, ohne ihn durchzumessen.
- **Servo 34 → HAT braucht ein gekreuztes Kabel** (2.0-mm-Stecker auf 2.5-mm-Stecker, Pins 1 und 3 vertauscht). Miss es vor dem ersten Einschalten durch.
- Der Strom für die Beine fließt vom HUB direkt in die Beine, nie durch den HAT (höchstens 3 A).
- Setze eine 5-A-Sicherung und einen Schalter zwischen Akku und HUB.
- Stecke Kabel nur bei **ausgeschaltetem** Strom ein und aus. Ein HD-1910 darf nie mehr als **8.4 V** bekommen; ein voller Akku liegt genau an dieser Grenze. Nimm auf der Werkbank 7.4 V mit Strombegrenzung.

## Bevor du anfängst

- Alle 15 Servos haben ihre Nummer, sind beschriftet und stehen auf 2048. Die Hörner wurden seitdem nicht bewegt.
- Der Strom ist aus und der Akku bleibt bis zum letzten Schritt draußen.
- Hintere Scheiben: Die Servos **30 und 31 brauchen die passive Scheibe auf der Rückseite**, weil dort Schrauben hineingehen. kryakva nimmt sie von den anderen Servos ab. An unseren Teilen **UNVERIFIED**.
- Miss jedes Servokabel durch: Nur 1–1, 2–2 und 3–3 sind verbunden, sonst nichts. Alle Adern sind schwarz, und manche Kabel werden als „reverse“ (umgekehrt) verkauft.

**Aus den Schritten gezählt.** Schrauben: 11 × M2.5×6, 6 × M2×4, 102 × M2×5, 9 × M2×6, 4 × ⌀2.3–2.5 ?. Kugellager: 3 × 10×15×3, 11 × 16×22×4. M2×4 steht nicht in der BOM: extra kaufen.

## Die Schraubenlänge ist wichtig

Das Horn ist nur **2.5 mm** dick, und 0.5 mm dahinter beginnt das Servogehäuse. Eine zu lange Schraube drückt auf das Gehäuse und **blockiert oder beschädigt das Servo**. Die Größen sind aus Feetechs 3D-Modell und unseren Druckteilen berechnet; keine wurde an echten Teilen probiert (**UNVERIFIED**).

| Wo | Schritte | Kunststoff unter dem Kopf | Geht hinein / Platz | Nimm |
|---|---|---|---|---|
| In ein Horn | R2, R3, R6, T8, T10, H2, H5 | 2.6–3.0 mm | 2.0–2.4 / 2.5 mm | **M2×5** |
| Durch dickeren Kunststoff in ein Horn oder eine hintere Scheibe | H3, H11 | 3.3–3.4 mm | 1.6–1.7 / 2.5 mm | **M2×5** |
| Schnabel auf sein Horn | H8 | 3.7–4.2 mm | 1.8–2.3 / 2.5 mm | **M2×6** |
| In ein Servogehäuse | R1, R4, T3, T7, H1, H4 | 1.8–2.0 mm | 3.0–3.2 / 3.5 mm | **M2×5** |
| Frontplatte | T9 | 1.5 mm | 3.5 / 3.5 mm | **M2×5** |
| Rumpfplatte und Rückseite des Hüfthalters | T1, T9 | 0.8–1.0 mm | 3.0–3.2 / 3.5 mm | **M2×4** |
| Rumpfplatte + Lasche des Akkuhalters | T3 | 3.4 mm | 2.6 / 3.5 mm | **M2×6** |
| Knöchel in den Fuß | R5 | 1.5 mm | 4.5 / 12 mm | **M2×6** |
| Kunststoff in Kunststoff | T6 | – | – | **M2×5** |
| Kunststoff in Kunststoff | T7 | – | – | **M2×6** |
| Kunststoff in Kunststoff | H7, H9, H12 | 1.6–2.4 mm | – | **M2.5×6** |
| Oberschenkeldeckel, hintere Mitte des Servos | T11 | 1.5 mm | – / 4.1 mm | **⌀2.3–2.5 ?** |


- **Probiere zuerst eine Schraube** von Hand. Wird sie schwergängig, bevor der Kopf aufliegt, nimm sie heraus und verwende eine kürzere. Drehe das Gelenk nach jeder Hornverbindung von Hand: Es muss sich anfühlen wie vorher.
- Wo der dickere Kunststoff einer M2×5 nur 1.6 mm Halt lässt, ginge M2×6 um 2.6–2.7 mm hinein. Das ist weiter als das Horn, endet aber knapp vor dem Gehäuse. Nimm sie nur, wenn M2×5 nicht hält, und erst nach einer Probe von Hand.
- Die BOM nennt nur selbstschneidende Schrauben. Die Hornlöcher messen 1.6 mm, das übliche Maß für ein **metrisches** M2-Gewinde. Schau zuerst in ein Hornloch: Siehst du ein Gewinde, nimm dort metrische Schrauben.

<a id="S"></a>

# Servos einrichten

Mach das einmal für jedes der 15 Servos, bevor du etwas zusammenbaust. Du brauchst die Platine FE-URT-2, einen Windows-Computer und Feetechs Programm [FD](https://www.feetechrc.com/software.html) (wir hatten 1.9.8.3). Die blauen Zahlen in den Bildern gehören zu den nummerierten Zeilen. Wir haben diese Schritte mit unseren eigenen Servos gemacht.

<a id="S1"></a>

## S1. Ein Servo anschließen

![S1](img/S1.webp)

1. Stecke **ein** Servo in eine weiße 3-polige Buchse `TTL-Bus` der URT-2. Die Stecker sind verschieden (2.0 mm und 2.5 mm), du brauchst also ein Adapterkabel. Am Servo sitzt die Buchse in der Aussparung auf der Seite mit dem Etikett.
2. Miss das Kabel vorher durch: Servo-Pin 1 an `S`, Pin 2 an `V1`, Pin 3 an `G`. Bei unserem Kabel ist Weiß `S`, Rot `V1` und Schwarz `G`. Die Farben können anders sein, also verlass dich auf das Messgerät.
3. Verbinde die URT-2 über ein USB-**Datenkabel** mit dem Computer. Der Strom für das Servo kommt über USB.

✓ **Prüfen:** Im Windows-Geräte-Manager erscheint unter **Ports (COM & LPT)** (Anschlüsse) eine Zeile mit **CH343**. Merke dir ihre COM-Nummer.

⚠ **Hinweis:** Der Schalter `3V3` / `5V` stellt nur den Signalpegel ein; bei uns funktioniert `3V3`.

<a id="S2"></a>

## S2. Mit dem Akku versorgen

![S2](img/S2.webp)

1. Für jede Bewegung unter Last kommt ein Akku oder ein Netzteil dazu, und **USB bleibt angeschlossen**. Verbinde **+** mit `V1` und **−** mit `G`, dem Paar auf der Seite `TTL-Bus`. Das Paar `V2` / `G` bleibt leer.
2. Nimm 7.4 V und nie mehr als **8.4 V**. Die Platine verträgt bis zu 12 V, das Servo nicht. Miss den Akku vorher und setze eine Sicherung mit 2 A in die **+**-Leitung.
3. Einschalten: zuerst USB, dann der Akku. Ausschalten: zuerst der Akku, dann USB.
4. Zum Finden und Nummerieren reicht USB allein: Die Platine gibt etwa 5 V an das Servo weiter. Auch zur Mitte haben sich unsere Servos so bewegt, ohne dass etwas an ihnen befestigt war. Die blauen Schraubklemmen bleiben dann leer.

✓ **Prüfen:** Zwischen `V1` und `G` zeigt das Messgerät etwa 5 V nur mit USB oder die Akkuspannung mit angeschlossenem Akku.

⚠ **Hinweis:** Darf man beides zugleich anschließen? Ja, so sieht es der Hersteller vor: [Feetechs Datenblatt](https://akizukidenshi.com/goodsaffix/URT-2.pdf) zeigt USB und externe Versorgung zusammen, und [ArmDojos Anleitung](https://armdojo.com/blogs/guides/feetech-servo-setup-guide-fe-urt-2-wiring-voltage-ids) sagt dasselbe für den HD-1910. Manche Bauanleitungen warnen, dass Strom in den Computer zurückfließen könnte; an unserer Platine haben wir davon nichts bemerkt. Richte dich nach den Buchstaben auf der Platine: In einem Bild im Datenblatt sind + und − vertauscht.

<a id="S3"></a>

## S3. FD mit der Platine verbinden

![S3](img/S3.webp)

1. Starte FD. Wähle bei **Com** deine COM-Nummer.
2. Stelle **BaudR** auf **1000000**. FD startet mit 115200, und bei dieser Geschwindigkeit antwortet ein neues Servo nicht.
3. Klicke auf **Open**.

✓ **Prüfen:** Auf der Taste steht jetzt **Close**.

⚠ **Hinweis:** Keine COM-Nummer in der Liste? Probiere zuerst ein anderes USB-Kabel: Manche laden nur. Probiere danach den Treiber `CH341SER` von WCH.

<a id="S4"></a>

## S4. Das Servo finden

![S4](img/S4.webp)

1. Klicke auf **Search**.
2. Ein neues Servo erscheint mit ID **1** und dem Namen HDS1910.
3. Klicke auf seine Zeile, um es auszuwählen.

✓ **Prüfen:** Über der Liste steht **Select ID:1**. Rechts zeigt **Voltage** etwa 4.5 V mit USB oder die Akkuspannung und **State** zeigt **Normal**.

⚠ **Hinweis:** Nichts gefunden? Prüfe **BaudR** und das Kabel. Schließe nur ein Servo an: Neue Servos haben alle die Nummer 1 und stören sich gegenseitig.

<a id="S5"></a>

## S5. Die Nummer vergeben

![S5](img/S5.webp)

1. Öffne den Reiter **Programming**.
2. Klicke auf die Zeile **Main ID**.
3. Tippe unten rechts die neue Nummer ein, zum Beispiel **10**. Welche du brauchst, steht oben in der Tabelle der Servonummern.
4. Klicke auf die Taste **Save** direkt daneben, **nicht** auf die oben.

⚠ **Hinweis:** Ändere sonst nichts in dieser Tabelle.

<a id="S6"></a>

## S6. „Parameter save failed“ ist hier normal

![S6](img/S6.webp)

1. FD meldet jetzt vielleicht **Parameter save failed** (Speichern fehlgeschlagen). Klicke auf **OK**. Speichere nicht noch einmal.
2. Klicke auf **Search**.
3. Das Servo erscheint mit seiner neuen Nummer.

✓ **Prüfen:** In der Liste steht nur die neue Nummer.

⚠ **Hinweis:** Das Servo antwortet sofort unter der neuen Nummer. FD wartet wahrscheinlich noch auf die alte. Steht die alte Nummer noch in der Liste, wiederhole Schritt S5.

<a id="S7"></a>

## S7. Auf 2048 stellen

![S7](img/S7.webp)

1. Am Servo darf nichts befestigt sein, und die Welle muss sich frei drehen können. Öffne den Reiter **Debug** und klicke auf die Zeile des Servos.
2. Trage **Acc 10**, **Speed 200** und **Goal 2048** ein.
3. Klicke auf **Set**. Bewegt sich das Servo nicht, setze das Häkchen bei **Torque Enable** und klicke noch einmal auf **Set**.
4. Warte, bis es stillsteht, und lies dann **Position** ab.

✓ **Prüfen:** **Position** zeigt 2048 oder einen Schritt mehr oder weniger.

⚠ **Hinweis:** Lass **Acc** nie auf 0: Das bedeutet volle Beschleunigung, und das Servo springt. Die Taste **Offset** brauchst du nicht.

<a id="S8"></a>

## S8. Beschriften, dann das nächste

![S8](img/S8.webp)

1. Trenne zuerst den Akku, falls du einen benutzt, dann das USB-Kabel, dann das Servo.
2. Schreibe die Nummer in das weiße Feld **ID** auf dem Servo oder klebe ein Etikett darauf.
3. Drehe die Welle ab jetzt nicht mehr. Hat sie sich bewegt, wiederhole Schritt S7.
4. Mach die Schritte S1 bis S7 mit dem nächsten Servo. Hake jedes im Bild ab.

✓ **Prüfen:** 15 Servos mit 15 verschiedenen Nummern, alle auf 2048.

⚠ **Hinweis:** Das Horn ist noch nicht montiert? Setze es jetzt auf, das Servo steht auf 2048 und ist abgesteckt. Wähle die Stellung, in der die Löcher am besten zu den Gehäusekanten ausgerichtet sind. An unseren Teilen **UNVERIFIED**.

<a id="R"></a>

# Rechtes Bein

Auf der Werkbank, ohne den Rumpf.

<a id="R1"></a>

## R1. Servos 12 und 13 an die Oberschenkelplatte

![R1](img/R1.webp)

1. Lege Servo **12** und Servo **13** nebeneinander, Hörner in dieselbe Richtung. 12 liegt flach, 13 steht mit dem Ende nach oben.
2. Setze `upper_leg_rigidity_plate` über beide Hörner. Jedes Horn sitzt in der Mitte seines Rings.
3. Zwei Schrauben in jedes Servo.

✓ **Prüfen:** Beide Hörner drehen sich, ohne die Platte zu berühren.

Echte Fotos (kissqy): [leg-01](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-01-studio.webp)

<a id="R2"></a>

## R2. Hüfthalter an Servo 12

![R2](img/R2.webp)

1. Drücke ein Kugellager 16×22×4 auf den runden Absatz von `hip_l`.
2. Servo 12 auf 2048: Setze `hip_l` wie gezeichnet auf das Horn. Die zweite runde Fläche zeigt zur Vorderseite der Ente.
3. Vier Schrauben, über Kreuz. Das Lager sitzt am Ende im Ring der Platte.

✓ **Prüfen:** Der Halter liegt flach auf dem Horn und schwingt frei.

⚠ **Hinweis:** Die Datei heißt für beide Beine `hip_l`: Es ist dasselbe Teil, kein linkes.

Echte Fotos (kissqy): [leg-02](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-02-studio.webp) · [leg-03](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-03-studio.webp)

<a id="R3"></a>

## R3. Unterschenkel an Servo 13

![R3](img/R3.webp)

1. Drücke ein Kugellager 16×22×4 auf den runden Absatz von `leg`.
2. Servo 13 auf 2048: Halte den Unterschenkel **gerade nach unten**.
3. Die vier Löcher bilden ein X, kein +. Das Horn hat 8 Löcher, sie passen also, **ohne das Horn zu bewegen**. Vier Schrauben.

✓ **Prüfen:** Bei 2048 ist das Knie gerade.

⚠ **Hinweis:** Passen die Löcher nicht, hör auf. Drehe nicht das Horn oder das Servo, damit es passt.

Echte Fotos (kissqy): [leg-04](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-04-studio.webp) · [leg-05](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-05-studio.webp)

<a id="R4"></a>

## R4. Servo 14 an den Unterschenkel

![R4](img/R4.webp)

1. Servo **14** kommt an die **Innenseite** des Unterschenkels, das Horn zeigt **nach außen**, vom Unterschenkel weg.
2. Seine hintere Mitte liegt auf dem runden Zapfen unten am Unterschenkel.
3. Zwei Schrauben durch den Unterschenkel in das Servo.

✓ **Prüfen:** Beide Buchsen von Servo 14 sind noch erreichbar.

Echte Fotos (kissqy): [leg-06](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-06-studio.webp)

<a id="R5"></a>

## R5. Der Fuß

![R5](img/R5.webp)

1. Drücke das kleine Kugellager 10×15×3 von innen in die **innere** Wand von `ankle_right`.
2. Setze `ankle_right` in `foot_right`. Eine Schraube M2×6 von oben.
3. Ziehe die weiche `sole_right` über die Unterseite.

⚠ **Hinweis:** Unser `ankle_right` ist ein einziges U-förmiges Teil. Bei kissqy sind es zwei Teile, deshalb sehen die Fotos anders aus.

Echte Fotos (kissqy): [leg-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-07-studio.webp) · [leg-08](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-08-studio.webp) · [leg-09](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-09-studio.webp)

<a id="R6"></a>

## R6. Fuß an Servo 14

![R6](img/R6.webp)

1. Führe den Fuß von unten heran. Der Zapfen des Unterschenkels geht in das kleine Lager, das Horn hinter die Wand mit vier Löchern.
2. Servo 14 auf 2048: Halte die Sohle waagerecht.
3. Vier Schrauben von außen.

✓ **Prüfen:** Der Fuß kippt frei nach vorn und hinten, und bei 2048 ist die Sohle waagerecht.

Echte Fotos (kissqy): [leg-10](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-10-studio.webp) · [leg-11](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-11-studio.webp) · [leg-12](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-12-studio.webp)

<a id="R7"></a>

## R7. Kabel 12 → 13 → 14

![R7](img/R7.webp)

1. Ein Kabel von der **unteren** Buchse von 12 zur **vorderen** Buchse von 13.
2. Ein Kabel von der **hinteren** Buchse von 13 zur **hinteren** Buchse von 14.
3. Lass die **obere** Buchse von 12 für Schritt T10 frei. Die andere Buchse von 14 bleibt leer: Dort endet die Kette.

✓ **Prüfen:** Beuge Knie und Knöchel in beide Richtungen bis zum Anschlag. Kein Kabel spannt oder wird eingeklemmt.

Echte Fotos (kissqy): [leg-13](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-13-studio.webp)

<a id="L"></a>

# Linkes Bein

Das Spiegelbild des rechten Beins: Servos 20–24 statt 10–14.

<a id="L1"></a>

## L1. Servos 22 und 23 an die Oberschenkelplatte

![L1](img/L1.webp)

1. Lege Servo **22** und Servo **23** nebeneinander, Hörner in dieselbe Richtung. 22 liegt flach, 23 steht mit dem Ende nach oben.
2. Setze `upper_leg_rigidity_plate` über beide Hörner. Jedes Horn sitzt in der Mitte seines Rings.
3. Zwei Schrauben in jedes Servo.

✓ **Prüfen:** Beide Hörner drehen sich, ohne die Platte zu berühren.

Echte Fotos (kissqy): [leg-01](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-01-studio.webp)

<a id="L2"></a>

## L2. Hüfthalter an Servo 22

![L2](img/L2.webp)

1. Drücke ein Kugellager 16×22×4 auf den runden Absatz von `hip_l`.
2. Servo 22 auf 2048: Setze `hip_l` wie gezeichnet auf das Horn. Die zweite runde Fläche zeigt zur Vorderseite der Ente.
3. Vier Schrauben, über Kreuz. Das Lager sitzt am Ende im Ring der Platte.

✓ **Prüfen:** Der Halter liegt flach auf dem Horn und schwingt frei.

⚠ **Hinweis:** Die Datei heißt für beide Beine `hip_l`: Es ist dasselbe Teil, kein linkes.

Echte Fotos (kissqy): [leg-02](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-02-studio.webp) · [leg-03](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-03-studio.webp)

<a id="L3"></a>

## L3. Unterschenkel an Servo 23

![L3](img/L3.webp)

1. Drücke ein Kugellager 16×22×4 auf den runden Absatz von `leg`.
2. Servo 23 auf 2048: Halte den Unterschenkel **gerade nach unten**.
3. Die vier Löcher bilden ein X, kein +. Das Horn hat 8 Löcher, sie passen also, **ohne das Horn zu bewegen**. Vier Schrauben.

✓ **Prüfen:** Bei 2048 ist das Knie gerade.

⚠ **Hinweis:** Passen die Löcher nicht, hör auf. Drehe nicht das Horn oder das Servo, damit es passt.

Echte Fotos (kissqy): [leg-04](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-04-studio.webp) · [leg-05](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-05-studio.webp)

<a id="L4"></a>

## L4. Servo 24 an den Unterschenkel

![L4](img/L4.webp)

1. Servo **24** kommt an die **Innenseite** des Unterschenkels, das Horn zeigt **nach außen**, vom Unterschenkel weg.
2. Seine hintere Mitte liegt auf dem runden Zapfen unten am Unterschenkel.
3. Zwei Schrauben durch den Unterschenkel in das Servo.

✓ **Prüfen:** Beide Buchsen von Servo 24 sind noch erreichbar.

Echte Fotos (kissqy): [leg-06](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-06-studio.webp)

<a id="L5"></a>

## L5. Der Fuß

![L5](img/L5.webp)

1. Drücke das kleine Kugellager 10×15×3 von innen in die **innere** Wand von `ankle_left`.
2. Setze `ankle_left` in `foot_left`. Eine Schraube M2×6 von oben.
3. Ziehe die weiche `sole_left` über die Unterseite.

⚠ **Hinweis:** Unser `ankle_left` ist ein einziges U-förmiges Teil. Bei kissqy sind es zwei Teile, deshalb sehen die Fotos anders aus.

Echte Fotos (kissqy): [leg-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-07-studio.webp) · [leg-08](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-08-studio.webp) · [leg-09](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-09-studio.webp)

<a id="L6"></a>

## L6. Fuß an Servo 24

![L6](img/L6.webp)

1. Führe den Fuß von unten heran. Der Zapfen des Unterschenkels geht in das kleine Lager, das Horn hinter die Wand mit vier Löchern.
2. Servo 24 auf 2048: Halte die Sohle waagerecht.
3. Vier Schrauben von außen.

✓ **Prüfen:** Der Fuß kippt frei nach vorn und hinten, und bei 2048 ist die Sohle waagerecht.

Echte Fotos (kissqy): [leg-10](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-10-studio.webp) · [leg-11](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-11-studio.webp) · [leg-12](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-12-studio.webp)

<a id="L7"></a>

## L7. Kabel 22 → 23 → 24

![L7](img/L7.webp)

1. Ein Kabel von der **unteren** Buchse von 22 zur **vorderen** Buchse von 23.
2. Ein Kabel von der **hinteren** Buchse von 23 zur **hinteren** Buchse von 24.
3. Lass die **obere** Buchse von 22 für Schritt T10 frei. Die andere Buchse von 24 bleibt leer: Dort endet die Kette.

✓ **Prüfen:** Beuge Knie und Knöchel in beide Richtungen bis zum Anschlag. Kein Kabel spannt oder wird eingeklemmt.

Echte Fotos (kissqy): [leg-13](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-13-studio.webp)

<a id="T"></a>

# Rumpf und Hüften

Stecke die Servokabel ein, bevor Teile sie verdecken. Die Beine kommen am Ende dieses Kapitels dran.

<a id="T1"></a>

## T1. Servos 10 und 20 auf die Rumpfplatte

![T1](img/T1.webp)

1. Setze Servo **10** in die rechte Öffnung von `trunk_base` und Servo **20** in die linke, **Hörner nach UNTEN** durch die Löcher. Kleine Stifte legen die Vorderkanten fest.
2. Je eine Schraube M2×4 von unten in das **äußere** hintere Loch jedes Servos.
3. Lass die beiden **inneren** hinteren Löcher leer: Schritt T3 braucht sie.

✓ **Prüfen:** Rechts ist aus Sicht der Ente gemeint. Die Servos stehen über der Platte, die Hörner darunter.

Echte Fotos (kissqy): [torso-01](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-01-studio.webp)

<a id="T2"></a>

## T2. Beinkabel durch den Schlitz

![T2](img/T2.webp)

1. Stecke ein Kabel in die **innere** Buchse von Servo 10 und eines in die innere Buchse von Servo 20.
2. Führe beide durch den Schlitz in der Platte nach unten. Beschrifte sie mit **11** und **21**.

✓ **Prüfen:** Beide Kabel hängen unter der Platte und berühren die Hörner nicht.

Echte Fotos (kissqy): [torso-02](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-02-studio.webp) · [torso-03](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-03-studio.webp)

<a id="T3"></a>

## T3. Akkuhalter

![T3](img/T3.webp)

1. Führe `power_support` von hinten heran. Die unteren Laschen kommen unter die Platte, die oberen über die Servos.
2. Zwei Schrauben M2×6 von unten durch Platte und Lasche.
3. Zwei Schrauben M2×5 von oben in die Servos.

✓ **Prüfen:** Der Halter steht gerade, und die Beinkabel sind nicht unter den Laschen eingeklemmt.

Echte Fotos (kissqy): [torso-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-07-studio.webp)

<a id="T4"></a>

## T4. HUB und seine Kabel

![T4](img/T4.webp)

1. Unser HUB-Bausatz hat nur drei Buchsen bestückt. Löte zuerst eine vierte 3-polige Buchse vom selben Typ in den freien Platz `CN7`.
2. Lege den HUB quer über die Servos 10 und 20.
3. Je ein Kabel vom HUB zu den **äußeren** Buchsen von 10 und 20.
4. Ein drittes Kabel geht nach oben zum Hals. Beschrifte es mit **30**.
5. Ein viertes Kabel hängt vor dem Halter nach unten, für die IMU. Beschrifte es mit **200**.

✓ **Prüfen:** Miss den HUB, bevor du etwas schließt: kein Kurzschluss zwischen V und G, und alle vier Buchsen mit derselben Pin-Reihenfolge wie an den Servos.

⚠ **Hinweis:** Der HUB im Bild ist nur ein Platzhalter. kissqy schraubt seinen HUB an einen eigenen Halter; wie unser HUB-Bausatz hier befestigt wird, ist **UNVERIFIED**. Die Lötseite darf kein Metall berühren. Ob `CN7` am Bus angeschlossen ist, ist ebenfalls **UNVERIFIED**: Miss ihn wie die anderen Buchsen. Ohne Löten kann die IMU stattdessen an die zweite Bus-Buchse des HAT, mit einem langen gekreuzten Kabel durch den Hals.

Echte Fotos (kissqy): [torso-04](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-04-studio.webp) · [torso-05](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-05-studio.webp)

<a id="T5"></a>

## T5. Lagesensor (IMU)

![T5](img/T5.webp)

1. Stecke das Kabel mit der Aufschrift **200** in die Buchse der IMU2DXL-Platine.
2. Befestige die Platine flach vorn am Akkuhalter, direkt unter der Rumpfplatte, Buchse nach **oben**. Sie darf sich überhaupt nicht bewegen.
3. Lege das überschüssige Kabel seitlich am Halter entlang, weg vom Weg des Akkus.

✓ **Prüfen:** Die Platine sitzt fest und gerade. Notiere, wohin ihre Pfeile zeigen: Die Software braucht das.

⚠ **Hinweis:** Die Platine antwortet am Servobus als Nummer **200** (Prüfung auf dem Tisch, 2026-12-29). Sie ist kein Servo: Gib ihr nie eine Servonummer. Der Halter hat vier kleine Löcher im Abstand 21.2 × 25.7 mm, gemacht für kissqys Platine; ob die IMU2DXL passt, ist **UNVERIFIED**. Wenn nicht, nimm dünnes doppelseitiges Schaumklebeband. Anders montiert als bei kissqy braucht sie eine neue Kalibrierung.

Echte Fotos (kissqy): [torso-06](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-06-studio.webp) · [torso-08](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-08-studio.webp)

<a id="T6"></a>

## T6. Kontaktplatine für den Akku

![T6](img/T6.webp)

1. Setze die Bananenplatine in den Schlitz oben am Halter, die beiden goldenen Stifte zeigen in das Akkufach.
2. Sichere sie mit `banana_pcb_locker` und zwei Schrauben M2×5.
3. Führe die rote und die schwarze Ader zum HUB: + an V, − an G. Sicherung und Schalter kommen in dieses Adernpaar.

✓ **Prüfen:** Nachmessen: + kommt an V an, − an G, und beide sind nicht miteinander verbunden.

⚠ **Hinweis:** Richte dich nach dem Aufdruck und dem Messgerät, nicht nach den Farben. Der Akku bleibt draußen.

Echte Fotos (kissqy): [torso-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-07-studio.webp) · [torso-11](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-11-studio.webp) · [banana-battery-rear-white](https://kissqy.github.io/Microduck-kissqy/assets/boards/banana-battery-rear-white.jpg)

<a id="T7"></a>

## T7. Rumpfschalen

![T7](img/T7.webp)

1. Schließe zuerst `left_shell`, dann `right_shell`. Das Halskabel kommt oben heraus.
2. Je eine M2×5 von oben durch jede Schale in die Rückseite der Servos 10 und 20.
3. Eine M2×6 hinten verbindet die beiden Schalen.

✓ **Prüfen:** Beide goldenen Stifte ragen in das Fach, ohne eine Schale zu berühren. Kein Kabel ist eingeklemmt. Der Weg für den Akku ist frei.

Echte Fotos (kissqy): [torso-12](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-12-studio.webp) · [torso-13](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-13-studio.webp)

<a id="T8"></a>

## T8. Hüfthalter unten

![T8](img/T8.webp)

1. Drücke ein Kugellager 16×22×4 auf den runden Absatz jedes `yaw2roll`.
2. Servos 10 und 20 auf 2048: Setze die Halter auf die Hörner, offene Seite nach **vorn**. Führe die Kabel 11 und 21 an den Haltern vorbei.
3. Je vier Schrauben von unten.

✓ **Prüfen:** Beide Halter drehen sich frei.

⚠ **Hinweis:** Mach das vor den Servos 11 und 21: Sie verdecken diese Schrauben.

Echte Fotos (kissqy): [torso-14](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-14-studio.webp) · [torso-15](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-15-studio.webp)

<a id="T9"></a>

## T9. Servos 11 und 21

![T9](img/T9.webp)

1. Schiebe Servo **11** in den rechten Halter und **21** in den linken, **Hörner nach vorn**, Enden nach unten.
2. Je zwei Schrauben M2×4 von **hinten**.
3. Frontplatte `bearing_roll`: zwei M2×5 oben in den Halter, zwei unten in das Servo. Drücke dann das Kugellager 16×22×4 auf ihren Ring.
4. Stecke die wartenden Kabel in die **äußeren** Buchsen von 11 und 21.

✓ **Prüfen:** Beide Hüften schwingen seitlich, ohne am Kabel zu ziehen.

Echte Fotos (kissqy): [torso-16](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-16-studio.webp) · [torso-17](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-17-studio.webp) · [torso-18](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-18-studio.webp) · [torso-19](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-19-studio.webp)

<a id="T10"></a>

## T10. Beine einhängen

![T10](img/T10.webp)

1. Servos 11, 12, 21 und 22 auf 2048: Halte jedes Bein gerade nach unten.
2. Setze `hip_l` auf das Horn von 11 (rechtes Bein) oder 21 (linkes Bein). Je vier Schrauben von **vorn**.
3. Ein Kabel von der **inneren** Buchse von 11 oben über das Bein zur **oberen** Buchse von 12. Ebenso von 21 zu 22.

✓ **Prüfen:** Schwenke jedes Bein nach außen, innen, vorn und hinten. Das Kabel spannt nie.

Echte Fotos (kissqy): [leg-14](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-14-studio.webp) · [leg-15](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-15-studio.webp)

<a id="T11"></a>

## T11. Oberschenkeldeckel

![T11](img/T11.webp)

1. Prüfe zuerst alle Beinkabel: Die Deckel verschließen die Buchsen von 12 und 22.
2. Setze `right_upper_leg` und `left_upper_leg` von außen auf.
3. Je eine Schraube in die hintere Mitte der Servos 12, 13, 22 und 23.

✓ **Prüfen:** Beuge Hüften und Knie noch einmal bis zum Anschlag.

⚠ **Hinweis:** Diese Schraubengröße ist **UNVERIFIED**. Das Loch ist nur etwa 4.1 mm tief, und M2.5×6 scheint 0.4 mm zu lang zu sein. kryakva nimmt am eigenen Deckel M2.3×4. Nicht mit Gewalt eindrehen.

Echte Fotos (kissqy): [leg-16](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-16-studio.webp)

<a id="H"></a>

# Hals und Kopf

Hals und Kopf entstehen auf der Werkbank und kommen als Ganzes auf den Rumpf.

<a id="H1"></a>

## H1. Hals: Servos 30 und 31

![H1](img/H1.webp)

1. Servo **30** unten mit dem Ende nach oben, Servo **31** darüber mit dem Ende nach unten, beide Hörner nach **links**.
2. Auf jede Seite eine `neck`-Platte mit je vier Schrauben M2×5.
3. Ein kurzes Kabel zwischen 30 und 31.

✓ **Prüfen:** Beide Servos behalten ihre hintere Scheibe. Beide Hörner und beide Scheiben drehen sich frei.

<a id="H2"></a>

## H2. Halsgabel an Servo 32

![H2](img/H2.webp)

1. Servo **32**: Horn nach **unten**, Ende zur rechten Seite der Ente.
2. Setze das Kugellager 16×22×4 und `neck_pitch` von unten auf. Servo 32 auf 2048: Die Gabel öffnet sich nach unten, ein Arm links und einer rechts.
3. Vier Schrauben von unten, zwischen den Armen.

✓ **Prüfen:** Die Gabel dreht sich frei.

⚠ **Hinweis:** Beim Originalroboter hält eine zusätzliche Platte an Servo 32 dieses Lager (`yaw_bearing_surface`). In unserem Drucksatz fehlt sie; was das Lager hält, ist also **UNVERIFIED**. Mach diesen Schritt, bevor der Hals hineinkommt: Er verdeckt die Schrauben.

<a id="H3"></a>

## H3. Kopfhalter an Servo 33

![H3](img/H3.webp)

1. Servo **33**: Horn nach **vorn**, Ende zur rechten Seite der Ente.
2. Schiebe das erste Kugellager 16×22×4 über die Hornseite, dann `yaw_roll_motion` auf das Horn. Servo 33 auf 2048: Der Halter ist waagerecht.
3. Vier Schrauben von vorn. Drücke dann das zweite Lager auf den vorderen Zapfen.

✓ **Prüfen:** Der Halter dreht sich frei in beiden Lagern.

⚠ **Hinweis:** Mach das, bevor Servo 32 hineinkommt: Es verdeckt diese Schrauben.

<a id="H4"></a>

## H4. Servo 32 in den Kopfhalter

![H4](img/H4.webp)

1. Schiebe Servo **32** mit seiner Gabel von unten in `yaw_roll_motion`.
2. Vier Schrauben von oben.
3. Ein Kabel zwischen 32 und 33.

✓ **Prüfen:** Drehe 32 und 33 von Hand. Das Kabel lässt für beide genug Spiel.

<a id="H5"></a>

## H5. Hals in die Gabel

![H5](img/H5.webp)

1. Schiebe das obere Ende des Halses zwischen die Arme von `neck_pitch`. Servo 31 auf 2048: Hals und Gabel bilden eine Linie.
2. Vier Schrauben von links in das Horn von 31, vier von rechts in seine hintere Scheibe.
3. Ein Kabel zwischen 31 und 32.

✓ **Prüfen:** Nicke und drehe den Kopfhalter. Das Kabel darf nicht in der Gabel hängen bleiben.

<a id="H6"></a>

## H6. In die untere Kopfschale

![H6](img/H6.webp)

1. Drücke das Kugellager 10×15×3 in die aus Sicht der Ente **rechte** Seitenwand von `bottom_head_shell`.
2. Senke den Hals durch die Öffnung. Das vordere und das hintere Lager für die Neigung fallen in ihre halbrunden Sitze.
3. Setze Servo **34** links in seine Aufnahme, Horn nach **links**.
4. Ein Kabel zwischen 33 und 34.

✓ **Prüfen:** Beide Neigungslager sitzen ganz unten. Der Kopf neigt sich frei zur Seite.

Echte Fotos (kissqy): [head-lower-shell](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/head-lower-shell-studio.webp) · [beak-bearing](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/beak-bearing-studio.webp)

<a id="H7"></a>

## H7. Servohalter

![H7](img/H7.webp)

1. Lege `motor_support` über die Servos 33 und 34 und die Lager.
2. Vier Schrauben M2.5×6 von oben.

✓ **Prüfen:** Servo 34 kann sich nicht bewegen, und der Kopf neigt sich weiter frei. Klemmt er, löse die Schrauben und setze die Lager neu ein.

<a id="H8"></a>

## H8. Schnabel

![H8](img/H8.webp)

1. Klebe die weiche `jaw_soft` mit doppelseitigem Klebeband auf `jaw`.
2. Führe den Schnabel von unten heran. Sein Stift geht rechts in das kleine Lager, seine vier Löcher kommen links auf das Horn von 34.
3. Servo 34 auf 2048: Der Schnabel ist geschlossen. Vier Schrauben M2×6 von links.

✓ **Prüfen:** Der Schnabel öffnet und schließt, ohne zu reiben.

Echte Fotos (kissqy): [beak-installed](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/beak-installed-studio.webp)

<a id="H9"></a>

## H9. Gesicht: Auge, Sensoren, Computer

![H9](img/H9.webp)

1. Klebe das Augenteil `noenoeil` in `face_part`.
2. Zuerst den ToF-Abstandssensor, dann die Kamera.
3. Stecke das Flachbandkabel der Kamera in den ZERO 3W. Schraube den ZERO danach mit vier M2.5×6 fest.
4. Stecke den HAT auf die Stifte des ZERO. Schließe die vier ToF-Adern am HAT an.

✓ **Prüfen:** Das Flachbandkabel sitzt gerade und ist verriegelt, und kein Metall berührt die Rückseite des ZERO.

⚠ **Hinweis:** Vergleiche die Steckerbelegung mit dem Aufdruck auf deinem HAT und Sensor. Bei einfachen vieradrigen Kabeln sind die Farben nicht genormt.

Echte Fotos (kissqy): [01-tof-mount](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/01-tof-mount.jpg) · [02-camera-ribbon](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/02-camera-ribbon.jpg) · [03-zero-clearance](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/03-zero-clearance.jpg)

<a id="H10"></a>

## H10. Gesicht und Lautsprecher in den Kopf

![H10](img/H10.webp)

1. Setze das fertige Gesicht vorn in die untere Schale. Nicht anschrauben: Die beiden Kopfschalen klemmen es fest.
2. Befestige den Lautsprecher flach hinter dem Servohalter, über Servo 33, und stecke ihn am HAT ein.
3. **Gekreuztes Kabel** von der freien Buchse von 34 zum HAT.

✓ **Prüfen:** Miss das gekreuzte Kabel noch einmal: Akkuspannung darf nur am mittleren Pin anliegen.

⚠ **Hinweis:** Die schwarze Lautsprecherader ist **nicht** Masse. Verbinde sie nie mit G.

Echte Fotos (kissqy): [04-hat-wiring](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/04-hat-wiring.jpg) · [05-head-overview](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/05-head-overview.jpg)

<a id="H11"></a>

## H11. Kopf auf den Rumpf

![H11](img/H11.webp)

1. Senke den Hals zwischen die beiden Ohren der Rumpfschalen. Servo 30 auf 2048: Der Hals steht wie gezeichnet.
2. Vier Schrauben von links in das Horn von 30, vier von rechts in seine hintere Scheibe.
3. Stecke das wartende HUB-Kabel in die freie Buchse von 30.

✓ **Prüfen:** Bewege Hals und Kopf über den ganzen Bereich. Das Kabel spannt nicht. Lass an jedem Gelenk eine lockere Schlaufe.

Echte Fotos (kissqy): [05-head-neck](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/05-head-neck.jpg)

<a id="H12"></a>

## H12. Kopf schließen

![H12](img/H12.webp)

1. Klebe `soft_mouth_top` mit doppelseitigem Klebeband unter die Vorderkante.
2. Setze `top_head_shell` auf. Sie klemmt das Gesicht fest.
3. Drei Schrauben M2.5×6 von unten.

✓ **Prüfen:** Kein Kabel ist eingeklemmt. Schnabel, Nicken, Drehen und Neigen gehen weiterhin leicht.

<a id="H13"></a>

## H13. Akku und erstes Einschalten

![H13](img/H13.webp)

1. Setze die Ente auf einen **Ständer**, die Füße in der Luft. Schalter aus.
2. Miss den Akku: nie über **8.4 V**.
3. Schiebe den NP-F550 von unten hinein, bis beide goldenen Stifte in seinen Kontakten sitzen.
4. Schalte ein und **teste zuerst den Not-Aus**. Erst danach kalibrieren und bewegen.

✓ **Prüfen:** Nichts wird warm, und Studio zeigt alle 15 Servos.

⚠ **Hinweis:** Geruch, Hitze oder ein klemmendes Servo: sofort ausschalten und den Akku herausnehmen.

Echte Fotos (kissqy): [banana-battery-front-white](https://kissqy.github.io/Microduck-kissqy/assets/boards/banana-battery-front-white.jpg)

# Andere fertige Anleitungen

| Anleitung | Was es ist | Achte auf den Unterschied |
|---|---|---|
| [kissqy/Microduck-kissqy](https://github.com/kissqy/Microduck-kissqy) | Die besten Fotos eines echten HD-1910-Aufbaus | Eigene Druckteile, einige weichen von unseren ab |
| [axsystemshq/kryakva](https://github.com/axsystemshq/kryakva) | Interaktive 3D-Anleitung für HD-1910, Englisch und Russisch | Neu gestaltete Teile: Ihre Schraubenlängen gelten nicht für unsere |
| [lsk0522/microduck](https://github.com/lsk0522/microduck) | PDF auf Koreanisch, 35 Seiten, mit Schraubentabelle | Für die Originalteile mit XL330 |
| [fanhao375/microduck-replica-cad](https://github.com/fanhao375/microduck-replica-cad) | Quelle unserer Druckteile, mit Handbuch von 21 Seiten | Zeigt Teileansichten, keine Schritte |


# Quellen und Lizenz

**CC BY-NC-SA 4.0**: Teilen und Anpassen ist mit Namensnennung und unter derselben Lizenz erlaubt, **keine kommerzielle Nutzung**. Die vollständige Quellenliste steht in [LICENSE.md](LICENSE.md). Inoffiziell: keine Verbindung zu Pollen Robotics oder Feetech.
