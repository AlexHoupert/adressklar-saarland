# Die landesweite Straßenliste

Stand: 11. Dezember 2026

Dieses Dokument beschreibt, wie aus zwei offenen Datenpaketen des LVGL und den veröffentlichten Straßenverzeichnissen von Gemeinden eine Liste aller Straßen des Saarlandes entsteht: welche Quellen sie verwendet, nach welchen Regeln sie Art und Ortsteil einer Straße bestimmt, wie sie aktuell gehalten wird und wo ihre Grenzen liegen. Die Begriffe stehen in [02 – Begriffe und Gebietsgliederungen](02-begriffe-und-gliederungen.md), die Bewertung von Quellen in [04 – Richtigkeit und Entscheidungsregeln](04-richtigkeit-und-entscheidungsregeln.md).

> **Beleglage.** Alle Zahlen stammen aus einer eigenen Auswertung vom 11. Dezember 2026. Ausgewertet wurden die Hauskoordinaten mit Auslese vom 20. September 2026, das Basis-DLM mit letzter Objektänderung vom 22. Juli 2026 die Homburger Satzung über die Gemeindebezirke vom 22. Mai 2023, das Straßenverzeichnis der Landeshauptstadt Saarbrücken mit Stand Oktober 2026 und das Straßen- und Wahlbezirksverzeichnis der Stadt St. Ingbert vom 31. Mai 2024. Die Zahlen beschreiben diesen Stand und ändern sich mit jeder Lieferung.

## Das Wichtigste in Kürze

- Die Liste führt **15.392 Straßen in allen 52 Gemeinden**, davon 14.632 Adressstraßen mit zusammen 334.910 Häusern.
- Sie entsteht vollständig aus öffentlichen Quellen und lässt sich ohne Handarbeit neu berechnen, sobald das LVGL eine neue Lieferung bereitstellt.
- Die Daten des LVGL belegen, was das Kataster führt. Ob die Gemeinde eine Straße so benannt und einem Ortsteil so zugeordnet hat, belegen sie nicht. Die Liste kennzeichnet deshalb je Merkmal, worauf der Wert beruht.
- Für drei Städte liegt die Bestätigung vor: Saarbrücken, Homburg und St. Ingbert haben veröffentlicht, welche Straße zu welchem Stadtteil gehört. 2.746 Straßen sind damit „gesichert“.
- 281 Straßen liegen mit ihren Häusern in mehreren Gemeindeteilen oder Ortsteilen. Für sie nennt die Liste die Hausnummernbereiche je Gebiet und für jedes Haus Gemeindeteil und Ortsteil.
- Der Verlauf liegt für 15.029 Straßen als Geometrie vor.

## Zwei Quellen und ein gemeinsamer Schlüssel

| Quelle | Liefert | Liefert nicht |
|---|---|---|
| **Hauskoordinaten** | Je Haus: Gemeinde, Gemeindeteil, Straßenschlüssel, Straßenname, Hausnummer, Postleitzahl, Lage. Straßen ohne Haus als Eintrag ohne Hausnummer. | Den Verlauf der Straße, ihre Widmung, Wege und Plätze ohne Eintrag |
| **Basis-DLM** | Je Straßenabschnitt, Weg oder Platz: Geometrie, Name, Straßenschlüssel, Widmung, Streckennummer; dazu die Flächen benannter Ortslagen | Hausnummern, Ortsteile |

Beide Quellen führen denselben Schlüssel: acht Stellen für die Gemeinde und fünf Stellen für die Straße. Über ihn lassen sich Häuser und Straßenverlauf verbinden, ohne Namen zu vergleichen. Von den 15.392 Straßenschlüsseln stehen 14.936 in beiden Quellen, 363 nur in den Hauskoordinaten und 93 nur im Basis-DLM.

Dazu kommt, wo es sie gibt, eine dritte Quelle: das Straßenverzeichnis, das eine Gemeinde selbst veröffentlicht hat. Bisher sind es drei: die Anlage zur Homburger Satzung über die Gemeindebezirke mit 563 Straßen, das Straßenverzeichnis der Landeshauptstadt Saarbrücken mit 1.736 Straßen und das Straßen- und Wahlbezirksverzeichnis der Stadt St. Ingbert mit 465 Straßen. Homburg und St. Ingbert nennen keinen Straßenschlüssel und werden über den Namen verbunden. Das Saarbrücker Verzeichnis führt die Straßenschlüssel des Katasters und wird über Schlüssel und Name verbunden. Dort ist das nötig, weil die Stadt 166 Namen für 454 Straßen vergeben hat.

