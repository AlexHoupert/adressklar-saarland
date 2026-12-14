# Stand und offene Fragen

Stand: 11. Dezember 2026

Dieses Dokument hält fest, was heute vorliegt, was bis zu einer landesweiten Straßen- und Adressliste fehlt, welche Fachfragen offen sind und welche Fundstellen dieser Sammlung wir selbst am Original gelesen haben.

## Was es heute gibt

| Baustein | Inhalt | Stand |
|---|---|---|
| **Ortsteilregister** | 383 kanonische Ortsteile in 52 Gemeinden, dazu 155 weitere Namen (Schreibweisen, frühere Namen, Ortslagen) und 8 Namen, die sich keinem einzelnen Ortsteil zuordnen lassen. Jede Beziehung trägt einen öffentlichen Beleg. | Belege durchgesehen am 10. August 2026 |
| **Gemeindeteile des Katasters** | 378 Gemeindeteile in 52 Gemeinden und 6 Kreisen aus der Schlüsseldatei zu den Hauskoordinaten | Katalogstand 20. Juli 2026 |
| **Adressprüfung** | Prüft eine Eingabe stufenweise gegen die landesweite Straßenliste: Gemeinde, Ortsteil, Straße, Hausnummer, Postleitzahl. Fehlt die Gemeinde, nennt sie alle passenden. Jede Auskunft nennt Quelle und Datenstand und erklärt, was sie an der Eingabe angepasst hat. Eine öffentliche Website und eine lokale Anwendung verwenden dieselben Regeln. | Daten wie Straßenliste |
| **Pilot Sulzbach/Saar** | Vollständiger Abgleich einer Gemeinde: 243 Zeilen, davon 201 als sicher eingestufte Adressstraßen (siehe [06 – Fallbeispiele](06-fallbeispiele.md)) | 8. Dezember 2026 |
| **Landesweite Straßenliste** | 15.392 Straßen in 52 Gemeinden aus Hauskoordinaten und Basis-DLM, in Homburg mit dem veröffentlichten Straßenverzeichnis der Stadt: Art des Eintrags, Gemeindeteil, Ortsteil, Hausnummernbereiche je Gemeindeteil, Widmung, Verlauf, Status je Merkmal (siehe [09 – Die landesweite Straßenliste](09-landesweite-strassenliste.md)) | Hauskoordinaten 20. September 2026, Basis-DLM 22. Juli 2026 |
| **Diese Wissenssammlung** | Zuständigkeiten, Begriffe, Quellen, Entscheidungsregeln, Prüfverfahren, Fallmuster | 9. Dezember 2026 |

Die Zahlen 383 und 378 messen Verschiedenes: Das Ortsteilregister führt die kommunale Gliederung, die Schlüsseldatei die Gliederung des Katasters. Beide decken sich in vielen Gemeinden, aber nicht in allen (siehe [02 – Begriffe und Gebietsgliederungen](02-begriffe-und-gliederungen.md)).

## Zielbild: eine landesweite Straßenliste

Ziel ist eine Liste aller Straßen des Saarlandes, die sich regelmäßig und weitgehend automatisch aktualisieren lässt. Je Straße soll sie enthalten:

- die Gemeinde und die geltende Schreibweise,
- den Ortsteil in jeder Bedeutung, die für eine Auswertung gebraucht wird,
- die Art des Eintrags: Adressstraße, Weg, Platz, Streckennummer,
- bei Straßen durch mehrere Ortsteile die Hausnummernbereiche je Ortsteil,
- nach Möglichkeit den Verlauf als Geometrie,
- je Merkmal die Quelle, den Stand und den Entscheidungsstatus.

Der Sulzbacher Pilot ist der Mindeststandard, an dem sich die Liste messen lässt.

Die Liste liegt seit dem 9. Dezember 2026 in einer ersten Fassung vor. Sie erfüllt das Zielbild, soweit die öffentlichen Quellen reichen. Aufbau, Regeln und Zahlen stehen in [09 – Die landesweite Straßenliste](09-landesweite-strassenliste.md).

## Was noch fehlt

