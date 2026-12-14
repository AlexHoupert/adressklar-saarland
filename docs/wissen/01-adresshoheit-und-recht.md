# Wer legt eine Adresse fest?

Stand: 9. Dezember 2026

Dieses Dokument erklärt, welche Stelle im Saarland über welchen Bestandteil einer Adresse entscheidet, auf welcher Rechtsgrundlage das geschieht und wie die Information von der Gemeinde in das Liegenschaftskataster und von dort in abgeleitete Datenbestände gelangt. Es ist die Grundlage für die Frage, was wir unter einer „richtigen“ Adresse verstehen ([04 – Richtigkeit und Entscheidungsregeln](04-richtigkeit-und-entscheidungsregeln.md)).

> **Beleglage.** Die Rechtsaussagen stammen aus einer Recherche vom 8. und 9. Dezember 2026. Die Fundstellen sind verlinkt. Welche davon wir am Originaltext gegengelesen haben, steht in [08 – Stand und offene Fragen](08-stand-und-offene-fragen.md#fundstellen-gegenlesen). Das Dokument ist eine fachliche Einordnung für die Datenpflege und keine Rechtsberatung.

## Das Wichtigste in Kürze

Eine Adresse ist kein einzelner Datensatz mit einem einzigen Eigentümer. Sie setzt sich aus Merkmalen zusammen, für die verschiedene Stellen zuständig sind:

- Die **Gemeinde** benennt Straßen, setzt Hausnummern fest und teilt ihr Gebiet, wenn sie das will, in Gemeindebezirke oder Ortsteile ein.
- Das **Landesamt für Vermessung, Geoinformation und Landentwicklung (LVGL)** führt das Liegenschaftskataster. Es dokumentiert Flurstücke, Gebäude und deren Lagebezeichnung und stellt daraus die Hauskoordinaten bereit. Es benennt keine Straßen.
- Der **Postdienstleister** legt fest, wie zugestellt wird (Postleitzahl, postalischer Ort und Ortsteil).
- Der **Netzbetreiber** legt fest, welcher Anschluss zu welchem Objekt gehört.

Daraus folgt der zentrale Befund: Die Herkunft eines amtlichen Datensatzes und die Zuständigkeit für die ursprüngliche Entscheidung können auseinanderfallen. Ein Eintrag im Kataster ist ein amtlicher Nachweis darüber, was das Kataster führt. Ob er die aktuelle Festlegung der Gemeinde wiedergibt, ist eine eigene Frage.

## Zuständigkeiten je Merkmal

| Merkmal | Maßgebliche Stelle | Rechtsgrundlage oder Herleitung |
|---|---|---|
| Straßenbenennung und -umbenennung | Gemeinde, je nach Ortsrecht das zuständige Gremium (Gemeinderat, Ortsrat) | Kommunale Selbstverwaltung; VG des Saarlandes 3 K 989/18; § 73 KSVG |
| Offizielle Schreibweise des Straßennamens | Gemeinde, über die Benennungsentscheidung | Folgt aus der Benennung; Berichtigung nach allgemeinem Verwaltungsverfahrensrecht |
| Hausnummer einschließlich Zusatz | Gemeinde | § 126 Abs. 3 BauGB, ergänzt durch Ortsrecht |
| Formelle Gemeindebezirke, Stadt- und Ortsteile und ihre Abgrenzung | Gemeinde, durch Satzung | § 70 KSVG; für die Landeshauptstadt Sonderregeln ab § 77 KSVG |
| Widmung, Einziehung, Bestandsverzeichnis der Gemeindestraßen | Gemeinde; für Landstraßen der Landesbetrieb für Straßenbau | Saarländisches Straßenrecht; Verordnung über die Straßenverzeichnisse und Bestandsverzeichnisse |
| Flurstücke, Gemarkungen, Fluren | LVGL | Saarländisches Vermessungs- und Katastergesetz (SVermKatG) |
| Amtlicher Gebäudenachweis und katastermäßige Lagebezeichnung | LVGL | SVermKatG; ALKIS-Fachschema der AdV |
| Hauskoordinaten (HK-SL, Beitrag zu HK-DE) | LVGL, abgeleitet aus ALKIS | Produktbeschreibung des LVGL |
| Postleitzahl, postalischer Ort und Ortsteil | Postdienstleister | Betriebliche Festlegung der Post |
| Zuordnung eines Netzanschlusses zu einem Objekt | Netzbetreiber | Betriebliche Festlegung |
| Zuständigkeitsbezirke von Gerichten, Wahlbezirke | Gericht bzw. Gemeinde als Wahlbehörde | Jeweils eigene Zweckbestimmung, keine Adressfestsetzung |

## Rechtsgrundlagen im Einzelnen

### Straßenbenennung

Das Verwaltungsgericht des Saarlandes ordnet die Benennung und Umbenennung einer Gemeindestraße der kommunalen Selbstverwaltung zu und behandelt die Umbenennung als Allgemeinverfügung ([VG des Saarlandes, Urteil vom 09.08.2019, 3 K 989/18, Rn. 22](https://recht.nulegal.eu/rechtsprechung/vg-saarland-saarlouis/2019-08-09/3-k-989-18)). Wo ein Ortsrat besteht, kennt § 73 KSVG eine eigene Zuständigkeit für Straßen, Wege und Plätze im Gemeindebezirk unter den dort genannten Voraussetzungen ([KSVG](https://www.saarheim.de/Gesetze/ksvg.htm)). Welches Gremium im Einzelfall entscheidet, ergibt sich aus dem Ortsrecht der jeweiligen Gemeinde.

Weil die Benennung eine Allgemeinverfügung ist, gelten für Bekanntgabe, Wirksamkeit und Berichtigung die allgemeinen Regeln des Verwaltungsverfahrensrechts ([§ 1 SVwVfG](https://www.umwelt-online.de/regelwerk/allgemei/laender/srl/vwvfg25.htm) in Verbindung mit [§§ 35, 41 bis 43 VwVfG](https://www.gesetze-im-internet.de/vwvfg/BJNR012530976.html)). Für die Datenpflege heißt das:

- Eine **Ratsvorlage** dokumentiert einen Vorschlag. Erst der Beschluss und seine Bekanntgabe machen die Benennung wirksam.
- Maßgeblich ist der **konkret festgelegte Geltungsbeginn**. Eine Benennung kann vor der Fertigstellung der Straße gelten; ein sichtbarer Weg kann namenlos sein.
- Eine Benennung kann **nur eine Teilfläche** betreffen. Dann besteht die bisherige Straße daneben fort.

### Hausnummern

§ 126 Abs. 3 BauGB bestimmt: „Der Eigentümer hat sein Grundstück mit der von der Gemeinde festgesetzten Nummer zu versehen.“ ([§ 126 BauGB](https://www.gesetze-im-internet.de/bbaug/__126.html)). Die Vorschrift setzt die Festsetzung durch die Gemeinde voraus. Einzelheiten wie Nummerierungsschema, Zusätze und Umnummerierung regelt das jeweilige Ortsrecht oder die konkrete Zuteilung.

Für die Datenpflege heißt das: Ob eine bestimmte Hausnummer mit einem bestimmten Zusatz vergeben ist, beantwortet verbindlich nur die kommunale Zuteilung oder eine aktuelle Auskunft der Vergabestelle zum konkreten Objekt. Ein Nummernbereich in einem Verzeichnis belegt keine lückenlose Vergabe.

### Ortsteile

Nach § 70 KSVG **können** Gemeinden ihr Gebiet durch Satzung in Gemeindebezirke einteilen. Das Wort „können“ ist für uns entscheidend: Es lässt sich nicht voraussetzen, dass jede Gemeinde eine vollständige, rechtsverbindliche und hausnummerngenaue Ortsteileinteilung besitzt. Wo eine Satzung besteht, beschreibt sie Gemeindebezirke; das muss nicht dasselbe sein wie der Ortsteil, den die Gemeinde in ihrer Adressführung verwendet. Für die Landeshauptstadt Saarbrücken gelten die Sonderregeln zu Stadtbezirken ab § 77 KSVG.

Welche Arten von Gebietsgliederungen nebeneinander bestehen und warum „Ortsteil“ kein eindeutiges Datenfeld ist, erklärt [02 – Begriffe und Gebietsgliederungen](02-begriffe-und-gliederungen.md).

### Liegenschaftskataster

Das Liegenschaftskataster ist das amtliche Verzeichnis der Grundstücke im Sinne der Grundbuchordnung. Es dokumentiert unter anderem Lage, Grenzen und Gebäude. Das LVGL ermittelt die für die Beschreibung nötigen Daten, führt das Kataster fort und berichtigt Fehler von Amts wegen ([SVermKatG, §§ 11 bis 14](https://www.umwelt-online.de/regelwerk/bau/laender/saarland/vermg.htm)). Den Umfang der Katasterdaten konkretisiert die [Katasterinhalts- und Datenübermittlungsverordnung (KaInDÜV), §§ 1 und 2](https://www.umwelt-online.de/regelwerk/bau/laender/saarland/kainduev.htm).

Das LVGL hat damit einen eigenen gesetzlichen Auftrag. Für Flurstücksgrenzen, Gemarkungen und den Gebäudenachweis ist es selbst die maßgebliche Stelle. Für Straßennamen und Hausnummern führt es nach, was die Gemeinde festgelegt hat oder was ortsüblich ist (siehe [07 – Kataster und Hauskoordinaten](07-kataster-und-hauskoordinaten.md)).

### Widmung und Bestandsverzeichnisse

Die saarländische [Verordnung über die Straßenverzeichnisse und Bestandsverzeichnisse](https://lexaris.eu/book/version/documentflat/head/1371407) vom 4. Juli 1968 unterscheidet in § 4 Abs. 1 vier Straßenklassen: Landstraßen I. Ordnung, Landstraßen II. Ordnung, Gemeindestraßen und sonstige öffentliche Straßen. Die Gemeinden führen Bestandsverzeichnisse für ihre Gemeindestraßen (§ 2 Abs. 2). Einzutragen sind unter anderem „die örtlichen Bezeichnungen des Straßenzuges“ (§ 6 Abs. 1 b). Die Straßenverzeichnisse für Landstraßen I. und II. Ordnung führt der Landesbetrieb für Straßenbau (§ 2 Abs. 1). Nach § 10 Abs. 1 kann bei Nachweis eines berechtigten Interesses Einsicht in das Straßenverzeichnis gewährt werden; Auszüge werden auf Antrag gegen Gebühr erteilt. Ob und wie eine Gemeinde Einsicht in ihr Bestandsverzeichnis gibt, ist bei ihr zu erfragen.

Besonders wichtig ist § 2 Abs. 4: „Bestandsverzeichnisse für Feldwirtschaftswege, Gehwege, Radwege, Parkplätze und sonstige öffentliche Plätze sind nicht erforderlich.“ Das ist eine mögliche Erklärung dafür, warum gerade Plätze und kleinere Wege in unseren Abgleichen so häufig nur in einzelnen Quellen auftauchen. Bei solchen Objekten hat ein fehlender Treffer wenig Gewicht.

Widmung und Benennung sind verschiedene Dinge. Eine Einziehung oder Teileinziehung kann nur einen Abschnitt oder einzelne Nutzungen betreffen und beantwortet für sich allein keine Hausnummernfrage.

### Zentrale Register

[§ 13 Abs. 2 BStatG](https://www.gesetze-im-internet.de/bstatg_1987/__13.html) sieht ein bundesweites Anschriftenregister für statistische Zwecke vor. Auch ein zentrales Register führt Daten mehrerer Stellen zusammen, ohne selbst Straßen zu benennen oder Gemeindegrenzen zu ändern. Die Frage, welcher Nachweis einen Wert trägt, bleibt deshalb je Merkmal zu beantworten.

## Wie eine kommunale Entscheidung ins Kataster gelangt

### Was vorgeschrieben ist

Das SVermKatG enthält mehrere Mitwirkungs- und Fortführungspflichten:

| Vorschrift | Inhalt |
|---|---|
| § 5 Abs. 1 | Grundsätzliche Pflicht, vermessungsrelevante Unterlagen zur Auswertung vorzulegen, vorbehaltlich überwiegender privater Interessen |
| § 5 Abs. 2 | Behörden und Gemeinden unterrichten über ihnen dienstlich bekannt gewordene geplante oder erfolgte Errichtungen, Änderungen und Beseitigungen von Gebäuden |
| § 13 Abs. 1 | Das Kataster ist laufend fortzuführen |
| § 13 Abs. 3 | Fehlerhafte Katasterdaten werden von Amts wegen berichtigt |
| § 14 Abs. 1 | Das LVGL ermittelt die nötigen Daten selbst |
| § 14 Abs. 2 | Andere zuständige Stellen übermitteln kostenfrei die von ihnen festgesetzten oder festgestellten Daten, soweit sie nach der KaInDÜV erforderlich sind |

Die Aussage „Gemeinden müssen dem LVGL nichts melden“ lässt sich damit nicht halten. Es bestehen Mitwirkungspflichten.

### Was sich nicht nachweisen ließ

In den geprüften öffentlich zugänglichen Vorschriften fand sich:

- keine einheitliche Meldefrist für Straßenbenennungen und -umbenennungen,
- keine technische Einzelmeldung für jede Benennung, Schreibkorrektur, Hausnummer und Ortsteiländerung,
- keine automatische Synchronisation zwischen kommunalen Verzeichnissen und ALKIS,
- keine zugesagte Bearbeitungszeit des LVGL,
- keine Statistik über unterbliebene Meldungen.

Die KaInDÜV nennt in § 1 Angaben zu kommunalen Gebietskörperschaften und lässt weitere regionale Gliederungen zu. Die rechtliche Einordnung von Straßenflächen in § 2 ist eine andere Frage als die Schreibweise eines Straßennamens. Ergänzende Verwaltungsvorschriften und örtliche Vereinbarungen sind möglich und uns nicht bekannt.

Aus einer einzelnen Abweichung zwischen Gemeinde und Kataster lässt sich deshalb die Ursache nicht ablesen. Wie man einen vermuteten Meldefehler sauber untersucht, steht in [05 – Prüfverfahren](05-pruefverfahren.md#eine-vermutete-meldepanne-untersuchen).

### Wie der Ablauf in der Praxis beschrieben wird

- Das LVGL beschreibt seine Hauskoordinaten als Bestand, der gemeinsam mit den Gemeinden laufend aktualisiert wird ([Produktseite Hauskoordinaten](https://www.shop.lvgl.saarland.de/index.php?option=com_virtuemart&view=category&virtuemart_category_id=1063)).
- Die [Verwaltungsdaten-Informationsplattform des Bundes](https://www.verwaltungsdaten-informationsplattform.de/register/2) nennt die Mitteilung durch die veranlassende Stelle als üblichen Weg bei Straßenänderungen.
- Die Stadt Saarbrücken beschreibt beispielhaft, dass ihr Vermessungs- und Geoinformationsamt andere Stellen über eine Umbenennung unterrichtet ([Straßenumbenennung, Abschnitt „Kostenlose Umschreibung von Papieren“](https://hotspot.saarbruecken.de/leben_in_saarbruecken/planen_bauen_wohnen/strassenkommission/strassenumbenennung)).

Das belegt einen Verwaltungsablauf. Es belegt weder eine durchgängige automatische Synchronisation noch den Eingang einer bestimmten Meldung beim LVGL.

### Historischer Hinweis: VVLIKA 2001

Die saarländische Verwaltungsvorschrift für das Liegenschaftskataster (VVLIKA, Fassung April 2001) bestimmte unter Ziffer 1.2.6: „Für die Schreibweise von Straßennamen gelten die amtlichen Straßenverzeichnisse.“ Unter Ziffer 2.1.2 nannte sie Mitteilungen der Gemeinden, eigene Feststellungen und Bekanntmachungen als Anlässe der Katasterfortführung ([sekundäre Wiedergabe](https://doczz.net/doc/5881624/vvlika--stand--04-2001-)).

Das stützt die Einschätzung, dass kommunale Straßenverzeichnisse für die Schreibweise den Ausschlag geben, und ist ein wertvoller Hinweis für Altdaten. Ob diese Fassung im heutigen ALKIS-Verfahren noch gilt, ist ungeklärt. Die Quelle ist nur als historischer Beleg zu verwenden.

## Der Informationsfluss und seine Bruchstellen

```mermaid
flowchart TD
    A["Kommunale Entscheidung<br/>(Benennung, Hausnummer, Ortsteil)"] --> B["Kommunales Straßen- und Adressverzeichnis"]
    B --> C["Mitteilung an das LVGL"]
    C --> D["Prüfung und ALKIS-Fortführung"]
    D --> E["Hauskoordinaten Saarland (HK-SL)"]
    D --> F["Bundesweite Hauskoordinaten (HK-DE)"]
    E --> G["Eigener Datenimport"]
    F --> G
    B --> H["Weitere Verwaltungsstellen"]
    H --> I["Wahlen, Gerichte, Fachverfahren"]
    G --> J["Betriebliche Systeme<br/>(GIS, Abrechnung, Auskunft)"]
```

Jeder Übergang kann einen zeitlichen Versatz, eine abweichende Auslegung oder einen Übertragungsfehler verursachen. Zwei amtliche Quellen können deshalb voneinander abweichen, ohne dass eine von beiden fehlerhaft geführt wäre.

## Warum es keine universelle Quelle der Wahrheit gibt

1. **Die Daten entstehen dezentral.** 52 Gemeinden entscheiden jeweils für sich. Das Kataster führt nach.
2. **Selbst ALKIS unterscheidet ortsüblich und amtlich.** Die Objektart `AX_LagebezeichnungMitHausnummer` ist im ALKIS-Objektartenkatalog als *ortsübliche oder amtlich festgesetzte* Benennung definiert. Das Datenmodell garantiert also nicht, dass jede Lagebezeichnung auf einer förmlichen kommunalen Festsetzung beruht. Das ist eine Eigenschaft des Modells und kein nachgewiesener Fehler des LVGL.
3. **Amtliche Daten haben unterschiedliche Stände.** Die bundesweiten Hauskoordinaten werden zweimal jährlich geliefert und erst Monate später zentral bereitgestellt. Eine im Mai korrekt ins Kataster übernommene Umbenennung kann im Juli-Stand von HK-DE noch fehlen.
4. **„Ortsteil“ ist kein eindeutig definiertes Feld.** Gemeindebezirk, Stadtteil, Gemarkung, postalischer Ortsteil, Wahlbezirk und historische Ortslage können sich überschneiden. Zwei verschiedene Zuordnungen desselben Hauses können beide amtlich richtig sein.

Die Punkte 2 und 3 sind in [07 – Kataster und Hauskoordinaten](07-kataster-und-hauskoordinaten.md) ausgeführt, Punkt 4 in [02 – Begriffe und Gebietsgliederungen](02-begriffe-und-gliederungen.md).

## Was daraus für unsere Arbeit folgt

- Das LVGL bleibt die **zentrale technische Referenz** für eine saarlandweite Auswertung: flächendeckend, einheitlich strukturiert, mit Raumbezug.
- Die **fachliche Entscheidungshoheit** liegt je Merkmal bei der zuständigen Stelle. Für Name, Schreibweise, Hausnummer und kommunalen Ortsteil ist das die Gemeinde.
- Wir bewerten deshalb **jedes Merkmal einzeln** und halten fest, auf welchem Nachweis der übernommene Wert beruht.
- Wo keine amtliche Festlegung existiert, treffen wir eine **dokumentierte betriebliche Zuordnung** und weisen sie als solche aus.
- Langfristig entsteht so ein eigener, nachvollziehbar geprüfter Bestand, der amtliche Festlegungen, Katasterstände, historische Varianten und betriebliche Entscheidungen unterscheiden kann.

## Fundstellen

| Thema | Fundstelle |
|---|---|
| Straßenbenennung als Selbstverwaltungsaufgabe und Allgemeinverfügung | [VG des Saarlandes, 3 K 989/18, Rn. 22](https://recht.nulegal.eu/rechtsprechung/vg-saarland-saarlouis/2019-08-09/3-k-989-18) |
| Gemeindebezirke, Ortsräte, Stadtbezirke | [KSVG, vor allem §§ 70, 73 und ab § 77](https://www.saarheim.de/Gesetze/ksvg.htm) |
| Hausnummer | [§ 126 Abs. 3 BauGB](https://www.gesetze-im-internet.de/bbaug/__126.html) |
| Allgemeinverfügung, Bekanntgabe, Wirksamkeit, Berichtigung | [§ 1 SVwVfG](https://www.umwelt-online.de/regelwerk/allgemei/laender/srl/vwvfg25.htm), [§§ 35, 41 bis 43 VwVfG](https://www.gesetze-im-internet.de/vwvfg/BJNR012530976.html) |
| Kataster, Mitwirkung, Fortführung | [SVermKatG, §§ 5, 11 bis 14, 31](https://www.umwelt-online.de/regelwerk/bau/laender/saarland/vermg.htm) |
| Katasterinhalt und Datenübermittlung | [KaInDÜV, §§ 1 und 2](https://www.umwelt-online.de/regelwerk/bau/laender/saarland/kainduev.htm) |
| Bestandsverzeichnisse der Straßen | [Verordnung über die Straßenverzeichnisse und Bestandsverzeichnisse, §§ 2, 4, 6, 10](https://lexaris.eu/book/version/documentflat/head/1371407) |
| Anschriftenregister des Bundes | [§ 13 Abs. 2 BStatG](https://www.gesetze-im-internet.de/bstatg_1987/__13.html) |
| Lagebezeichnung im Katastermodell | [ALKIS-Objektartenkatalog der AdV, Objektart 12002](https://www.adv-online.de/sites/default/files/documents/2026-07/Objektartenkatalog__ALKIS_.html) |
| Zusammenarbeit LVGL und Gemeinden | [LVGL, Hauskoordinaten des Saarlandes](https://www.shop.lvgl.saarland.de/index.php?option=com_virtuemart&view=category&virtuemart_category_id=1063) |
| Üblicher Meldeweg bei Straßenänderungen | [Verwaltungsdaten-Informationsplattform, Liegenschaftskataster](https://www.verwaltungsdaten-informationsplattform.de/register/2) |
| Verfahrensbeispiel einer Stadt | [Saarbrücken, Straßenumbenennung](https://hotspot.saarbruecken.de/leben_in_saarbruecken/planen_bauen_wohnen/strassenkommission/strassenumbenennung) |
| Historische Katastervorschrift | [VVLIKA, Fassung April 2001, Ziff. 1.2.6 und 2.1.2](https://doczz.net/doc/5881624/vvlika--stand--04-2001-) (sekundäre Wiedergabe) |
