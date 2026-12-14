# Prüfverfahren

Stand: 11. Dezember 2026

Dieses Dokument beschreibt, wie die Adressdaten einer Gemeinde geprüft werden: vom Beschaffen der Grundbestände über den Abgleich bis zur dokumentierten Entscheidung. Es ist aus der Prüfung von Sulzbach/Saar entstanden und so gefasst, dass es auf jede saarländische Gemeinde übertragbar ist. Die Bewertungsregeln stehen in [04 – Richtigkeit und Entscheidungsregeln](04-richtigkeit-und-entscheidungsregeln.md).

## Der Grundgedanke

Der größte Teil einer Gemeinde ist unstrittig. In Sulzbach waren von 243 Einträgen 197 Adressstraßen ohne weitere Recherche gesichert. Das Verfahren ist deshalb darauf ausgelegt, die Masse automatisch abzugleichen und **nur die verbleibenden Konflikte** von Hand zu recherchieren. Recherchiert wird je Merkmal und nicht je Adresse.

## Vorgehen für eine Gemeinde

### 1. Zwei Grundbestände beschaffen

- **Von der Gemeinde** einmal gesammelt anfragen: aktuelles Straßenverzeichnis, Hausnummernverzeichnis einschließlich Zusätzen, offizielle Ortsteilgliederung mit Angabe ihrer Art, Straßenschlüssel, Hausnummernbereiche je Ortsteil, historische Umbenennungen, Aktualisierungsdatum.
- **Vom LVGL** die konkrete Lieferung identifizieren: Produkt, Formatbeschreibung, Schlüsseldatei, Auslesedatum.

### 2. Lieferungen protokollieren

Für jede Datei Quelle, Produkt, Version, Stichtag, Abrufdatum, Gebiet, Filter und verantwortliche Stelle vermerken. Originale schreibgeschützt aufbewahren. Die Rohzeile oder Objekt-ID wird durch alle Schritte mitgeführt.

### 3. Felder vor dem Import prüfen