| Merkmal | Heute | Lücke |
|---|---|---|
| Gemeinde, Postleitzahl | Je Straße und je Haus geführt | Keine |
| Schreibweise | Schreibweise des Katasters landesweit; kommunal bestätigte Formen nur dort, wo ein Verzeichnis der Gemeinde vorliegt | Kommunale Verzeichnisse liegen nicht landesweit vor; öffentlich kennen wir die von Saarbrücken, Homburg und St. Ingbert. Abweichungen zwischen Kataster und Gemeinde sind nur in diesen drei Städten und in Sulzbach untersucht. |
| Ortsteil | Gemeindeteil des Katasters je Haus, daraus abgeleiteter kanonischer Ortsteil, in Saarbrücken, Homburg und St. Ingbert der Stadtteil nach dem Verzeichnis der Stadt, Postleitzahl | Gemarkung, Stadtbezirk, Distrikt, Wahlbezirk und postalischer Ortsteil sind nicht als eigene Ebenen geführt. Für 307 Straßen ist der Ortsteil offen. |
| Art des Eintrags | Landesweite Regel aus Häusern und Basis-DLM: Adressstraße, Straße ohne Hausnummer, Weg, Platz | Die Regel ist unsere eigene Einordnung. Wege und Plätze ohne Straßenschlüssel fehlen. |
| Hausnummernbereiche je Ortsteil | Für alle 281 Straßen in mehreren Gemeindeteilen oder Ortsteilen je Gebiet und je Haus; kommunale Grenzen für Saarbrücken, Homburg, St. Ingbert und neun Sulzbacher Straßen | Die Katastersicht weicht von der kommunalen Zuordnung ab. Kommunale Bereiche fehlen fast überall. |
| Straßen ohne Häuser | Einträge ohne Hausnummer aus den Hauskoordinaten und Straßenschlüssel aus dem Basis-DLM | Straßen ohne Haus, die keine der beiden Quellen führt, fehlen. |
| Verlauf als Geometrie | Für 15.029 Straßen aus dem Basis-DLM | 363 Straßen führt nur das Kataster; sie haben keinen Verlauf. |
| Zeitbezug | Datenstand je Lieferung; Vergleich zweier Stände zeigt neue, entfallene und geänderte Straßen | Kein „gültig ab“ und „gültig bis“ je Eintrag. |
| Entscheidungsregister | Status, Quelle und Grundlage je Merkmal; Entscheidungen, Namensgleichungen und Hinweise in eigenen Dateien | Bisher nur Entscheidungen aus Sulzbach. |
| Aktualisierung | Abruf, Neuberechnung, Plausibilitätsprüfung und Änderungsliste laufen automatisch | Wahlbezirks- und Gerichtsverzeichnisse sind PDF-Dateien, kommunale Verzeichnisse kommen auf Anfrage. Ob eine Gemeinde ihre Satzung ändert, prüft niemand automatisch. Ein fester Zeitplan ist nicht eingerichtet. |

## Offene Fachfragen

### Zuständigkeit und Meldewege