Die Beschreibung der Quellen steht im [Quellenkatalog](03-quellenkatalog.md#quellen-des-landes-und-des-bundes).

## Was eine Zeile ist

Eine Zeile ist ein Straßenschlüssel des Katasters in einer Gemeinde. Daraus folgt:

- **Gleichnamige Straßen bleiben getrennt.** Führt das Kataster in einer Gemeinde zwei Straßen desselben Namens unter zwei Schlüsseln, sind es zwei Zeilen. Das betrifft 502 Straßen.
- **Eine Straße durch mehrere Ortsteile ist eine Zeile.** Die Aufteilung steht in einer eigenen Tabelle je Gebiet.
- **Eine Straße in zwei Gemeinden sind zwei Zeilen.** Der Schlüssel gilt nur innerhalb der Gemeinde.

Die Sulzbacher Pilotliste führt dagegen eine Zeile je Ortsteil und Straße. Beide Formen lassen sich ineinander überführen.

## Die Art eines Eintrags

Die Art folgt einer festen Regel aus beiden Quellen:

| Art | Regel | Anzahl |
|---|---|---|
| **Adressstraße** | Mindestens ein Haus mit Hausnummer | 14.632 |
| **Straße ohne Hausnummer** | Kein Haus; im Basis-DLM als Straße geführt oder nur als Eintrag ohne Hausnummer in den Hauskoordinaten | 586 |
| **Weg** | Kein Haus; im Basis-DLM nur als Fahrweg, Fußweg oder Pfad geführt | 111 |
| **Platz** | Kein Haus; im Basis-DLM nur als Platz geführt | 62 |
| **Sonstiger Eintrag** | Straßenschlüssel, zu dem keine Quelle einen Namen führt | 1 |

Die Regel entscheidet nach dem, was an der Straße liegt, und nicht nach dem Namen. Eine Straße namens „…weg“ mit Häusern ist eine Adressstraße. Ein benannter Platz ohne Haus ist ein Platz. Die Einordnung ist unsere eigene und trägt den Status „betrieblich festgelegt“.

**Widmung und Streckennummer sind eigene Merkmale.** Das Basis-DLM nennt je Abschnitt die Widmung. Eine Ortsdurchfahrt mit Häusern bleibt eine Adressstraße und trägt zusätzlich die Widmung und die Nummer, etwa Bundesstraße und B 41. So tragen 975 Straßen ganz oder abschnittsweise die Widmung einer Bundes- oder Landstraße.

**Streckennummern stehen in einer eigenen Tabelle.** Das Basis-DLM führt 213 verschiedene Nummern: 6 Autobahnen, 11 Bundesstraßen und 196 Landstraßen. Die Tabelle nennt je Nummer und Gemeinde die Länge und die Straßen, über die die Strecke führt. Autobahnen haben keinen Straßenschlüssel und erscheinen nur dort. Für 18 kurze Abschnitte trägt die Nummer im Basis-DLM den Zusatz L oder R, etwa bei getrennten Fahrbahnen; die Tabelle führt diese Bezeichnungen unverändert, sodass sie 231 Bezeichnungen zählt.

Im Saarland gibt es keine Kreisstraßen. Was das Basis-DLM in seiner bundesweiten Systematik als Landesstraße und als Kreisstraße führt, sind die Landstraßen I. und II. Ordnung.

## Der Ortsteil in der Liste

[Dokument 02](02-begriffe-und-gliederungen.md#was-ortsteil-alles-bedeuten-kann) nennt elf Bedeutungen von „Ortsteil“. Die Liste führt drei davon je Haus, die übrigen nicht:

| Ebene | In der Liste | Grundlage |
|---|---|---|
| Gemeindeteil im Kataster | Ja, je Haus | Gemeindeteilschlüssel der Hauskoordinaten |
| Stadtteil oder Ortsteil der kommunalen Adressführung | Ja, in Saarbrücken, Homburg und St. Ingbert nach dem Verzeichnis der Stadt, sonst als Ableitung | Das veröffentlichte Straßenverzeichnis der Gemeinde; sonst zum Gemeindeteil des Katasters der kanonische Ortsteil aus dem Ortsteilregister; die benannte Ortslage des Basis-DLM, wo ein Gemeindeteil mehrere Ortsteile umfasst; für einzelne Straßen eine geprüfte kommunale Zuordnung je Hausnummernbereich |
| Postleitzahl mit Postort | Ja, je Haus | Hauskoordinaten |
| Gemeindebezirk, Stadtbezirk | Nur in Homburg, dort gleich dem Stadtteil | Für die übrigen Gemeinden liegt uns keine Abgrenzung je Straße oder Hausnummer vor |
| Stadtviertel, Distrikt, Wohnplatz | Nein | Keine landesweite Quelle. Das Saarbrücker Verzeichnis nennt den Distrikt je Hausnummernbereich; er ist nicht übernommen. |
| Gemarkung | Nein | Über die Flurstücke der offenen ALKIS-Daten ableitbar; nicht ausgewertet |
| Postalischer Ortsteil | Nein | Nur im Bundesprodukt HK-DE |
| Wahlbezirk | Nein | Je Gemeinde als PDF |
| Statistischer Bezirk, Zuständigkeitsbezirk | Nein | Keine landesweite Quelle |
| Historische Ortslage | Nein, nur als Suchname im Ortsteilregister | Ortsteilregister |

Der kommunale Ortsteil ist ohne Verzeichnis der Gemeinde eine Ableitung und trägt den Status „plausibel“. Für 2.738 Straßen ist er „amtlich bestätigt“: 1.723 in Saarbrücken, 553 in Homburg und 462 in St. Ingbert. Für 307 Straßen im Land ist er „offen“:

| Grund | Straßen |
|---|---|
| Die Häuser liegen in mehreren Gemeindeteilen oder Ortsteilen; welchem die Gemeinde die Straße zuordnet, ist nicht belegt | 226 |
| Das Kataster nennt keinen Gemeindeteil, weil an der Straße kein Haus und kein Eintrag der Hauskoordinaten liegt | 76 |
| Der Gemeindeteil umfasst mehrere Ortsteile, und die Straße liegt außerhalb der benannten Ortslagen | 4 |
| Auch die Ortslage umfasst mehrere Ortsteile | 1 |

### Ortsteile ohne eigenen Gemeindeteil

Das Kataster führt zehn Ortsteile nicht als eigenen Gemeindeteil. In Homburg sind es Beeden, Bruchhof-Sanddorf, Erbach, Reiskirchen und Schwarzenbach; ihre Häuser tragen im Kataster den Gemeindeteil Homburg. In Perl sind es Keßlingen, Münzingen, Oberleuken, Tettingen-Butzdorf und Wochern; das Kataster fasst sie in zwei Gemeindeteilen zusammen. Wer den Gemeindeteil einfach als Ortsteil liest, ordnet dort ganze Ortsteile falsch zu.

In Homburg entscheidet die Satzung. Ihre Anlage ordnet jede Straße einem Stadtteil zu und teilt drei nach Hausnummern: Bexbacher Straße, Jägerhausstraße und Kaiserslauterer Straße. So verteilen sich 12.652 der 12.656 Homburger Häuser auf die zehn Stadtteile, darunter 3.155 in Erbach und 483 in Reiskirchen, die Kataster und Basis-DLM nur gemeinsam führen. Für 55 Häuser in Straßen, die das Verzeichnis nicht nennt, gilt die Regel für die übrigen Gemeinden.

In Perl entscheidet die benannte Ortslage des Basis-DLM, in der das Haus steht. Das ist die schwächere Grundlage: In Homburg hätte sie rund 590 Häuser einem anderen Stadtteil zugeordnet als die Satzung. Häuser außerhalb der Ortslagen bleiben ohne Ortsteil. Landesweit haben 51 Häuser keinen Ortsteil; bei 41 davon nennt schon das Kataster keinen Gemeindeteil.

### Saarbrücken und St. Ingbert

In beiden Städten führt das Kataster jeden Stadtteil als eigenen Gemeindeteil. Die Verzeichnisse der Städte bestätigen die Ableitung daraus fast überall: 145 Häuser in 22 Straßen gehören nach dem Verzeichnis zu einem anderen Stadtteil als nach dem Gemeindeteil des Katasters, die meisten davon in Saarbrücken. Sechs Häuser ohne Gemeindeteil erhalten erst durch das Verzeichnis einen Ortsteil.

Das Saarbrücker Verzeichnis nennt je Straße die Hausnummernbereiche beider Straßenseiten mit Stadtteil und Distrikt. 32 Straßen teilt es auf zwei oder drei Stadtteile auf, etwa Am Zoo (ungerade Nummern Eschberg, gerade St. Johann) oder die Breslauer Straße (Eschberg, Schafbrücke und St. Johann). Das St. Ingberter Verzeichnis teilt zwei Straßen: Geistkircher Hof und Parallelstraße. Ein Haus, das in keinem genannten Bereich liegt, behält den Ortsteil aus dem Gemeindeteil des Katasters.

### Straßen durch mehrere Gebiete

281 Straßen mit zusammen 14.501 Häusern liegen in mehr als einem Gemeindeteil oder Ortsteil; bei 255 davon sind es nach der Zuordnung der Liste mehrere Ortsteile. Die Liste beschreibt, wie sich die Häuser verteilen:

| Aufteilung | Bedeutung | Straßen |
|---|---|---|
| Einzelne Häuser im Nachbar-Gemeindeteil | Im kleineren Gebiet stehen höchstens zwei Häuser der Straße | 152 |
| Nach Hausnummer geteilt | Die Nummernbereiche der Gebiete überschneiden sich nicht | 78 |
| Verzahnt | Die Nummernbereiche überschneiden sich | 43 |
| Nach Straßenseite geteilt | Gerade Nummern im einen, ungerade im anderen Gebiet | 8 |

Bei 268 dieser Straßen liegen die Häuser der Gebiete nah beieinander. Bei 7 liegt eine Lücke dazwischen, bei 6 liegen sie weit auseinander: ein Straßenschlüssel für getrennte Lagen.

Für jede dieser Straßen stehen je Gebiet die Zahl der Häuser und der Hausnummernbereich je Straßenseite, dazu jedes Haus mit Gemeindeteil und Ortsteil. Der Bereich nennt die niedrigste und die höchste Nummer; er sagt nicht, dass jede Nummer dazwischen existiert.

Außerhalb von Saarbrücken, Homburg, St. Ingbert und neun geprüften Straßen in Sulzbach zeigt die Aufteilung die Sicht des Katasters. Die Gemeinde kann dieselbe Straße als Ganzes einem Stadtteil zuordnen (siehe [06 – Fallbeispiele](06-fallbeispiele.md), Muster 1 und 2). Welche Zuordnung die Gemeinde trifft, zeigt erst ihr eigenes Verzeichnis.

## Der Verlauf

Für 15.029 Straßen liegt der Verlauf als Geometrie vor, zusammen rund 5.800 Kilometer. Die Liste übernimmt jeden Abschnitt, Weg und Platz des Basis-DLM, der einen Straßenschlüssel trägt, und zusätzlich Straßenabschnitte ohne Schlüssel, die einen Namen oder eine Streckennummer führen. Die Koordinaten stehen in ETRS89 / UTM Zone 32N.

Ohne Verlauf bleiben die 363 Straßen, die nur die Hauskoordinaten führen. Bei 168 davon stehen Häuser; ihre Lage ergibt sich aus den Hauspunkten.

## Status und Stand

Je Merkmal nennt die Liste Wert, Status, Quelle, Datenstand und Grundlage. Aus den Daten des LVGL allein ergibt sich:

| Merkmal | Status | Grund |
|---|---|---|
| Existenz | plausibel | Das Kataster führt die Straße. Eine Bestätigung der Gemeinde liegt nicht vor. |
| Schreibweise | plausibel | Schreibweise des Katasters. Bei fünf Straßen schreiben Hauskoordinaten und Basis-DLM verschieden. Vier davon sind „offen“, bei der fünften bestätigt die Homburger Satzung die Hauskoordinaten (La-Baule-Platz). |
| Gemeinde | amtlich bestätigt | Gemeindeschlüssel des Katasters |
| Art | betrieblich festgelegt | Eigene Einordnung nach der Regel oben |
| Ortsteil | plausibel oder offen | Siehe oben |

Der höchste Status, „amtlich bestätigt“, setzt für Name und Ortsteil einen Beleg der Gemeinde voraus. Für Saarbrücken, Homburg und St. Ingbert liegt er vor: Die drei Verzeichnisse bestätigen die Existenz von 2.747 Straßen, die Schreibweise von 2.729 und den Ortsteil von 2.738. Landesweit lässt er sich nur erreichen, wenn die Verzeichnisse der Gemeinden vorliegen.

Die Liste lässt sich gegen weitere Straßenverzeichnisse halten: das Verzeichnis einer Gemeinde, Verzeichnisse anderer Stellen, betriebliche Bestände. Je Straße und Verzeichnis entsteht ein Ergebnis (bestätigt, anderer Name, anderer Ortsteil, ohne Ortsteil, fehlt) und daraus ein Stand:

| Stand | Regel |
|---|---|
| gesichert | Kataster und Gemeindeverzeichnis führen die Straße gleich; oder eines der beiden führt sie so und mindestens vier Systeme stimmen überein |
| amtlich belegt | Eine amtliche Quelle führt die Straße, keine widerspricht |
| klären | Keine amtliche Quelle führt die Straße so, oder die amtlichen Quellen widersprechen sich |
| Prüffall | Ein von uns festgelegter Wert, der noch zu bestätigen ist |

Ohne Gemeindeverzeichnis ist „amtlich belegt“ der höchste Stand. Aus den öffentlichen Quellen allein sind 2.746 Straßen gesichert (1.729 in Saarbrücken, 554 in Homburg, 463 in St. Ingbert), 12.644 amtlich belegt, eine ist zu klären und eine ein Prüffall. Zu klären ist der Birkenpfad in Saarbrücken, ein Weg ohne Haus: Die Stadt führt ihn im Stadtteil Alt-Saarbrücken, das Kataster im Gemeindeteil St. Arnual. Das Verzeichnis der Gemeinde entscheidet Schreibweise und Ortsteil. Betriebliche Bestände werden gezählt und entscheiden nichts, auch wenn viele übereinstimmen: Sie übernehmen die meisten Straßen aus dem Kataster. Ein Verzeichnis, das eine Gemeinde nur teilweise abdeckt, bestätigt nur; was ihm fehlt, zählt nicht als Lücke.

## Entscheidungen festhalten

Was wir festlegen, steht in einem Entscheidungsregister und wird von keiner neuen Lieferung überschrieben: der Wert eines Merkmals mit Quelle, Datum und Begründung, die Gleichsetzung eines früheren oder anderen Namens mit einer Straße, und Hinweise zu einer Straße. Eine Entscheidung mit Prüfvermerk setzt die Straße auf „Prüffall“. Die Regeln dafür stehen in [04](04-richtigkeit-und-entscheidungsregeln.md#entscheidungen-dauerhaft-dokumentieren).

## Aktualisierung

| Schritt | Automatisch |
|---|---|
| Prüfen, ob das LVGL eine neue Lieferung bereitstellt, und sie abrufen | Ja |
| Liste neu berechnen | Ja |
| Plausibilität prüfen: alle 52 Gemeinden, eindeutige Kennungen, Häuser vorhanden | Ja |
| Änderungen zum vorigen Stand ausweisen: neue und entfallene Straßen, geänderte Merkmale, hinzugekommene und entfallene Hausnummern | Ja |
| Neuen Stand ablegen und als Ganzes aktivieren | Ja |
| Verzeichnis einer Gemeinde beschaffen oder ein veröffentlichtes aufnehmen | Nein |
| Straßen mit Stand „klären“ aufklären und die Entscheidung festhalten | Nein |

Ein Stand, der die Plausibilitätsprüfung nicht besteht, wird nicht aktiviert; der vorige bleibt gültig. Frühere Stände bleiben erhalten und lassen sich vergleichen.

## Gegenprobe am Sulzbacher Pilot

Der Pilot (siehe [06 – Fallbeispiele](06-fallbeispiele.md)) ist der Maßstab für die Liste. Mit denselben Verzeichnissen gerechnet wie der Pilot, enthält die Liste alle 235 verschiedenen Einträge der Pilotliste. Die Unterschiede sind erklärbar:

- **Art:** Sieben Einträge, die der Pilot als Adressstraße führt, haben im Kataster kein Haus. Die Regel ordnet sie als Weg, Platz oder Straße ohne Hausnummer ein.
- **Ortsteil:** Bei drei Straßen nennt das Verzeichnis der Stadt zwei Stadtteile. Die Liste zeigt beide, der Pilot nur den, in dem Häuser stehen.
- **Stand:** Eine Straße ohne Haus gilt als amtlich belegt, weil das Basis-DLM sie führt. Der Pilot kannte nur die Hauskoordinaten.

## Was an den Daten auffällt

- **Einträge ohne Hausnummer.** Die Hauskoordinaten enthalten 713 Einträge mit Qualität `C` und Hausnummer 0. 666 Straßen bestehen nur aus einem solchen Eintrag. Die Frage aus [08](08-stand-und-offene-fragen.md), ob diese Einträge alle hauslosen Straßen abdecken, ist damit beantwortet: nein. 93 Straßenschlüssel führt nur das Basis-DLM.
- **Ein Straßenschlüssel ohne Namen.** Ein Haus steht unter einem Straßenschlüssel, zu dem die Hauskoordinaten keinen Namen führen. Die Liste führt ihn als „Ohne Namen“ mit dem Schlüssel.
- **Adressstraßen ohne Straßenachse.** 167 Adressstraßen fehlen im Basis-DLM, weitere 177 führt es nur als Weg oder Platz. Die Art richtet sich deshalb nach den Häusern und nicht nach der Darstellung im Basis-DLM.

- **Satzung und Kataster in Homburg.** 553 der 563 Straßen der Satzung führt auch das Kataster. Vier der übrigen zehn sind vermutlich dieselben unter anderem Namen: Zillerstraße und Zillestraße, Ilmenauplatz und Ilmenauer Platz, dazu zwei Campingplätze, die die Satzung abkürzt. Die Liste setzt sie nicht gleich, solange die Stadt es nicht bestätigt.
- **Verzeichnis und Kataster in Saarbrücken.** 1.730 der 1.736 Straßen des Verzeichnisses führt das Kataster unter demselben Schlüssel und Namen. Sechs fehlen dem Kataster: Breitenbacherplatz, Dononstraße, Echelmeyerpark, Grühlingsstraße, Irscher Weg und Johannisbüschweg. Umgekehrt fehlen dem Verzeichnis 25 Einträge des Katasters, überwiegend Brücken, Treppen und Wege ohne Haus.
- **Verzeichnis und Kataster in St. Ingbert.** 463 der 465 Straßen des Verzeichnisses führt auch das Kataster. Die Kleberstraße fehlt dem Kataster. Die St.-Christophorus-Straße schreibt das Verzeichnis „St.-Christopherus-Straße“; die Liste setzt beide nicht gleich. Die Heinz-Kettler-Straße fehlt dem Verzeichnis.

## Grenzen

- Außerhalb von Saarbrücken, Homburg und St. Ingbert belegt die Liste die Führung im Kataster, nicht die Festsetzung der Gemeinde.
- Jedes Verzeichnis gibt den Stand seines Datums wieder: Homburg Mai 2023, St. Ingbert Mai 2024, Saarbrücken Oktober 2026. Später benannte Straßen stehen nicht darin.
- Das St. Ingberter Verzeichnis ist zu einer Wahl veröffentlicht worden und keine Satzung. Es nennt den Ortsteil jeder Straße; ob die Stadt es fortschreibt, ist offen.
- Benannte Wege und Plätze ohne Straßenschlüssel fehlen. Das Basis-DLM führt 131 solche Namen.
- Die Abgrenzung kommunaler Ortsteile je Hausnummer liegt nur für Saarbrücken, Homburg, St. Ingbert und neun geprüfte Straßen in Sulzbach vor.
- Ein Zeitbezug je Eintrag fehlt. Umbenennungen zeigen sich als entfallene und neue Straße im Vergleich zweier Stände oder als festgehaltene Namensgleichung.
- Abweichungen zwischen dem Kataster und den Gemeinden sind landesweit nicht untersucht. Dafür braucht es die Verzeichnisse der Gemeinden.

## Lizenz

Hauskoordinaten und Basis-DLM stehen unter der Datenlizenz Deutschland – Namensnennung – Version 2.0. Der Quellenvermerk lautet `© GeoBasis DE/LVGL-SL (2026)`. Die Liste ist eine Bearbeitung dieser Daten; jede Weitergabe nennt Quelle und Lizenz und weist auf die Bearbeitung hin. Das Homburger Verzeichnis ist Teil einer öffentlich bekannt gemachten Satzung; die Liste nennt Titel, Datum und Fundstelle. Das Saarbrücker Straßenverzeichnis darf nach seinem Verwertungshinweis nur unter Bezugnahme auf das Hauptamt, Statistikdienststelle der Landeshauptstadt Saarbrücken verwertet werden; die Liste nennt diese Stelle im Titel der Quelle. Das St. Ingberter Verzeichnis hat die Stadt zur Wahl veröffentlicht; auch hier nennt die Liste Titel, Datum und Fundstelle.