Schlüssel, Postleitzahl, Hausnummer, Zusatz und Wahlbezirk als Text einlesen. Leerfelder erhalten. Raumbezug, Zonenkennung und Dezimalzeichen prüfen, bevor Punkte verglichen werden. Die Abnahmetests stehen [unten](#abnahmetests-für-importe).

### 4. Gemeinde und Ortsteile aufbauen

- Die Gemeinde über den vollständigen Gemeindeschlüssel bestimmen. Den Ortsnamen der Post getrennt halten.
- Mit den Gemeindeteilen der Schlüsseldatei beginnen. So gehen auch Ortsteile ohne Hauskoordinaten in die Prüfung ein.
- Den vor Ort amtlich verwendeten Stadtteilnamen mit der Gemeinde abgleichen. Für jeden Zielortsteil Bezeichnung, Herkunft des Schlüssels, Varianten und Gültigkeit dokumentieren.

### 5. Alle Kandidaten aufnehmen

Straßen aus allen Quellen zusammenführen, einschließlich Einzeltreffern. Für die Suche werden Leerzeichen, Großschreibung, Bindestriche und Abkürzungen vereinheitlicht; die Originalzeichenfolge bleibt erhalten. Zusätze wie „Am“, „An der“, „Oberer“ oder „Unterer“ können bedeutungsentscheidend sein.

### 6. Objekte verbinden

Gemeindeschlüssel und den im jeweiligen Bestand gültigen Straßenschlüssel mit Hausnummer, Zusatz und Gebäudezuordnung verbinden. Fremde Schlüssel nur mit bestätigter Zuordnungstabelle gleichsetzen. Bei Umbenennungen und an Gemeindegrenzen Geometrie und Objekt-ID prüfen.

### 7. Konflikte nach Merkmal aufteilen

Existenz, Objektart, Schreibweise, Stadtteil, Hausnummer und Gebäudezuordnung einzeln bewerten. Wege, Plätze, Zufahrten, Einrichtungsnamen und Streckennummern von den Adressstraßen trennen. Altnamen als Verweis auf den geltenden Namen führen.

### 8. Mehrfachzeilen und geteilte Straßen untersuchen

Bei identischem Schlüssel und mehreren Ortsteilen zuerst nach Hausnummernbereich, gerader und ungerader Seite, Zusatz und Ausnahmen gruppieren. Ein räumlicher Vergleich hilft nur, wenn die Grenzkarte genau dieselbe Gebietseinteilung beschreibt. Grenzgebäude und widersprüchliche Zuordnungen einzeln klären. Ohne gesicherte Trennung werden Zählwerte nicht addiert. Eine Nummernfolge wird nie mit Gebäuden aufgefüllt.

### 9. Gebäude und Anschlüsse einzeln abgleichen

Adresskennung, Koordinaten, Gebäudeumring, Flurstück und Anschlussobjekt-ID gemeinsam prüfen. Welcher Hauspunkt in welchem Gebäude liegt, zeigt der Punkt-in-Umring-Test. An welche Verkehrsfläche ein Grundstück grenzt, zeigt die gemeinsame Grenzlänge der Flurstücke.

### 10. Nur Differenzen recherchieren

In dieser Reihenfolge:

1. **Quellenstand und Feldbedeutung klären.** Viele Abweichungen verschwinden, sobald feststeht, welches Produkt in welchem Stand vorliegt und was ein Feld bedeutet.
2. **Zwei amtliche Listen kombinieren.** Das Wahlbezirksverzeichnis liefert Straßennamen und Hausnummernbereiche. Das Gerichtsverzeichnis ergänzt Stadtteile und frühere Namen. Bei Widersprüchen entscheidet die konkrete Fragestellung, welche Auskunft noch fehlt.
3. **Kommunale Bekanntmachung und Ratsunterlagen** zum konkreten Abschnitt prüfen.
4. **Direkte Adressnutzer und Handelsregister** für die einzelne Anschrift heranziehen.

Abgeleitete Importe aus demselben Bestand zählen als eine Herkunft.

### 11. Priorisieren und bündeln

| Priorität | Was | Beispiele |
|---|---|---|
| 1 | Identität oder Lage konkreter Objekte | Gemeindewechsel, falsche Objektverknüpfung, Dubletten, Umnummerierungen, Hausnummernabschnitte, eingezogene Flächen |
| 2 | Schreibweisen, Schlüssel, schwache Einzelnachweise | Bindestriche, neue Straßennamen, Plätze mit unklaren Hausnummern |
| 3 | Erfassung des Wegenetzes | Wege, Zufahrten, Streckennummern |

Pro Gemeinde wird **eine** Liste mit den verbleibenden Fragen versandt.

### 12. Entscheidung dokumentieren

Je Fall Ausgangstext, Vorschlag, Entscheidung je Merkmal, stärksten Beleg mit Fundstelle, Gegenbeleg, Stand und verbleibende Frage festhalten. Die Felder stehen in [04](04-richtigkeit-und-entscheidungsregeln.md#entscheidungen-dauerhaft-dokumentieren). Bei neuer Auskunft bleibt die bisherige Entscheidung mit Gültigkeitsende erhalten.

### 13. Änderung kontrollieren

Erst die betroffenen Objekt-IDs und Zielwerte als Änderungsliste ausgeben. Nach fachlicher Freigabe prüfen, ob alle Objekte weiterhin auffindbar sind, ob unbeabsichtigte Dubletten entstanden sind und ob Altbezeichnungen in der Suche erhalten bleiben. Der nächste Import wird gegen die dokumentierten Entscheidungen geprüft.

## Prüfregeln in Kurzform

1. Lieferung bestimmen: Produkt, Schema, Auslesedatum. Schlüssel, Postleitzahl und Hausnummer als Text führen. „0“, „00“, leer und fehlender Datensatz sind vier verschiedene Befunde.
2. Hauspunkte mit Qualität C und Hausnummer 0 nicht als Haus zählen und nicht als Adresse abgleichen.
3. Teilen sich zwei Ortsteilzeilen einen Straßenschlüssel, zuerst nach Hausnummernbereich und Straßenseite suchen.
4. Wege, Plätze, Zufahrten, Einrichtungsnamen und Streckennummern von Adressstraßen trennen.
5. Einen Altnamen als Verweis auf den geltenden Namen führen und für die Suche erhalten.
6. Gleiche Namen in der Nachbargemeinde prüfen. Postleitzahl und Ortsname sind Suchfilter und kein Lagebeleg.
7. Ein Einzelbeleg bestätigt eine Anschrift und nicht die Straße. Fehlt eine Straße im Wahlverzeichnis, ist das kein Gegenbeleg.
8. Widerspricht das Kataster der Zählung vor Ort, das Gebäude über Umring und Flurstück bestimmen und bei Gemeinde und Katasteramt anfragen. Bis dahin die eigene Festlegung mit Datum führen.

## Suchmuster für öffentliche Fundstellen

- `"<Gemeinde>" Satzung Gemeindebezirke Ortsräte Anlage Straßen`
- `"<Gemeinde>" "Wahlbezirke" "Hausnummern" "Wahlraum"`
- `"<Gemeinde>" "Wahlbereiche" "Stadtteile" Stadtrat`
- `site:saarland.de "<PLZ>" "<Straße>" "Gerichtsvollzieher"`
- `"<Gemeinde>" "<Straße>" Benennung Umbenennung Einziehung Widmung`
- `"<Straße> <Hausnummer>" "<PLZ>" Impressum`

Das zuständige Amtsgericht und die Kommune sind je Gemeinde neu zu bestimmen.

## Abnahmetests für Importe

Die Tests zu den Hauskoordinaten stehen in [07](07-kataster-und-hauskoordinaten.md#abnahmetests-für-jeden-import). Für den Abgleich kommen hinzu:

| Test | Erwartetes Ergebnis |
|---|---|
| Zwei Zeilen mit gleichem Straßenschlüssel und jeweils 12 Häusern | Die Gesamtzahl bleibt bis zur Einzelprüfung ungeklärt. Keine automatische Summe von 24. |
| Ein Wahlbezirk umfasst zwei Stadtteile | Beide bleiben möglich, bis ein zusätzlicher Beleg die Zuordnung eingrenzt. |
| Straße fehlt im Wahlverzeichnis | Der fehlende Eintrag bleibt dokumentiert. Gewerbe, neue Benennung und Wege prüfen. |
| Altname und geltender Name stehen beide im Verzeichnis | Eine Straße mit Verweis. Keine zwei Straßen. |
| Gleicher Straßenname mit Postleitzahl der Nachbargemeinde | Der Eintrag gehört zur Nachbargemeinde. |

## Eine vermutete Meldepanne untersuchen

Weicht das Kataster von einer kommunalen Festlegung ab, liegt die Ursache nicht automatisch in einer unterbliebenen Meldung. Für denselben Änderungsfall werden die folgenden Daten nebeneinandergestellt. Fehlt ein Nachweis, wird der Schritt als unbekannt gekennzeichnet.

| Schritt | Benötigter Beleg | Aussage |
|---|---|---|
| 1. Kommunale Entscheidung | Verfügung oder Bestätigung, Abschnitt, Gültigkeitsbeginn | Ab wann galt welcher Wert für welches Objekt? |
| 2. Übermittlung | Versanddatum, Empfänger und möglichst Vorgangsbezug der Kommune | Welche Änderung ging an welche Stelle? |
| 3. Eingang und Übernahme | Eingang, Rückfragen, aktueller ALKIS-Wert und Datum der Fortführung beim LVGL | War die Änderung eingegangen und im geprüften Bestand verarbeitet? |
| 4. Produkt | Produktname, Datenstichtag oder Auslesedatum, Auslieferung, Felddefinition | Konnte der geprüfte Export die Änderung enthalten? |
| 5. Eigener Import | Importzeit, Schlüsselzuordnung und Originalzeile | Wurde der richtige Wert aus dem richtigen Feld geladen? |

So wird gelesen:

- Ist ALKIS bereits aktuell, deutet die Abweichung auf Produktstand, Produktauswahl oder Import hin.
- Bestätigt die Kommune den Versand, ist damit noch kein Übernahmedatum belegt.
- Kann niemand den Versand nachvollziehen, bleibt der Übermittlungsweg ungeklärt.
- Erst eine gezielte Auskunft kann eine unterbliebene Meldung belegen.

**Für eine Fehlerquote** müssen alle Änderungen eines festgelegten Zeitraums in den ausgewählten Gemeinden aufgenommen werden, einschließlich der korrekt übernommenen. Änderungen nach Art trennen und unbekannte Fälle separat zählen. Eine Liste ausschließlich strittiger Treffer kann keine Fehlerquote liefern.

## Anfragevorlagen

In keiner Anfrage werden Personen- oder Eigentümerdaten erbeten. Interne Objekt-IDs und Bestandszahlen bleiben im internen Abgleich.

### Gemeinde: Gesamtauszug

> **Betreff – Straßen- und Hausnummernverzeichnis [Gemeinde] für den Adressabgleich**
>
> Sehr geehrte Damen und Herren,
>
> für den Abgleich unserer Adressbestände bitten wir um einen aktuellen Auszug aus dem kommunalen Straßen- und Hausnummernverzeichnis, möglichst als CSV- oder Excel-Datei. Benötigt werden die amtliche Schreibweise, der Straßenschlüssel mit Angabe des verwendeten Schlüsselsystems, der Stadtteil und bei geteilten Straßen die Hausnummernbereiche je Straßenseite einschließlich Buchstabenzusätzen und Ausnahmen.
>
> Hilfreich wären außerdem der Datenstand, frühere Namen, das Wirksamkeitsdatum von Änderungen und eine Kennzeichnung von Wegen oder Plätzen ohne vergebene Hausnummern. Falls kein Gesamtauszug verfügbar ist, bitten wir um Auskunft zu den beigefügten Einzelfragen. Angaben zu Bewohnern oder Eigentümern werden nicht benötigt.
>
> Vielen Dank für Ihre Unterstützung.

### Gemeinde: Einzelfälle

> **Betreff – Straßen- und Hausnummernzuordnung zum Stichtag [Datum]**
>
> Für die eindeutige Zuordnung unserer Anschlussobjekte bitten wir um Prüfung der beigefügten Fälle. Welche Straßenschreibweise, Hausnummer einschließlich Zusatz und welcher Ortsteil gelten je markiertem Objekt oder Abschnitt? Bitte geben Sie an, welche Ortsteilgliederung zugrunde liegt und ob es Ausnahmen nach Straßenseite oder Hausnummer gibt.
>
> Hilfreich wären ein aktueller Auszug aus dem kommunalen Straßen- und Adressbestand, die zugrunde liegende Verfügung oder Karte und das jeweilige Wirksamkeitsdatum. Bei den markierten Änderungen bitten wir, soweit nachvollziehbar, auch um Datum und Empfänger der Weitergabe an das LVGL. Personen- oder Eigentümerdaten werden nicht benötigt.

### LVGL: Abgleich einer kommunal bestätigten Änderung

> **Betreff – Abgleich einer kommunal bestätigten Änderung mit ALKIS und [Produkt]**
>
> Die Gemeinde [Name] bestätigt für [Objekt, Straßenschlüssel, Hausnummer, Zusatz und Lage] ab [Datum] den Wert [X]. In [Produkt, Version, Auslesedatum, Feld] finden wir [Y]. Die Fundstelle und ein Lageausschnitt liegen bei.
>
> Welcher Wert ist aktuell in ALKIS geführt und welche Gebietsgliederung verwendet das betreffende Ortsteilfeld? Lässt sich feststellen, ob und wann die Änderung eingegangen und übernommen worden ist? Falls der Unterschied auf der Produktbildung beruht, ab welchem Stand wäre eine Änderung sichtbar? Bei einem Katasterfehler bitten wir um Prüfung der Berichtigung und einen Vorgangsbezug.
>
> Für künftige Fälle wäre zudem hilfreich, welche aktuelle Verwaltungsvorschrift, Schnittstelle oder Vereinbarung im Saarland die Übermittlung von Straßenbenennungen, Hausnummern und Ortsteiländerungen regelt und ob dafür feste Fristen bestehen.

### Aufbau einer Unterlage für das Katasteramt

Für eine Rückfrage zu einzelnen Gebäuden hat sich dieser Aufbau bewährt:

1. **Anliegen** in zwei Sätzen: Was passt nicht zusammen?
2. **Lage** mit Gemeindeschlüssel, Gemarkung, Flur und Lageskizze.
3. **Die betroffenen Gebäude** als Tabelle: ALKIS-Objektkennung, Gebäudefunktion, Lagebezeichnung des Gebäudes und des Flurstücks, Flurstückskennzeichen, Hauskoordinate, Anschrift vor Ort, Beleg dafür.
4. **Was für die Anschrift vor Ort spricht**, als nummerierte Belege.
5. **Weitere Auffälligkeiten** im Kataster.
6. **Konkrete Fragen**, je Gebäude eine.
7. **Quellen** mit Dienst, Abrufdatum und Datenstand.
