# Quellenkatalog

Stand: 11. Dezember 2026

Dieser Katalog beschreibt jede Quelle, die wir für saarländische Adressen kennen: was sie liefert, wofür sie maßgeblich ist, wo ihre Grenzen liegen und wie man an sie herankommt. Die Rangfolge der Quellen und die Regeln für ihre Bewertung stehen in [04 – Richtigkeit und Entscheidungsregeln](04-richtigkeit-und-entscheidungsregeln.md).

> **Beleglage.** Die Angaben zu den Diensten des Geoportals, zum Gerichtsverzeichnis, zu den Wahlbezirksverzeichnissen und zum Handelsregister beruhen auf eigener Prüfung am Beispiel Sulzbach/Saar vom 7. und 8. Dezember 2026. Zahlen sind Stichproben mit Datum und keine Kennzahlen. Die Angaben zum Basis-DLM und zum Gesamtdownload der Hauskoordinaten beruhen auf eigener Auswertung vom 9. Dezember 2026, die zur Homburger Satzung auf dem Originaltext, gelesen am 11. Dezember 2026. Die Angaben zu Rechtsgrundlagen und Lieferformaten stammen aus der verlinkten Recherche.

## Übersicht

| Quelle | Herausgeber | Maßgeblich für | Flächendeckend | Maschinenlesbar |
|---|---|---|---|---|
| [Benennungsverfügung, Hausnummernzuteilung, Ortsteilsatzung](#kommunale-festsetzungen) | Gemeinde | Name, Schreibweise, Hausnummer, Gemeindebezirk | Nein, je Einzelfall | Nein |
| [Satzung über die Gemeindebezirke mit Straßenverzeichnis](#satzung-über-die-gemeindebezirke-mit-straßenverzeichnis) und andere veröffentlichte Straßenverzeichnisse | Gemeinde | Stadtteil je Straße, auch nach Hausnummern; Name | Saarbrücken, Homburg und St. Ingbert | Teils (Web) |
| [Kommunales Straßen- und Adressverzeichnis](#kommunales-straßen--und-adressverzeichnis) | Gemeinde | Name, Stadtteil, Schlüssel | Je Gemeinde | Teils (Tabelle) |
| [Bestandsverzeichnis der Gemeindestraßen](#bestandsverzeichnis-der-gemeindestraßen) | Gemeinde | Widmung, örtliche Bezeichnung | Je Gemeinde, ohne Wege und Plätze | Nein |
| [Amtliche Bekanntmachungen und Ratsinformationssysteme](#amtliche-bekanntmachungen-und-ratsinformationssysteme) | Gemeinde | Zeitpunkt und Umfang einer Änderung | Je Einzelfall | Nein (PDF, Web) |
| [Hauskoordinaten](#hauskoordinaten-des-lvgl) | LVGL | Katasterführung, Lage, Schlüssel | Ja | Ja |
| [Hausumringe und ALKIS vereinfacht](#hausumringe-und-alkis-vereinfacht) | LVGL | Gebäude, Flurstück, Lagebezeichnung | Ja | Ja |
| [Schlüsseldatei zu den Hauskoordinaten](#schlüsseldatei-zu-den-hauskoordinaten) | LVGL | Gemeindeteile des Katasters | Ja | Ja |
| [ATKIS Basis-DLM](#atkis-basis-dlm) | LVGL | Straßenverlauf, Widmung, Streckennummer | Ja | Ja |
| [HK-DE und GA](#bundesweite-produkte-hk-de-und-ga) | Länder, BKG | Wie Hauskoordinaten, zusätzlich postalischer Ortsteil | Ja | Ja |
| [Wahlbezirksverzeichnis](#wahlbezirksverzeichnis) | Gemeinde | Straßennamen im Gebrauch der Gemeinde, Hausnummernbereiche | Nur bewohnte Straßen | Nein (PDF) |
| [Gerichtsvollzieher-Straßenverzeichnis](#straßenverzeichnis-des-amtsgerichts) | Amtsgericht | Stadtteil je Straße, Altnamen, Bereiche | Je Gerichtsbezirk | Nein (PDF) |
| [Handelsregister](#handelsregister) | Registergerichte | Geschäftsanschrift mit Änderungsdatum | Nein | Nein |
| [Direkte Adressnutzer](#direkte-adressnutzer) | Einrichtungen, Unternehmen | Eine konkrete Anschrift | Nein | Nein |
| [Ortsteilangaben der Gemeinden](#ortsteilangaben-der-gemeinden-und-gemeindeverzeichnis) | Gemeinde, Statistisches Bundesamt | Heutige Ortsteile, Gemeindeschlüssel | Ja | Teils |
| [Postreferenz](#postreferenz) | Postdienstleister | Zustellung | Ja | Kommerziell |
| [OpenStreetMap und Kartendienste](#openstreetmap-und-kartendienste) | Gemeinschaft, Unternehmen | Nichts; Hinweis und Straßennetz | Ja | Ja |
| [Betriebliche Systeme](#betriebliche-systeme) | Netzbetreiber | Anschlusszuordnung | Im Netzgebiet | Ja, intern |

## Kommunale Quellen

### Kommunale Festsetzungen

**Was sie sind.** Die Benennungsverfügung für eine Straße (Allgemeinverfügung), die Zuteilung einer Hausnummer und die Satzung über Gemeindebezirke nach § 70 KSVG.

**Wofür maßgeblich.** Sie sind die verbindliche Quelle für das jeweilige Merkmal und stehen in der Rangfolge an erster Stelle.

**Grenzen.** Sie liegen als Einzelakte vor, verteilt über Jahrzehnte, und sind selten gesammelt zugänglich. Zu prüfen sind immer der betroffene Abschnitt, der Lageplan und der festgelegte Geltungsbeginn. Eine Beschlussvorlage ist noch keine Benennung.

**Zugang.** Amtliche Bekanntmachungen, Ratsinformationssystem, Anfrage bei der Gemeinde.

### Satzung über die Gemeindebezirke mit Straßenverzeichnis

**Was sie ist.** Eine Gemeinde, die ihr Gebiet in Gemeindebezirke einteilt, tut das durch Satzung. Manche Satzungen grenzen die Bezirke durch eine Liste der zugehörigen Straßen ab.

**Wofür maßgeblich.** Für den Stadtteil jeder genannten Straße, bei geteilten Straßen je Hausnummernbereich. Sie ist dafür die Festsetzung selbst und steht über jeder Ableitung aus dem Kataster. Daneben belegt sie, dass die Gemeinde die Straße unter diesem Namen führt.

**Beispiel.** Die [Satzung der Kreisstadt Homburg](https://www.homburg.de/rathaus/aktuelle-informationen/bekanntmachungen-allgemein/satzung-uber-die-einteilung-des-gebietes-der-kreisstadt-homburg-in-gemeindebezirke-stadtteile-und-die-mitgliederzahl-in-den-ortsraten/) vom 22. Mai 2023 nennt in ihrer Anlage 563 Straßen nach zehn Gemeindebezirken. Drei Straßen sind nach Hausnummern geteilt. Sie trennt auch Stadtteile, die das Kataster nicht unterscheidet, etwa Erbach und Reiskirchen.

**Verwandte Verzeichnisse.** Zwei weitere Städte haben ein Verzeichnis veröffentlicht, das dasselbe leistet, ohne Anlage einer Satzung zu sein:

- Das [Straßenverzeichnis der Landeshauptstadt Saarbrücken](https://www.saarbruecken.de/media/download-6ae886ed31967) gibt das Hauptamt, Statistikdienststelle halbjährlich heraus. Die Ausgabe mit Stand Oktober 2026 nennt 1.736 Straßen mit Straßenschlüssel, Hausnummernbereichen je Straßenseite, Distrikt, Stadtteil und Postleitzahl. Die Straßenschlüssel sind die des Katasters. Die Verwertung ist nur unter Bezugnahme auf die herausgebende Stelle gestattet.
- Das [Straßen- und Wahlbezirksverzeichnis der Stadt St. Ingbert](https://www.st-ingbert.de/wp-content/uploads/2024/06/Strassen_Wahlbezirksverzeichnis2024.pdf) vom 31. Mai 2024 nennt 465 Straßen mit Ortsteil und Wahlbezirk. Es ist zu einer Wahl veröffentlicht worden.

**Grenzen.**

- Sie gibt den Stand ihres Datums wieder. Später benannte Straßen fehlen.
- Die Homburger Satzung und das St. Ingberter Verzeichnis nennen keine Straßenschlüssel. Die Verbindung zum Kataster läuft über den Namen.
- Auch sie enthält Abkürzungen und vereinzelt andere Schreibungen. Zehn der 563 Einträge finden im Kataster keine gleichnamige Straße.
- Häuser außerhalb der genannten Hausnummernbereiche bleiben ohne Zuordnung.

**Zugang.** Öffentlich, in den Bekanntmachungen oder im Ortsrecht auf der Website der Gemeinde. Die Internetauftritte aller 52 Gemeinden sind im Dezember 2026 durchgesehen: Außer den drei genannten Städten hat keine ein Verzeichnis mit Ortsteil je Straße veröffentlicht. 23 Gemeinden haben eine Satzung über die Gemeindebezirke im Netz, die keine Straßen nennt.

### Kommunales Straßen- und Adressverzeichnis

**Was es ist.** Das Verzeichnis, in dem die Gemeinde ihre Straßen, Wege, Plätze und Teilstücke mit Straßenschlüssel und Stadtteil führt. Manche Gemeinden führen zusätzlich ein Hausnummernverzeichnis.

**Wofür maßgeblich.** Für Schreibweise und Stadtteilzuordnung ist ein aktuelles, von der Gemeinde bestätigtes Verzeichnis nach der Festsetzung selbst die stärkste Quelle.

**Grenzen.** Der Inhalt hängt vom Zweck der Liste ab. Die Sulzbacher Liste von 2023 ist erkennbar für die Straßenunterhaltung geführt: Sie enthält Längen, die Unterscheidung innerorts und außerorts, Feld- und Forstwege und eine Fußgängerzone. Plätze fehlen teilweise, Wege ohne Adresse stehen darin, einzelne Namen enthalten Tippfehler, und acht Zeilen haben keinen Stadtteil. Eine Liste kann nichts enthalten, was nach ihrem Stand benannt wurde.

**Was noch fehlt.** Ein kommunales Hausnummernverzeichnis mit dem Stadtteil jedes Hauses liegt uns für keine Gemeinde vor. Am nächsten kommen dem die [Homburger Satzung und das Saarbrücker Straßenverzeichnis](#satzung-über-die-gemeindebezirke-mit-straßenverzeichnis).

**Zugang.** Anfrage bei der Gemeinde, in der Regel beim Bauamt. Eine Vorlage steht in [05 – Prüfverfahren](05-pruefverfahren.md#anfragevorlagen).

### Bestandsverzeichnis der Gemeindestraßen

**Was es ist.** Das straßenrechtliche Verzeichnis der gewidmeten Gemeindestraßen mit ihrer örtlichen Bezeichnung nach der saarländischen [Verordnung über die Straßenverzeichnisse und Bestandsverzeichnisse](https://lexaris.eu/book/version/documentflat/head/1371407). Für Landstraßen führt der Landesbetrieb für Straßenbau die Verzeichnisse.

**Wofür maßgeblich.** Für die Frage, ob eine Fläche öffentlich gewidmet oder eingezogen ist.

**Grenzen.** Für Feldwirtschaftswege, Gehwege, Radwege, Parkplätze und sonstige öffentliche Plätze ist ein Bestandsverzeichnis nach § 2 Abs. 4 „nicht erforderlich“. Ein fehlender Eintrag hat bei solchen Objekten wenig Gewicht.

**Zugang.** Einsicht bei nachgewiesenem berechtigtem Interesse, Auszüge gegen Gebühr (§ 10). Bei der Anfrage den Abschnitt und den fachlichen Grund nennen. Wir haben diese Quelle bisher nicht genutzt.

### Amtliche Bekanntmachungen und Ratsinformationssysteme

**Was sie sind.** Das Amtsblatt der Gemeinde, ihre Website und das Ratsinformationssystem mit Vorlagen, Beschlüssen und Bekanntmachungen.

**Wofür maßgeblich.** Für den Zeitpunkt und den Umfang einer Benennung, Umbenennung, Widmung oder Einziehung.

**Grenzen.** Zu unterscheiden sind Vorlage, Beschluss und Bekanntmachung. Ein Zeitungsbericht über eine Eröffnung ersetzt die Bekanntmachung nicht.

**Zugang.** Öffentlich. Suchmuster stehen in [05 – Prüfverfahren](05-pruefverfahren.md#suchmuster-für-öffentliche-fundstellen).

## Quellen des Landes und des Bundes

### Hauskoordinaten des LVGL

**Was sie sind.** Je Gebäude mit Lagebezeichnung ein Punkt mit Straßenschlüssel, Straßenname, Hausnummer, Zusatz, Gemeindeteilschlüssel, Qualitätsstufe und Auslesedatum, abgeleitet aus dem Liegenschaftskataster.

**Wofür maßgeblich.** Für das, was das Kataster führt, und für die räumliche Lage. Sie sind die einzige flächendeckende, einheitliche Adressquelle mit Raumbezug.

**Grenzen.**

- Die Lagebezeichnung ist nach dem Katastermodell *ortsüblich oder amtlich festgesetzt*. Sie kann vom Gebrauch vor Ort und von der kommunalen Festsetzung abweichen.
- Der Gemeindeteil gilt je Hauspunkt nach der Lage und nicht je Straße.
- Straßen ohne Haus stehen als Scheineintrag mit Qualität `C` und Hausnummer `00` darin.
- Untergeordnete Gebäude können fehlen.
- Der offene Dienst liefert den Gemeindeteil nur als Schlüssel, ohne Namen.

**Umfang.** Rund 335.500 Punkte im Juli 2026. Im Gesamtdownload mit Auslese vom 20. September 2026: 335.623 Punkte in 15.299 Straßen, davon 327.995 mit Qualität A, 6.915 mit B und 713 mit C. Alle C-Punkte sind Einträge ohne Hausnummer. Ein Punkt steht unter einem Straßenschlüssel ohne Straßennamen. Sulzbach/Saar mit Auslese vom 5. August 2026: 5.163 Punkte, davon 5.077 mit Qualität A, 80 mit B und 6 mit C. Alle sechs C-Punkte haben die Hausnummer 0 und sind die einzigen Punkte ihrer Straße.

**Aktualität.** Das Feld `AUD` nennt das Auslesedatum. Beobachtete Stände im Jahr 2026: 5. Juli, 5. August, 20. September. Ein fester Rhythmus ist uns nicht bekannt.

**Zugang und Lizenz.** Offen über das [Geoportal Saarland, Dienst 416](https://geoportal.saarland.de/spatial-objects/416) als OGC API Features sowie als Gesamtdownload im Downloadportal des LVGL (`OD_Hauskoordinaten_csv_SL`, eine Textdatei von rund 7 MB als ZIP). Der Gesamtdownload lässt sich automatisch abrufen; Größe und Änderungszeit der Datei zeigen eine neue Lieferung an. Offene Geobasisdaten des LVGL stehen unter der Datenlizenz Deutschland – Namensnennung – Version 2.0 mit dem Quellenvermerk `© GeoBasis DE/LVGL-SL (Jahr)`. Abweichungen je Angebot sind möglich und vor einer Veröffentlichung zu prüfen.

Einzelheiten zu Feldern, Formaten und Fallstricken in [07 – Kataster und Hauskoordinaten](07-kataster-und-hauskoordinaten.md).

### Hausumringe und ALKIS vereinfacht

**Was sie sind.** Die Hausumringe sind die Gebäudeumrisse mit Objektkennung und Gebäudefunktion, ohne Adresse (rund 598.700 Objekte). „ALKIS vereinfacht“ liefert Gebäude mit Lagebezeichnung und Funktion sowie Flurstücke mit Kennzeichen, Lagebezeichnung und Nutzung, ohne Eigentümerangaben (rund 602.400 Gebäude, 1,28 Millionen Flurstücke).

**Wofür maßgeblich.** Für den Gebäude- und Flurstücksnachweis. Sie machen Prüfungen möglich, die die Hauskoordinaten allein nicht erlauben:

- **Punkt-in-Umring-Test.** Welcher Hauspunkt liegt in welchem Gebäude?
- **Gemeinsame Grenzlänge.** An welche Verkehrsfläche grenzt ein Grundstück, und wie lang?
- **Gebäude ohne Lagebezeichnung.** Welche Gebäude führt das Kataster ohne Hausnummer?
- **Aktualitätsdatum** des einzelnen Objekts.

**Grenzen.** Die Lagebezeichnung ist dieselbe wie in den Hauskoordinaten und teilt deren Grenzen.

**Zugang und Lizenz.** Hausumringe über Dienst 416, ALKIS vereinfacht über [Dienst 414](https://geoportal.saarland.de/spatial-objects/414) als WFS 2.0. Lizenz wie bei den Hauskoordinaten.

### Schlüsseldatei zu den Hauskoordinaten

**Was sie ist.** Die Entschlüsselungsdatei zum Landesprodukt HK-SL mit allen Verwaltungseinheiten des Saarlandes: Land, Kreis, Gemeinde und Gemeindeteil.

**Wofür maßgeblich.** Für die Liste der Gemeindeteile, die das Kataster führt, einschließlich solcher ohne Hauskoordinaten. Sie ist der beste Einstieg in eine landesweite Ortsteilliste aus Katastersicht.

**Grenzen.** Gemeindeteile des Katasters sind nicht automatisch die Ortsteile der Gemeinde. Die Namen sind mit der Gemeinde abzugleichen.

**Zugang.** Mit dem Produkt HK-SL; das LVGL stellt [Testdaten mit Schlüsseldatei](https://www.shop.lvgl.saarland.de/index.php?Itemid=432&option=com_virtuemart&view=category&virtuemart_category_id=1099&virtuemart_manufacturer_id=0) bereit.

### ATKIS Basis-DLM

**Was es ist.** Das Digitale Basis-Landschaftsmodell der Landesvermessung beschreibt die Landschaft in Objekten: unter anderem Straßenachsen, Fahrwege, Wege und Plätze als Geometrie mit Name, Straßenschlüssel, Widmung und Streckennummer, dazu die Gemeindeflächen.

**Wofür maßgeblich.** Für den Verlauf einer Straße, für ihre Widmung (Bundesautobahn, Bundesstraße, Landstraße I. und II. Ordnung, Gemeindestraße) und für Streckennummern. Es zeigt außerdem, ob ein Eintrag ohne Haus eine Straße, ein Weg oder ein Platz ist.

**Verbindung zu den Hauskoordinaten.** Die Objekte tragen im Feld `STS` denselben Schlüssel wie die Hauskoordinaten: acht Stellen Gemeindeschlüssel und fünf Stellen Straßenschlüssel. Ein Abschnitt kann mehrere Schlüssel tragen. Von 15.392 Straßenschlüsseln beider Quellen stehen 14.936 in beiden, 363 nur in den Hauskoordinaten und 93 nur im Basis-DLM.

**Grenzen.**

- Das Modell beschreibt die Landschaft und nicht die Adressführung. 167 Straßen mit Häusern fehlen darin, weitere 177 führt es nur als Weg oder Platz.
- Der Name ist die Angabe der Landesvermessung. Bei fünf Straßen weicht er von der Schreibweise der Hauskoordinaten ab.
- Autobahnen und viele freie Strecken tragen eine Nummer, aber keinen Straßenschlüssel.
- Hausnummern und Ortsteile enthält es nicht.
- Die bundesweite Systematik der Widmung kennt Landes- und Kreisstraßen. Im Saarland stehen dahinter die Landstraßen I. und II. Ordnung; Kreisstraßen gibt es nicht.

**Umfang.** 77.951 Straßenabschnitte, davon 62.687 mit Straßenschlüssel, dazu 1.128 Fahrwege, Wege und Plätze mit Schlüssel; 15.029 Straßenschlüssel mit zusammen rund 5.800 Kilometern Verlauf; 213 Streckennummern (6 Autobahnen, 11 Bundesstraßen, 196 Landstraßen).

**Aktualität.** Jedes Objekt trägt das Datum seiner letzten Änderung. Im Abruf vom 9. Dezember 2026 war die jüngste Änderung eines Straßenobjekts vom 22. Juli 2026.

**Zugang und Lizenz.** Offen als Gesamtdownload im Downloadportal des LVGL (`OD_BDLM_shp_SL`, Shapefiles in ETRS89 / UTM Zone 32N, rund 81 MB als ZIP). Lizenz wie bei den Hauskoordinaten.

Wie beide Quellen zu einer Straßenliste verbunden werden, steht in [09 – Die landesweite Straßenliste](09-landesweite-strassenliste.md).

### Bundesweite Produkte HK-DE und GA

**Was sie sind.** HK-DE fasst die Hauskoordinaten der Länder in einem einheitlichen Format zusammen. GA (Georeferenzierte Adressdaten) ist ein Produkt des BKG mit eigenem Schema.

**Wofür nützlich.** HK-DE führt den Gemeindeteil und den **postalischen Ortsteil** in getrennten Feldern. Die Dokumentation zu HK-DE enthält die Länderhinweise, unter anderem den saarländischen Sonderfall `C/00`.

**Grenzen.** Der Stand hinkt dem Landesbestand um Monate hinterher (Lieferung zum 1. April und 1. Oktober, Verfügbarkeit ab 1. Juli und 1. Februar). Die Feldnamen ähneln denen von HK-SL, bedeuten aber teils anderes.

**Zugang.** Über das Geodatenzentrum des BKG; die Bezugsbedingungen haben wir nicht geprüft.

### Ortsteilangaben der Gemeinden und Gemeindeverzeichnis

**Was sie sind.** Die Angaben der Gemeinden zu ihren Ortsteilen auf ihren Websites, in Hauptsatzungen und Bekanntmachungen sowie das Gemeindeverzeichnis des Statistischen Bundesamts für Gemeindenamen und Gemeindeschlüssel.

**Wofür maßgeblich.** Für die heutigen Ortsteilnamen. Unser Ortsteilregister verlangt für jeden kanonischen Ortsteil eine direkte kommunale Quelle.

**Grenzen.** Die Darstellung auf einer Website ist keine Satzung. Ob eine förmliche Einteilung nach § 70 KSVG besteht und wie sie abgegrenzt ist, geht daraus oft nicht hervor. Hausnummerngenaue Grenzen fehlen meist.

**Zugang.** Öffentlich.

## Verzeichnisse anderer Stellen

### Wahlbezirksverzeichnis

**Was es ist.** Die Bekanntmachung der Gemeinde zur Einteilung in Wahlbezirke vor jeder Wahl, mit den Spalten Straße, Hausnummern, Wahlbezirk und Wahlraum.

**Stärke.** Die Gemeinde nennt die Straßen so, wie sie sie für ihre Einwohner führt. Ist eine Straße auf Wahlbezirke verteilt, stehen die Hausnummernbereiche je Straßenseite dabei. Damit ist es eine der wenigen öffentlichen Quellen für Hausnummernbereiche.

**Grenzen.**

- Straßen ohne Wahlberechtigte fehlen: Gewerbe, Wege, unbewohnte Flächen. Ein fehlender Eintrag ist kein Gegenbeleg.
- „Alle“ heißt nicht lückenlos bebaut.
- Ein Wahlbezirk ist kein Stadtteil und kann mehrere Stadtteile umfassen. Die Zuordnung Wahlbezirk zu Stadtteil steht im Ratsbeschluss zu den Wahlbereichen und ist je Wahljahr neu zu prüfen.
- Die PDF-Tabelle liest sich als Text nicht zeilentreu. Straßen und Wahlbezirksnummern stehen getrennt. Vor einer maschinellen Auswertung ist die Zuordnung an der Seite zu prüfen.

**Beispiel.** Sulzbach/Saar: [Sulzbacher Umschau 7/2025 vom 14.02.2025, S. 7 bis 11](https://epaper.wittich.de/frontend/catalogs/508208/1/pdf/complete.pdf#page=7) mit 206 Straßen- und Bereichszeilen und 190 verschiedenen Namensformen.

**Zugang.** Amtsblatt und Website der Gemeinde.

### Straßenverzeichnis des Amtsgerichts

**Was es ist.** Abschnitt III des Gerichtsvollzieherverzeichnisses des [Amtsgerichts Saarbrücken](https://www.saarland.de/SharedDocs/Downloads/DE/agsb/Gerichtsvollzieher/Stra%C3%9Fenverzeichnis.pdf?__blob=publicationFile&v=8) mit den Spalten Straße, Zusatz oder früherer Straßenname, Postleitzahl, Stadtteil und Zuständigkeit.

**Stärke.** Stadtteil je Straße, Altnamen in beide Richtungen („jetzt: …“, „vormals: …“), Hausnummernbereiche je Straßenseite bei geteilten Straßen, dazu die Nachbargemeinden des Gerichtsbezirks. Für Sulzbach/Saar enthält es 216 Zeilen mit der Postleitzahl 66280.

**Grenzen.**

- Es dient der Zuständigkeit der Gerichtsvollzieher und ist kein Adressregister. Es belegt die Einteilung des Gerichts.
- Ein aufgegebener Name steht als eigene Zeile weiter darin.
- Plätze erscheinen in mehreren Schreibweisen.
- Eine Straße mit der Postleitzahl der Nachbargemeinde gehört dorthin, auch wenn ein internes System sie der eigenen Gemeinde zuschlägt.
- Mehrzeilige Zellen brechen im Textauszug um.

**Aktualität.** Die Datei wird laufend neu ausgegeben; die Kopfzeile trägt das Ausgabedatum. Am 7. und 8. Dezember 2026 war es der 1. Dezember 2026. Ältere Auswertungen beziehen sich auf frühere Ausgaben. Deshalb immer mit Ausgabedatum zitieren und Seitenzahlen nicht als fest behandeln.

**Datenschutz.** Das Verzeichnis nennt Personen. Die Namen der Gerichtsvollzieher werden nicht übernommen.

**Offen.** Ob die übrigen saarländischen Amtsgerichte gleichartige Verzeichnisse veröffentlichen, ist nicht geprüft.

### Handelsregister

**Was es ist.** Das [gemeinsame Registerportal der Länder](https://www.handelsregister.de) mit der Geschäftsanschrift eingetragener Unternehmen. Der chronologische Abdruck nennt jede Änderung mit Datum.

**Stärke.** Es zeigt, welche Adressform im Rechtsverkehr tatsächlich verwendet wird, und datiert Wechsel. In Sulzbach wurde ein Unternehmen 2016 unter dem neuen Platznamen eingetragen und 2017 auf den älteren Straßennamen umgestellt.

**Grenzen.** Die Suche kennt Firma oder Schlagwort und Sitz, keine Anschrift. Der Sitz muss so geschrieben sein wie eingetragen; „Sulzbach“ und „Sulzbach/Saar“ liefern verschiedene Treffer. Einzelunternehmen sind oft nicht eingetragen, bei Vereinen steht nur der Sitz. Es gilt eine Abrufgrenze von 60 Abrufen je Stunde.

**Datenschutz.** Die Abdrucke enthalten Personennamen. Festgehalten werden nur Registernummer, Anschrift und Datum; die Dateien werden nicht abgelegt.

### Direkte Adressnutzer

**Was sie sind.** Impressum, Kontaktseite oder Einrichtungsliste: die Anschrift, die ein Institut, eine Kita, ein Unternehmen oder eine Behörde selbst angibt.

**Stärke.** Bestätigt eine konkrete Anschrift gut, besonders bei öffentlichen Einrichtungen der Gemeinde selbst.

**Grenzen.** Sagt nichts über die übrige Straße oder einen Grenzverlauf. Anschrift und Navigationsziel können auseinanderfallen.

### Postreferenz

**Was sie ist.** Die Adress- und Straßendaten des Postdienstleisters mit Postleitzahl, postalischem Ort und Ortsteil.

**Wofür maßgeblich.** Für die Zustellung.

**Grenzen.** Postalische Ortsteile folgen der Zustellorganisation und nicht der kommunalen Gliederung. Postalische Felder werden getrennt von den kommunalen geführt. Eine eigene Bewertung der Postleitzahl als Merkmal haben wir bisher nicht vorgenommen.

**Zugang.** Kommerziell. Bisher nicht als eigene Quelle ausgewertet; der postalische Ortsteil steht außerdem in HK-DE.

## Nichtamtliche Quellen

### OpenStreetMap und Kartendienste

**Was sie sind.** Frei oder kommerziell verfügbare Karten und Geokodierdienste.

**Wofür nützlich.** Als Recherchehinweis und für das **Straßennetz**: OpenStreetMap enthält Straßenverläufe als Linien. Damit lässt sich prüfen, ob gleichnamige Straßen in zwei Ortsteilen ein zusammenhängender Straßenzug oder getrennte Straßen sind.

**Grenzen.** Kartendienste und OpenStreetMap sind Hinweise und keine Belege. Sie sind ein Warnsignal und keine Grundlage für eine Bereinigung.

**Lizenz.** OpenStreetMap steht unter der Open Database License.

## Betriebliche Systeme

Netzbetreiber führen Adressen in mehreren eigenen Systemen: im geografischen Informationssystem, im Abrechnungssystem, in der Instandhaltung und in konzernweiten Adressbeständen. Für die Frage, welcher Anschluss zu welchem Objekt gehört, sind sie maßgeblich. Für Name, Schreibweise, Hausnummer und Ortsteil sind sie betriebliche und historische Hinweise (Rang 7).

Für ihre Bewertung gilt:

- **Herkunft klären.** Ein System, das seine Adressen aus dem Kataster bezieht, ist keine unabhängige Bestätigung des Katasters.
- **Eigene Schlüssel.** Straßen- und Objektschlüssel gelten nur innerhalb des jeweiligen Systems, teils nur innerhalb eines Mandanten.
- **Gleicher Text, verschiedene Objekte.** Mehrere Anschlussobjekte können dieselbe Anschrift nutzen. Ein Objekt kann unter einem Altnamen stehen.
- **Einzelmeldungen können richtig sein.** Ein betrieblicher Bestand kann eine neue Benennung früher führen als das Kataster.

Die Beschreibung der einzelnen internen Systeme, ihrer Felder und der gemessenen Abweichungen gehört nicht in diese öffentliche Sammlung.

## Noch nicht ausgewertete Kandidaten

Diese Quellen haben wir bisher nicht untersucht. Sie sind für die landesweite Straßenliste zu prüfen:

| Kandidat | Erhoffter Nutzen | Zu klären |
|---|---|---|
| Kommunale Bestandsverzeichnisse | Widmung und örtliche Bezeichnung der Gemeindestraßen | Einsicht, Form, Aufwand je Gemeinde |
| Straßenverzeichnisse des Landesbetriebs für Straßenbau | Landstraßen mit Streckennummer und Verlauf | Zugang, Format |
| Lagebezeichnungen ohne Hausnummer und Straßenkatalog in ALKIS | Vollständige Liste der im Kataster geführten Straßennamen mit Schlüssel; Gemarkung je Flurstück | Die vollständigen ALKIS-Daten stehen je Landkreis als offener Download bereit (`OD_ALKIS_nas_LK`, `OD_ALKIS_shp_LK`). Ob sie den Straßenkatalog enthalten, ist nicht geprüft. |
| Verzeichnisse der übrigen Amtsgerichte | Stadtteil und Altnamen für die übrigen Gerichtsbezirke | Ob sie veröffentlicht sind |
| Wahlbezirksverzeichnisse aller Gemeinden | Hausnummernbereiche geteilter Straßen | Auffindbarkeit, Auswertbarkeit der PDF |
| Postalische Straßendaten | Postalischer Ortsteil je Straße | Lizenz, Kosten |
