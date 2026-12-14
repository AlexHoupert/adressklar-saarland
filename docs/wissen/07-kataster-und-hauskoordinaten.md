# Kataster und Hauskoordinaten richtig lesen

Stand: 9. Dezember 2026

Die Hauskoordinaten des LVGL sind die einzige flächendeckende, einheitlich strukturierte Adressquelle mit Raumbezug für das ganze Saarland. Dieses Dokument erklärt, woraus sie entstehen, welche Lieferformate es gibt, was die einzelnen Felder bedeuten und was ein Treffer aussagt und was nicht.

> **Beleglage.** Die Formatangaben stammen aus den verlinkten Produktbeschreibungen (Recherche vom 8. und 9. Dezember 2026). Die Beobachtungen an den offenen Diensten des Geoportals stammen aus eigenen Abrufen vom 28. Oktober und 7. Dezember 2026. Vor jedem Import die tatsächliche Kopfzeile und die gültige Lieferbeschreibung prüfen.

## Vom Kataster zur Hauskoordinate

Das Liegenschaftskataster wird im Fachverfahren **ALKIS** geführt. Dort sind Flurstücke, Gebäude und Lagebezeichnungen jeweils eigene Objekte. Für Adressen ist die Objektart `AX_LagebezeichnungMitHausnummer` (Kennung 12002) entscheidend. Der [ALKIS-Objektartenkatalog der AdV](https://www.adv-online.de/sites/default/files/documents/2026-07/Objektartenkatalog__ALKIS_.html) definiert sie als *ortsübliche oder amtlich festgesetzte* Benennung der Lage. Der Ortsteil ergänzt die Lagebezeichnung.

Diese Modellregel erklärt, warum ein einzelner Katastertreffer keine kommunale Satzungsgrenze und keine förmliche Benennung beweist. Sie sagt für sich auch nicht, welche der beiden Alternativen das LVGL im Einzelfall verwendet hat.

Aus ALKIS leitet das LVGL die **Hauskoordinaten** ab: je Gebäude mit Lagebezeichnung ein Punkt mit Adresse, Schlüsseln und Qualitätsangabe. Zwei Eigenschaften der Ableitung sind für Netzbetreiber wichtig:

- **Auswahl nach Gebäudefunktion.** Untergeordnete Bauten wie Trafohäuschen und Garagen können bei der Ableitung entfallen. Ein fehlender Hauskoordinatensatz widerlegt deshalb kein technisches Objekt.
- **Ein Punkt ist kein Anschluss.** Ein vorhandener Punkt belegt weder einen Gasanschluss noch eine Nutzung. Die Koordinate kann einen anderen Punkt bezeichnen als den Zugang oder den Netzanschluss.

## Drei Produkte, drei Schemata

Die saarländischen Hauskoordinaten erreichen uns über verschiedene Produkte. Sie haben unterschiedliche Feldlisten. Der Versionsstand der Dokumentation und das Auslesedatum der Daten sind getrennt zu speichern.

| Produkt | Herausgeber | Beschreibung |
|---|---|---|
| **HK-SL** | LVGL | Landesprodukt Hauskoordinaten Saarland. [Formatbeschreibung 1.0, Dezember 2018](https://www.shop.lvgl.saarland.de/index.php?id=35&option=com_content&view=article) |
| **HK-DE** | Zentrale Stelle Hauskoordinaten und Hausumringe, Vertrieb über das BKG | Bundesweite Hauskoordinaten aus den Lieferungen der Länder. [Formatbeschreibung 5.2 vom 02.05.2025](https://sg.geodatenzentrum.de/web_public/gdz/dokumentation/deu/hk-de_format.pdf) |
| **GA** | BKG | Georeferenzierte Adressdaten mit eigenem Schema. [Dokumentation vom 25.09.2026](https://sgx.geodatenzentrum.de/web_public/gdz/dokumentation/deu/ga.pdf) |

Daneben stellt das Geoportal Saarland die Katasterdaten über offene Dienste bereit (siehe [unten](#offene-dienste-des-geoportals)).

### Feldvergleich HK-SL und HK-DE

| Information | HK-SL 1.0 | HK-DE 5.2 |
|---|---|---|
| Aufbau | 20 Felder, erstes Feld technisch leer | 24 Felder, Kopfzeile mit Feldnamen |
| Datensatzkennung und Qualität | Feld 2 `OI`, Feld 3 `QUA` | Feld 2 `oid`, Feld 3 `qua` |
| Gemeinde und Gemeindeteilschlüssel | Feld 7 `GMD`, Feld 8 `OTT` | Feld 10 `gmdschl`, Feld 12 `ottschl` |
| Name des Gemeindeteils | Feld 18 `POT` | Feld 13 `ott` |
| Straßenschlüssel und Straßenname | Feld 9 `SSS`, Feld 14 `STN`. Feld 19 ist ein technisches Duplikat des Namens | Feld 14 `strschl`, Feld 15 `str` |
| Hausnummer und Zusatz | Feld 10 `HNR`, Feld 11 `ADZ` | Feld 16 `hnr`, Feld 17 `adz` |
| Koordinaten | Felder 12 und 13; UTM mit Zonenkennung oder Gauß-Krüger je nach Bestellung | Feld 18 `zone`, Feld 19 `ostwert`, Feld 20 `nordwert` |
| Postalische Angaben | Feld 15 `PLZ`, Feld 16 `ONM`, Feld 17 `ZON`, Feld 18 `POT` | Felder 21 bis 24; Feld 24 `postott` ist der postalische Ortsteil |
| Datenstand | Feld 20 `AUD`: Datum der Auslesung aus ALKIS. Vorgesehen sind Komplettlieferungen | Lieferstand separat sichern; bei Differenzlieferungen Änderungskennung und gegebenenfalls OID-Umschlüsselung auswerten |

Der Straßenname in HK-SL (`STN`, Feld 14) entspricht laut Formatbeschreibung der Schreibweise im Kataster.

### Die häufigste Fehlerquelle beim Import

`OTT` in HK-SL ist ein **vierstelliger Schlüssel**. `ott` in HK-DE ist ein **Name**. Ein Import, der Spaltennamen nur kleinschreibt und dann gleichsetzt, interpretiert den Schlüssel als Ortsnamen oder umgekehrt. Die Produktkennung muss feststehen, bevor Felder zugeordnet werden.

Eine zweite Falle steckt im Schlüssel selbst: Der offene Geoportal-Dienst liefert `OTT` **dreistellig** (`010`), die Schlüsseldatei führt ihn vierstellig (`0010`). Die dreistellige Form entspricht den letzten drei Stellen des vierstelligen Schlüssels. Vor einem Verbund beide Seiten auf dieselbe Länge bringen und die Originalwerte behalten.

Dasselbe gilt für das Produkt GA: Dort steht der postalische Ortsteil in Feld 19, die amtlichen Ortsteile in Feld 21 und die Herkunft des Ortsteilschlüssels in Feld 24 ([GA-Dokumentation, S. 5 bis 7](https://sgx.geodatenzentrum.de/web_public/gdz/dokumentation/deu/ga.pdf#page=5)).

HK-DE trennt außerdem ausdrücklich den Gemeindeteil (`ottschl`, `ott`) vom **postalischen Ortsteil** (`postott`). Beide können verschieden sein.

## Die Schlüsseldatei als Einstieg in die Ortsteilliste

Zu HK-SL gehört eine Entschlüsselungsdatei. Laut [LVGL, HK-SL, Kapitel 1.2](https://www.shop.lvgl.saarland.de/index.php?id=35&option=com_content&view=article) enthält sie die Verwaltungseinheiten des gesamten Saarlandes, auch Einheiten ohne Hauskoordinaten. Sie ist damit der beste Einstieg in eine landesweite Liste der im Kataster geführten Gemeindeteile. Das LVGL stellt [Testdaten mit Schlüsseldatei](https://www.shop.lvgl.saarland.de/index.php?Itemid=432&option=com_virtuemart&view=category&virtuemart_category_id=1099&virtuemart_manufacturer_id=0) bereit.

So wird sie ausgewertet:

1. **Zeilen nach Kennung unterscheiden.** `L` steht für Land, `R` für Regierungsbezirk, `K` für Kreis, `G` für Gemeinde, `O` für Gemeindeteil. Die Reihenfolge der Zeilen ist beliebig.
2. **Verbinden über den vollständigen Schlüssel.** Die `O`-Zeilen über `LAN + RBZ + KRS + GMD + OTT` mit der Hauskoordinatendatei verbinden. Alle Bestandteile als Text mit führenden Nullen behalten. `RBZ` ist im Saarland `0`.
3. **Nichts verlieren.** Alle Gemeindeteile der Schlüsseldatei behalten, auch wenn zu ihnen keine Adresspunkte gefunden werden. Fehlende, mehrdeutige oder widersprüchliche Zuordnungen gesondert ausgeben.
4. **Namen getrennt führen.** Die Originalbezeichnung aus der Schlüsseldatei, den kommunal verwendeten Zielnamen und bekannte Suchvarianten getrennt speichern. Stadtviertel oder Wohnplätze nur bei belegter Zuordnung unter einem Zielortsteil zusammenfassen.

Die Gemeindeteile der Schlüsseldatei sind Katastergliederung. Ob sie mit den kommunalen Ortsteilen übereinstimmen, ist je Gemeinde zu prüfen (siehe [02 – Begriffe und Gebietsgliederungen](02-begriffe-und-gliederungen.md)).

## Qualitätsangaben und der Sonderfall „00“

Die allgemeine Qualitätsbeschreibung steht in [HK-SL, Kapitel 1.1](https://www.shop.lvgl.saarland.de/index.php?id=35&option=com_content&view=article) und [HK-DE, S. 3 bis 4](https://sg.geodatenzentrum.de/web_public/gdz/dokumentation/deu/hk-de_format.pdf). Für das Saarland ergänzt das [Merkblatt zu HK-DE 04/2026, Stand 17.06.2026, S. 2](https://sgx.geodatenzentrum.de/public/gdz/dokumentation/deu/hk-de_info.pdf#page=2) eine wichtige Ausnahme, die die [GA-Dokumentation, S. 7](https://sgx.geodatenzentrum.de/web_public/gdz/dokumentation/deu/ga.pdf#page=7) bestätigt.

| Rohwert | Bedeutung | Behandlung |
|---|---|---|
| `A` | Amtliche Hausnummer, Punkt liegt in der erfassten Gebäudegeometrie | Guter Adressbeleg. Die Zahl der Gebäude und Anschlüsse getrennt ermitteln. |
| `B` | Amtliche Hausnummer, Punkt liegt im Flurstück; das Gebäude kann noch fehlen | Hausnummer und Gebäudestatus getrennt bewerten. |
| `C` mit echter Hausnummer | Im allgemeinen Schema eine katasterinterne Nummer. Ein Gebäude, etwa eine Kirche, kann tatsächlich vorhanden sein | Objekt erhalten, die kommunale oder postalische Adresse klären. Nicht pauschal alle C-Einträge löschen. |
| **Saarland: `C` und Hausnummer `00`** | **Straßeneintrag ohne anliegende Hauskoordinaten** | Als Beleg erhalten, dass das Kataster die Straße führt. Bei der Zählung echter Hausnummern und Gebäude ausnehmen. Keine Adresse „Straße 00“ anlegen. |
| HK-DE `hnr = "0"` | Allgemeine Kennzeichnung einer fehlenden Hausnummer | Von `"00"`, leerem Feld und fehlendem Datensatz unterscheiden. Originalwert erhalten. |
| `"00"` ohne passende Qualitätsangabe oder in unbekanntem Format | Zu wenig Information | Feldbeschreibung und unveränderte Rohzeile prüfen. Nicht automatisch klassifizieren. |

**Geltungsbereich des Sonderfalls.** Dokumentiert ist er für HK-DE und GA. Die Landesbeschreibung für HK-SL erläutert ihn nicht ausdrücklich. Bei einem direkten HK-SL-Export oder einer intern umgebauten Datei ist die Regel am Lieferformat oder durch Rückfrage beim LVGL abzusichern. Die Qualität `C` allein reicht für den Schluss nicht.

**Vorsicht beim Einlesen.** Wird die Hausnummer als Zahl eingelesen, wird aus `"00"` die `0`, und der Sonderfall ist nicht mehr von einer fehlenden Hausnummer zu unterscheiden. Im Abzug über die offenen Dienste des Geoportals erscheint der Wert bereits als Zahl 0. Ist die Unterscheidung verloren, muss die ursprüngliche Textdatei erneut eingelesen werden.

**Der Nutzen des Sonderfalls.** Die `C/00`-Einträge sind die einzige Stelle, an der die Hauskoordinaten Straßen ohne Häuser sichtbar machen. Für eine vollständige Straßenliste sind sie deshalb wertvoll, für eine Adressliste sind sie auszuschließen.

Das HK-DE-Merkblatt weist zusätzlich auf mögliche Koordinatenverschiebungen bei Homogenisierungen und auf regionale Datenlücken in Teilen von Nonnweiler und Mettlach hin.

## Aktualität und Zeitversatz

Für HK-DE sind feste Zyklen dokumentiert:

| Lieferung der Länder | Reguläre zentrale Verfügbarkeit |
|---|---|
| 1. April | 1. Juli |
| 1. Oktober | 1. Februar des Folgejahres |

Das sind Termine für HK-DE. Für einen direkten HK-SL-Export gilt dessen eigenes Auslesedatum (`AUD`).

**Rechenbeispiel für einen Zeitversatz ohne Meldefehler.** Wird eine Umbenennung im Mai in ALKIS eingetragen, führt der im Juli bereitgestellte HK-DE-Stand vom April noch den alten Namen. Erst die Lieferung vom Oktober, verfügbar ab Februar, kann die Änderung enthalten. Zwischen korrekter Katasterführung und Sichtbarkeit im Bundesprodukt können also rund neun Monate liegen. Das Beispiel sagt nichts über die tatsächliche Bearbeitungszeit einer Gemeinde oder des LVGL aus.

Für jede Auswertung ist deshalb festzuhalten, **welches Produkt in welchem Stand** verwendet wurde. Die Bezeichnung „LVGL“ in einer Vergleichsspalte reicht zur zeitlichen Einordnung nicht aus.

## Offene Dienste des Geoportals

Das Geoportal Saarland stellt Katasterdaten als offene Dienste bereit. Verwendet haben wir bisher zwei Dienste und die freien Gesamtdownloads.

| Zugang | Art | Inhalt |
|---|---|---|
| [ALKIS Gebäude (Dienst 416)](https://geoportal.saarland.de/spatial-objects/416) | OGC API Features | Sammlungen `Hauskoordinaten` und `Hausumringe` |
| [ALKIS vereinfacht (Dienst 414)](https://geoportal.saarland.de/spatial-objects/414) | WFS 2.0 | ALKIS ohne Eigentümerangaben: Flurstücke, Gebäude und Bauwerke, Nutzung, Katasterbezirke, Verwaltungseinheiten |
| Freie Geobasisdaten des LVGL | Download | Unter anderem `OD_Hauskoordinaten_csv_SL` (rund 7 MB) und `OD_Hausumringe_shp_SL` (rund 63 MB), alle Pakete in EPSG:25832 |

Die Dienste erlauben Prüfungen, die mit der reinen Hauskoordinatenliste nicht möglich sind: ob ein Gebäude überhaupt eine Lagebezeichnung hat, welche Lagebezeichnung das Flurstück trägt, wie alt der Gebäudenachweis ist und an welche Straßen- oder Platzflurstücke ein Grundstück grenzt.

### Hauskoordinaten im offenen Dienst

Die Sammlung `Hauskoordinaten` des Dienstes 416 hat ein eigenes, kürzeres Schema als die Lieferformate:

| Feld | Bedeutung |
|---|---|
| `OI` | Objektkennung der Hauskoordinate |
| `QUA` | Qualität `A`, `B` oder `C` |
| `LAN`, `RBZ`, `KRS`, `GMD` | Land, Regierungsbezirk, Kreis, Gemeinde; zusammen der Gemeindeschlüssel |
| `OTT` | Gemeindeteilschlüssel, hier dreistellig. Den Namen des Gemeindeteils liefert der Dienst nicht. |
| `SSS`, `STN` | Straßenschlüssel und Straßenname |
| `HNR`, `ADZ` | Hausnummer und Zusatz |
| `XCOORD`, `YCOORD` | Koordinaten in UTM; der Ostwert trägt die Zonenkennung als Präfix |
| `PLZ`, `ONM` | Postleitzahl und postalischer Ortsname |
| `PSN` | Wiederholung des Straßennamens. Keine zweite Bestätigung. |
| `AUD` | Datum der Auslesung aus ALKIS |

**Stichprobe Sulzbach** (Auslese 5. August 2026): 5.163 Hauspunkte, davon 5.077 mit Qualität `A`, 80 mit `B` und 6 mit `C`. Alle sechs `C`-Punkte haben die Hausnummer 0 und sind der einzige Punkt ihrer Straße.

### Gebäude und Flurstücke

Die Sammlung `Hausumringe` (Dienst 416) enthielt am 28. Oktober 2026 landesweit 598.688 Gebäudeumrisse mit Objektkennung und Gebäudefunktion, ohne Adresse. Der Dienst 414 führte am selben Tag:

| Objektart | Objekte | Wichtige Angaben |
|---|---:|---|
| `Flurstueck` | 1.282.278 | Flurstückskennzeichen, Fläche, Gemarkung und Flur als Name und Schlüssel, Lagebezeichnung, Objektstand |
| `GebaeudeBauwerk` | 602.365 | Lagebezeichnung, Gebäudefunktion, Objektkennung, Objektstand |
| `Nutzung` | 452.110 | Tatsächliche Nutzung, darunter Verkehrsflächen |
| `Katasterbezirk` | 5.230 | Gliederung des Katasters |
| `Verwaltungseinheit` | 62 | Verwaltungsgrenzen |

Mit Hauskoordinate, Hausumring und Flurstück lassen sich zwei Fragen klären, die eine Adressliste allein offenlässt:

- **Welcher Hauspunkt liegt in welchem Gebäude?** Punkt-in-Umring-Test mit den Hausumringen.
- **An welche Verkehrsfläche grenzt ein Grundstück?** Gemeinsame Grenzlänge der Flurstücke.

### Fallen beim Abruf

- **Raumbezug.** Dienst 416 gibt Koordinaten nur in WGS 84 mit der Achsenfolge Länge, Breite aus (CRS84) und lehnt eine Abfrage in EPSG:25832 ab. Dienst 414 liefert nativ in EPSG:25832.
- **Achsenfolge im Rechteckfilter.** Bei Dienst 414 muss ein Rechteck in EPSG:25832 als Ostwert, Nordwert angegeben werden. Die vertauschte Reihenfolge liefert eine leere Antwort ohne Fehlermeldung. Ein leeres Ergebnis ist deshalb kein Beweis für „keine Daten“.
- **Räumlicher Filter.** Dienst 416 verlangt praktisch ein Rechteck; eine Abfrage ohne räumliche Einschränkung schlug fehl.
- **Seitenweise lesen.** Beide Dienste liefern in Seiten mit begrenzter Größe. Jede Auswertung muss prüfen, dass sie alle Seiten gelesen hat.
- **Datenstand.** Der Dienst kann neuer sein als ein eigener Abzug. Am 7. Dezember 2026 trug er den Stand 20. September 2026, unser Abzug den 5. August 2026.

### Lizenz

Nach den Angaben des LVGL stehen offene Geobasisdaten unter der **Datenlizenz Deutschland – Namensnennung – Version 2.0** mit dem Quellenvermerk `© GeoBasis DE/LVGL-SL (Jahr)`, offene Fachdaten überwiegend unter CC BY 4.0. Abweichungen je Angebot sind möglich. Die Lizenzangabe in einer Dienstbeschreibung ist keine Freigabe; vor einer Weitergabe oder Veröffentlichung ist die Lizenz je Datensatz zu prüfen. Bodenrichtwerte (BORIS) und der Grundsteuer-Viewer sind ausdrücklich keine offenen Daten.

## Was am Kataster selbst auffallen kann

Die Einzelprüfung einer Ecke in Sulzbach (siehe [06 – Fallbeispiele](06-fallbeispiele.md#muster-6-platz-und-randbebauung-am-markt-ravanusaplatz-marktstraße)) hat Muster gezeigt, die auch anderswo zu erwarten sind:

- **Gebäude ohne Lagebezeichnung.** Ein Wohngebäude kann im Kataster ohne Hausnummer und ohne Hauskoordinate geführt sein, obwohl es vor Ort eine Anschrift hat.
- **Alte Lagebezeichnungen leben fort.** Nach einer Umbenennung können einzelne Flurstücke den alten Namen behalten, während die Gebäude daneben den neuen tragen.
- **Flächen tragen den Namen der Nachbarstraße.** Ein Platzflurstück kann die Lagebezeichnung der angrenzenden Straße tragen statt den Platznamen.
- **Hausnummern weichen von der Beschilderung ab.** Kataster und Hausnummernschild können für dasselbe Gebäude verschiedene Nummern oder Straßen führen.
- **Gebäudefunktion am falschen Gebäude.** Eine Nutzung kann am Nachbargebäude nachgewiesen sein.
- **Straßenschlüssel verraten Nachträge.** In Sulzbach sind die Schlüssel einer Ortslage alphabetisch vergeben; ein Schlüssel außerhalb der Reihe zeigt eine später hinzugekommene Benennung an. Eine Lücke in der Reihe kann auf einen entfallenen oder nie vergebenen Namen hinweisen.

Solche Befunde sind Anlässe für eine Rückfrage. Ob das Kataster oder die Anschrift vor Ort die geltende Festsetzung wiedergibt, entscheidet die Gemeinde.

## Was ein Katastertreffer aussagt

| Ein Treffer belegt | Ein Treffer belegt nicht |
|---|---|
| Das Kataster führt zum Auslesedatum diese Lagebezeichnung für dieses Objekt | Dass die Gemeinde Name, Schreibweise oder Hausnummer genau so festgesetzt hat |
| Die räumliche Lage des Punkts und sein Gemeindeteilschlüssel | Die kommunale Ortsteilzuordnung der Adresse |
| Bei Qualität `A`: ein Gebäude mit dieser Lagebezeichnung | Die Zahl der Gebäude, Wohneinheiten oder Anschlüsse |
| Bei `C/00` im Saarland: Das Kataster führt die Straße | Ein Haus an dieser Straße |

Und umgekehrt: Ein **fehlender** Treffer belegt nicht, dass es die Adresse nicht gibt. Die Benennung kann jünger sein als der Datenstand, das Gebäude kann bei der Ableitung entfallen sein, oder das Kataster führt das Objekt unter einer anderen Lagebezeichnung.

## Abnahmetests für jeden Import

| Test | Erwartetes Ergebnis |
|---|---|
| `"0"`, `"00"`, `""` und fehlender Datensatz | Vier unterscheidbare Eingangssituationen. Keine Umwandlung in eine einheitliche Null. |
| HK-SL `OTT = 0010` und HK-DE `ott = Beispielort` | Im ersten Fall ein Schlüssel mit vier Stellen, im zweiten ein Ortsname. |
| Geoportal-Dienst `OTT = 010` und Schlüsseldatei `OTT = 0010` | Derselbe Gemeindeteil. Der Verbund gelingt erst nach Angleichen der Länge. |
| HK-SL Feld 14 und Feld 19 identisch | Ein Straßenname mit technischer Wiederholung. Keine zweite Bestätigung. |
| `218 A` und `218a` | Gleicher Suchkandidat mit erhaltenem Buchstabenzusatz. Kein automatischer Treffer für Haus 218 ohne Zusatz. |
| Schlüssel, PLZ, Hausnummer, Zusatz | Werden als Text eingelesen; führende Nullen und Leerfelder bleiben erhalten. |
| Koordinaten | Raumbezug, Zonenkennung und Dezimalzeichen sind geprüft, bevor Punkte auf einer Karte verglichen werden. |

Die beschriebenen HK-Formate verwenden UTF-8 und Semikolon als Trennzeichen.