- **Wie melden die Gemeinden Benennungen und Hausnummern an das LVGL?** Eine allgemeine Meldepflicht ließ sich nicht nachweisen, ein einheitliches Verfahren auch nicht (siehe [01](01-adresshoheit-und-recht.md#wie-eine-kommunale-entscheidung-ins-kataster-gelangt)). Die allgemeine Anfrage an das LVGL ist noch nicht gestellt.
- **Gilt die VVLIKA von 2001 noch?** Sie bestimmte, dass für die Schreibweise von Straßennamen die amtlichen Straßenverzeichnisse gelten, und nannte Mitteilungen der Gemeinden als Anlass der Katasterfortführung. Ob sie fortgilt oder ersetzt wurde, ist offen.
- **Geben die übrigen Gemeinden ein Straßenverzeichnis mit Ortsteilen heraus?** Die Internetauftritte aller 52 Gemeinden sind im Dezember 2026 darauf durchgesehen. Drei Städte haben ein solches Verzeichnis veröffentlicht, und alle drei sind eingearbeitet: Homburg als Anlage zur Satzung über die Gemeindebezirke, Saarbrücken als halbjährliches Straßenverzeichnis, St. Ingbert als Straßen- und Wahlbezirksverzeichnis. In 23 Gemeinden steht eine Satzung über die Gemeindebezirke im Netz, die keine Straßen nennt; Wadgassen, Neunkirchen, Heusweiler und Kirkel regeln darin einzelne Grenzfälle. Püttlingen hat seine Gemeindebezirke aufgehoben. In den übrigen 25 Gemeinden war keine solche Satzung zu finden. Dort bleibt nur die Anfrage bei der Gemeinde.

### Kataster und Hauskoordinaten

- **Gilt der Sonderfall `C` mit Hausnummer `00` auch im Landesprodukt HK-SL?** Dokumentiert ist er für die Bundesprodukte. Im Gesamtdownload mit Auslese vom 20. September 2026 haben alle 713 Punkte der Qualität `C` die Hausnummer 0.
- **Warum führt ein Hauspunkt einen Straßenschlüssel ohne Straßennamen?** Ein Fall im Gesamtdownload mit Auslese vom 20. September 2026.
- **Liefert der offene Dienst die Hausnummer `00` als Text?** In unserem Abzug steht die Zahl 0. Wo die Umwandlung geschieht, ist nicht geklärt.
- **Enthalten die offenen ALKIS-Daten den Straßenkatalog?** Dann gäbe es eine vollständige Liste der im Kataster geführten Straßennamen mit Schlüssel, unabhängig von Hauspunkten.
- **Wie groß ist der Zeitversatz zwischen ALKIS und dem offenen Dienst?** Beobachtet sind nur einzelne Stände.

### Straßenart und Verlauf

- **Trägt die Regel für die Art eines Eintrags?** Die landesweite Liste entscheidet nach Häusern und nach der Darstellung im Basis-DLM (siehe [09](09-landesweite-strassenliste.md#die-art-eines-eintrags)). Ungeprüft ist, wie oft eine Straße ohne Haus trotzdem eine Adressstraße ist, etwa in einem Neubaugebiet.
- **Was bedeutet der Zusatz L oder R an Streckennummern des Basis-DLM?** 18 kurze Abschnitte tragen ihn.
- **Wie kommen benannte Wege und Plätze ohne Straßenschlüssel in die Liste?** Das Basis-DLM führt sie mit Namen, aber ohne Verbindung zum Kataster.
- **Wie werden Straßenverzeichnisse des Landesbetriebs für Straßenbau zugänglich?** Für Landstraßen und ihre Ortsdurchfahrten.

### Weitere Quellen

- **Veröffentlichen die übrigen saarländischen Amtsgerichte ein Straßenverzeichnis?** Bekannt ist nur das des Amtsgerichts Saarbrücken.
- **Sind die Wahlbezirksverzeichnisse aller Gemeinden auffindbar und auswertbar?** Die Sulzbacher Tabelle ließ sich als Text nicht zeilentreu lesen.
- **Welche Lizenz gilt je Quelle bei einer Veröffentlichung?** Eine Übersicht je Quelle mit erlaubter Nutzung und Quellenvermerk fehlt.

### Sulzbach und Homburg

Die offenen Einzelfälle in Sulzbach stehen in [06 – Fallbeispiele](06-fallbeispiele.md#offene-klärungen-in-sulzbach). Antworten von Stadt und Katasteramt liegen dazu nicht vor.

In Homburg ist offen, welcher Name gilt, wo Satzung und Kataster abweichen (Zillerstraße oder Zillestraße, Ilmenauplatz oder Ilmenauer Platz), und zu welchem Stadtteil die wenigen Häuser gehören, die das Verzeichnis der Stadt nicht erfasst (Technologiepark 1 und 3, Bexbacher Straße 72 und 74).

## Fundstellen gegenlesen

Diese Sammlung beruht auf einer Recherche vom 8. und 9. Dezember 2026 und auf eigenen Prüfungen. Die Tabelle zeigt, was wir selbst am Original gelesen oder an den Daten nachvollzogen haben. Alles Übrige ist aus der Recherche übernommen und vor einer Verwendung nach außen gegenzulesen.

| Fundstelle | Verwendet für | Stand |
|---|---|---|
| Verordnung über die Straßenverzeichnisse und Bestandsverzeichnisse vom 4. Juli 1968, §§ 2, 4, 6, 10 | Bestandsverzeichnisse, Straßenklassen, Ausnahme für Wege und Plätze | **Am Originaltext gelesen** am 9. Dezember 2026 |
| Merkblatt zu HK-DE, Stand 17. Juni 2026 | Sonderfall `C` mit Hausnummer `00` | **Gelesen** am 7. und 8. Dezember 2026 |
| Offene Dienste 414 und 416 des Geoportals | Felder, Mengen, Abruffallen | **Eigene Abrufe** am 28. Oktober und 7. Dezember 2026 |
| Gesamtdownloads Hauskoordinaten und Basis-DLM im Downloadportal des LVGL | Landesweite Straßenliste, Zahlen in [09](09-landesweite-strassenliste.md) | **Eigene Auswertung** vom 9. bis 11. Dezember 2026 |
| Satzung der Kreisstadt Homburg über die Gemeindebezirke vom 22. Mai 2023 mit Anlage | Stadtteil je Straße in Homburg | **Am Originaltext gelesen** am 11. Dezember 2026 |
| Wahlbezirkseinteilung Sulzbach 2025 | Hausnummernbereiche | **Gelesen** am 7. und 8. Dezember 2026 |
| Straßenverzeichnis des Amtsgerichts Saarbrücken, Ausgabe 1. Dezember 2026 | Stadtteil, Altnamen, Bereiche | **Gelesen** am 7. und 8. Dezember 2026 |
| Handelsregister | Geschäftsanschriften am Markt in Sulzbach | **Eigene Abrufe** am 7. und 8. Dezember 2026 |
| Kommunalselbstverwaltungsgesetz (KSVG), §§ 70, 73 und ab § 77 | Gemeindebezirke, Ortsräte, Stadtbezirke | Nicht gegengelesen. Die Fundstelle war am 9. Dezember 2026 nicht als Originaltext lesbar. |
| Saarländisches Vermessungs- und Katastergesetz (SVermKatG), §§ 5, 11 bis 14, 31 | Kataster, Mitwirkung, Fortführung | Nicht gegengelesen. Die Fundstelle war am 9. Dezember 2026 nicht zugänglich. |
| Katasterinhalts- und Datenübermittlungsverordnung (KaInDÜV), §§ 1 und 2 | Katasterinhalt und Datenübermittlung | Aus der Recherche übernommen |
| § 126 Abs. 3 BauGB | Hausnummer nach Festsetzung der Gemeinde | Aus der Recherche übernommen |
| VG des Saarlandes, 3 K 989/18 | Straßenbenennung als Selbstverwaltungsaufgabe | Aus der Recherche übernommen |
| Verwaltungsverfahrensrecht (SVwVfG § 1, VwVfG §§ 35, 41 bis 43) | Wirksamkeit einer Benennung | Aus der Recherche übernommen |
| § 13 Abs. 2 BStatG | Anschriftenregister der Statistik | Aus der Recherche übernommen |
| VVLIKA 2001, Ziffern 1.2.6 und 2.1.2 | Schreibweise nach amtlichen Straßenverzeichnissen, Anlässe der Fortführung | Aus der Recherche übernommen; nur als sekundäre Wiedergabe gefunden, Fortgeltung offen |
| Beschreibungen des Verwaltungsablaufs (Produktseite des LVGL, Verwaltungsdaten-Informationsplattform, Stadt Saarbrücken) | Meldeweg in der Praxis | Aus der Recherche übernommen |
| ALKIS-Objektartenkatalog, Objektart 12002 | „ortsüblich oder amtlich festgesetzt“ | Aus der Recherche übernommen |
| Formatbeschreibungen HK-SL 1.0, HK-DE 5.2 und GA | Feldlisten und Feldnummern | Aus der Recherche übernommen |
| Beschluss zu den Wahlbereichen Sulzbach 2024 | Zuordnung der Wahlbezirke zu Stadtteilen | Aus der Recherche übernommen |
| Einzelbelege der Fallbeispiele (Bekanntmachungen, Ratsvorlage, Zeitungsberichte, Anschriften von Einrichtungen) | Fallmuster in [06](06-fallbeispiele.md) | Aus der Recherche übernommen, nicht einzeln gegengelesen |

## Pflege dieser Sammlung

- Falsches Wissen wird ersetzt. Wichtige Aussagen nennen Herkunft und Datum.
- Zahlen stehen aggregiert und mit Beobachtungsdatum.
- Die Sammlung enthält keine Personendaten, keine Rohdatenauszüge und keine Beschreibung einzelner interner Systeme.
- Eine Fundstelle, die am Original gelesen wurde, wird in der Tabelle oben nachgetragen.
