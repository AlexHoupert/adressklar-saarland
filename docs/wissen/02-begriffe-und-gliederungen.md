# Begriffe und Gebietsgliederungen

Stand: 9. Dezember 2026

Viele Widersprüche zwischen Adressquellen sind keine Fehler, sondern Folge davon, dass dasselbe Wort verschiedene Dinge bezeichnet. Dieses Dokument legt fest, was wir mit den wichtigsten Begriffen meinen, und erklärt die Gebietsgliederungen, die im Saarland nebeneinander bestehen.

## Vier Dinge, die getrennt gezählt werden

| Begriff | Was es ist | Typische Kennung |
|---|---|---|
| **Straßeneintrag** | Eine Zeile in einem Verzeichnis: ein benannter Verkehrsweg, ein Platz oder ein Teilstück | Straßenschlüssel der Gemeinde |
| **Amtliche Hausnummer** | Die von der Gemeinde festgesetzte Nummer eines Grundstücks, im Kataster als Lagebezeichnung und Hauskoordinate geführt | Objektkennung der Hauskoordinate |
| **Gebäude** | Das Bauwerk im Liegenschaftskataster mit Umring und Funktion | ALKIS-Objektkennung des Gebäudes |
| **Anschlussobjekt** | Das Objekt, an dem ein Netzanschluss hängt, im System des Netzbetreibers | Objekt-ID des Betreibers |

Eine Zeile „Straße X, 1 Haus“ kann ein Straßeneintrag ohne Haus sein. Zwei Zeilen mit je 20 Anschlüssen können dieselben 20 Anschlüsse meinen. Mehrere Anschlussobjekte können dieselbe Anschrift nutzen, und ein Gebäude kann ohne Hausnummer geführt sein. Für jede Zählung ist deshalb die Kennung der gezählten Sache zu verwenden. Eine Hauskoordinaten-Kennung bezeichnet einen Datensatz und kein Gebäude.

## Die Bestandteile einer Adresse

| Bestandteil | Festgelegt durch | Anmerkung |
|---|---|---|
| Gemeinde | Landesrecht (Gemeindegebiet) | Eindeutig über den Amtlichen Gemeindeschlüssel. Das Saarland hat 52 Gemeinden. |
| Ortsteil | Je nach Bedeutung verschiedene Stellen | Siehe nächsten Abschnitt. |
| Straßenname | Gemeinde | Die amtliche Zeichenfolge einschließlich Bindestrichen, Leerzeichen und ß. |
| Hausnummer | Gemeinde | Zahl. |
| Hausnummernzusatz | Gemeinde | Buchstabe oder weiterer Zusatz. `12` und `12a` sind verschiedene Adressen. |
| Postleitzahl, postalischer Ort | Postdienstleister | Dient der Zustellung. Eine Postleitzahl kann über Gemeindegrenzen reichen. |

Die Gemeindezugehörigkeit eines Objekts an der Grenze lässt sich nur über die Lage belegen. Postleitzahl und Ortsname sind Suchfilter und kein Lagebeleg.

## Was „Ortsteil“ alles bedeuten kann

Im Saarland bestehen mindestens die folgenden Gliederungen nebeneinander. Sie haben verschiedene Urheber, verschiedene Zwecke und häufig verschiedene Grenzen.

| Gliederung | Wer legt sie fest | Wozu sie dient | Wo sie uns begegnet |
|---|---|---|---|
| **Gemeindebezirk** | Gemeinde durch Satzung nach § 70 KSVG | Kommunale Selbstverwaltung; kann einen Ortsrat haben | Hauptsatzung, Bekanntmachungen |
| **Stadtbezirk** | Landeshauptstadt nach den Sonderregeln ab § 77 KSVG | Bezirksverwaltung in Saarbrücken | Stadtbezirkssatzung mit Karte |
| **Stadtteil oder Ortsteil der kommunalen Adressführung** | Gemeinde, in ihrem Straßen- und Adressverzeichnis | Zuordnung der Straße oder einzelner Hausnummern | Kommunales Straßenverzeichnis, Einrichtungslisten |
| **Stadtviertel, Distrikt, Ortslage, Wohnplatz** | Gemeinde oder Sprachgebrauch | Feinere Orientierung unterhalb des Stadtteils | Stadtpläne, Websites, Altdaten |
| **Gemeindeteil im Kataster** | LVGL | Ergänzung der Lagebezeichnung; je Hauspunkt nach der Lage vergeben | Feld `OTT` der Hauskoordinaten, Schlüsseldatei |
| **Gemarkung** | LVGL | Ordnungseinheit des Katasters für Flurstücke | Flurstückskennzeichen, ALKIS |
| **Postalischer Ortsteil** | Postdienstleister | Zustellung | Feld `postott` in HK-DE |
| **Wahlbezirk, Wahlbereich** | Gemeinde als Wahlbehörde, je Wahl | Organisation der Wahl | Wahlbekanntmachung |
| **Statistischer Bezirk** | Gemeinde oder Statistikamt | Auswertung | Statistische Veröffentlichungen |
| **Zuständigkeitsbezirk** | Gericht oder Behörde | Örtliche Zuständigkeit | Gerichtsvollzieher-Straßenverzeichnis |
| **Historische Ortslage, Altgemeinde** | Geschichte; frühere Gemeinden vor der Gebietsreform 1974 | Herkunft von Namen | Altdaten, Sprachgebrauch |

### Was daraus folgt

- **Zwei verschiedene Zuordnungen können beide amtlich richtig sein.** Nach der Saarbrücker Stadtbezirkssatzung gehört der Universitätsbereich des Stadtteils Dudweiler zum Stadtbezirk Mitte ([§ 1 der Stadtbezirkssatzung samt Karte](https://www.saarbruecken.de/media/download-53970ffab3d9a)). „Stadtteil Dudweiler“ und „Stadtbezirk Mitte“ treffen für denselben Ort gleichzeitig zu. Vor jedem Vergleich ist festzulegen, welche Gebietsebene verglichen wird.
- **Ein Wahlbezirk ist kein Stadtteil.** In Sulzbach umfassen die Wahlbezirke 07 bis 09 die Stadtteile Altenwald und Schnappach gemeinsam. Der Wahlbezirk grenzt die Zuordnung ein, entscheidet sie aber nicht. Die Zuordnung Wahlbezirk zu Stadtteil steht im Ratsbeschluss zu den Wahlbereichen und ist für jedes Wahljahr neu zu prüfen.
- **Eine Gemarkung ist kein Ortsteil.** Gemarkungen dienen der Grundstücksordnung. Ihre Grenzen können von den heutigen Ortsteilen abweichen, und das Verhältnis ist nicht eins zu eins. Beispiel: Keuchingen ist eine Gemarkung innerhalb des Gemeindebezirks Mettlach.
- **Der Gemeindeteil im Kataster gilt je Hauspunkt, nicht je Straße.** Das LVGL ordnet jedes Haus nach seiner Lage zu. Die Gemeinde ordnet oft die ganze Straße einem Stadtteil zu. Beides widerspricht sich nicht; es sind verschiedene Aussagen.
- **Nicht jede Gemeinde hat eine förmliche Einteilung.** § 70 KSVG ist eine Kann-Vorschrift. Fehlt eine amtliche Zuordnung, braucht es eine dokumentierte betriebliche Regel (siehe [04](04-richtigkeit-und-entscheidungsregeln.md)).

### Welche Ebene wir als „kanonischen Ortsteil“ führen

Unser Ortsteilregister führt je Gemeinde die Bezeichnungen, die die Gemeinde selbst für ihre heutigen Ortsteile verwendet. Ein kanonischer Ortsteil benötigt eine direkte kommunale Quelle. Alle anderen Namen werden als Beziehung zu einem kanonischen Ortsteil geführt und nicht stillschweigend gleichgesetzt.

| Beziehungsart | Bedeutung | Beispiel |
|---|---|---|
| Schreibvariante | Andere Schreibweise desselben Namens | `Neunkirchen - Nahe` für Neunkirchen/Nahe |
| Gemeindezusatz | Der Name trägt die Gemeinde als Präfix, Suffix oder Klammer | `Limbach - Kirkel` für Limbach |
| Kernort | Gemeindename oder Kernstadtform für den Kernort | `Blieskastel` für Blieskastel-Mitte |
| Kurzname | Kurz- oder Teilname eines Doppelnamens | `Bubach` für Bubach-Calmesweiler in Eppelborn |
| Historisch | Früherer Name desselben Ortsteils | `Hermann-Röchling-Höhe` für Röchlinghöhe |
| Ortslage (Untergliederung) | Ortslage, Siedlung oder Altgemeinde innerhalb eines Ortsteils | `Lautzkirchen` in Blieskastel-Mitte |
| Gemarkung | Katasterbezirk mit Bezug zu einem Ortsteil | `Keuchingen` in Mettlach |
| Mehrdeutig | Name ohne eindeutigen heutigen Zielortsteil; wird erklärt, aber nie automatisch aufgelöst | `Malstatt-Burbach` (heute getrennt), `Beeden-Schwarzenbach` (zwei Gemeindebezirke) |

Zwei Grundsätze gelten dabei:

1. **Untergliederung ist keine Gleichheit.** Eine Ortslage liegt *in* einem Ortsteil. Wer sie für den Abgleich auf den Ortsteil abbildet, muss die Art der Beziehung behalten, sonst geht verloren, warum aufgelöst wurde.
2. **Derselbe Name kann in mehreren Gemeinden etwas anderes sein.** `Bubach` ist ein Kurzname in Eppelborn und ein eigenständiger Ortsteil in St. Wendel. Ortsteilnamen sind nur zusammen mit der Gemeinde eindeutig.

## Straßen und Ortsteile

Eine Straße gehört nicht immer zu genau einem Ortsteil. Wir unterscheiden vier Lagen:

| Lage | Beschreibung | Folge für die Daten |
|---|---|---|
| **Eine Straße, ein Ortsteil** | Der Normalfall | Eine Zeile. |
| **Eine Straße, nach Hausnummern geteilt** | Die Gemeinde ordnet Hausnummernbereiche, oft getrennt nach Straßenseite, verschiedenen Stadtteilen zu | Eine Straßenidentität mit mehreren Ortsteilbeziehungen und je Beziehung einem Hausnummernbereich. |
| **Eine Straße, kommunal ein Stadtteil, im Kataster nach Lage geteilt** | Die Gemeinde führt die ganze Straße in einem Stadtteil; einzelne Hauspunkte liegen im Kataster im Nachbargemeindeteil | Für den Stadtteil der Straße gilt die kommunale Zuordnung. Der Gemeindeteil des Katasters bleibt der Lagebezug des einzelnen Hauses und wird als Hinweis geführt. |
| **Gleichnamige, räumlich getrennte Straßen** | Zwei verschiedene Straßen mit demselben Namen in verschiedenen Ortsteilen derselben Gemeinde | Zwei Straßenidentitäten. Der Ortsteil ist Teil der Identität. |

Teilen sich zwei Ortsteilzeilen einen Straßenschlüssel, wird zuerst nach Hausnummernbereich und Straßenseite gesucht. Zählwerte einer Straße mit zwei Ortsteilzeilen werden weder addiert noch in beiden Zeilen gezeigt, solange die Trennung nicht gesichert ist.

Ein **Hausnummernbereich** beantwortet, wohin eine *existierende* Nummer gehört. Er belegt keine lückenlose Bebauung. Aus „ungerade 1 bis 121“ folgt nicht, dass es die Nummer 43 gibt.

## Arten von Straßeneinträgen

Nicht jede Zeile eines Straßenverzeichnisses ist eine Adressstraße. Die Prüfung von Sulzbach hat folgende Arten getrennt, die wir als Arbeitsklassifikation verwenden:

| Art | Beschreibung | Behandlung |
|---|---|---|
| **Adressstraße** | Benannte Straße, an der Hausnummern vergeben sind oder vergeben werden können | In den Adressstamm. |
| **Weg, Platz, Objekt** | Benannter Weg, Platz, Zufahrt oder Name einer Einrichtung ohne belegte eigene Gebäudeanschrift | Gesondert führen. Nicht als Adressstraße in andere Systeme übernehmen. |
| **Teilstück, Abschnitt** | Verzeichniszeile für einen Abschnitt einer Straße, etwa „von … bis …“ | Gehört zur Straße; keine eigene Straße. |
| **Altname** | Früherer Name einer umbenannten Straße | Als Verweis auf den geltenden Namen führen und für die Suche erhalten. |
| **Streckennummer** | Autobahn, Bundes- oder Landstraße als Verkehrsachse, etwa A 623 oder L 126 | Im Netz führen. Eine örtliche Anschrift ergibt sich nur am konkreten Abschnitt. |
| **Technischer Eintrag** | Platzhalter eines Systems, etwa ein Eintrag „Weg“ ohne Namen oder ein Migrationsrest | Bis zur Objektklärung aus der Adressauswahl zurückstellen; Verknüpfungen erhalten. |

Die Existenz einer benannten Fläche und die Existenz einer Gebäudeadresse sind getrennt zu bewerten. Ein Platz kann amtlich benannt sein, ohne dass an ihm Hausnummern vergeben sind. Der Name einer Einrichtung oder ihrer Zufahrt begründet keine weitere Adressstraße.

Diese Arbeitsklassifikation ist von der **straßenrechtlichen Einteilung** zu unterscheiden. Die saarländische Verordnung über die Straßenverzeichnisse und Bestandsverzeichnisse kennt Landstraßen I. Ordnung, Landstraßen II. Ordnung, Gemeindestraßen und sonstige öffentliche Straßen (§ 4 Abs. 1). Sie sagt, wer die Straße trägt und in welchem Verzeichnis sie steht. Ob an ihr Hausnummern vergeben sind, ergibt sich daraus nicht: Eine Landstraße trägt innerorts meist einen Straßennamen mit Hausnummern.

Die landesweite Straßenliste bestimmt die Art nach einer festen Regel: Eine Straße mit mindestens einem Haus ist eine Adressstraße, auch ein Platz mit Hausnummern. Ohne Haus entscheidet die Darstellung im Basis-DLM zwischen Straße ohne Hausnummer, Weg und Platz. Die straßenrechtliche Einteilung führt die Liste als eigenes Merkmal „Widmung“ neben der Art (siehe [09 – Die landesweite Straßenliste](09-landesweite-strassenliste.md#die-art-eines-eintrags)). Teilstücke, Altnamen und technische Einträge kommen im Kataster nicht vor; sie entstehen erst beim Vergleich mit weiteren Verzeichnissen.

## Schlüssel

| Schlüssel | Aufbau | Beispiel | Anmerkung |
|---|---|---|---|
| Amtlicher Gemeindeschlüssel (AGS) | Land, Regierungsbezirk, Kreis, Gemeinde; acht Stellen | `10041518` Sulzbach/Saar | Im Saarland ist der Regierungsbezirk `0`. |
| Gemeindeteilschlüssel | Vier Stellen, je Gemeinde | `0010` | Feld `OTT` in HK-SL und in der Schlüsseldatei. Schlüssel, kein Name. Der offene Geoportal-Dienst liefert nur die letzten drei Stellen (`010`). |
| Straßenschlüssel | Fünf Stellen, je Gemeinde | `13650` Marktstraße in Sulzbach | Feld `SSS`. Derselbe Schlüssel steht im kommunalen Verzeichnis und im Kataster. |
| Gemarkungsschlüssel | Sechs Stellen | `105090` Gemarkung Sulzbach | Teil des Flurstückskennzeichens. |
| Flurstückskennzeichen | Gemarkung (6 Stellen), Flur (3), Zähler (5), Nenner (4), zwei Füllzeichen | `105090` + `001` + Zähler + Nenner + `__` | Eindeutig je Flurstück. |
| ALKIS-Objektkennung | Kennung je Objekt, 16 Zeichen | beginnt im Saarland mit `DESLALKI` | Eigene Kennungen für Gebäude, Flurstück und Hauskoordinate. |

Regeln für den Umgang:

- **Schlüssel sind Text.** Führende Nullen gehören dazu. Wer `0010` als Zahl einliest, verliert den Schlüssel.
- **Straßenschlüssel überdauern Umbenennungen.** Die Grundreihe einer Ortslage ist häufig alphabetisch vergeben; später benannte Straßen sind hinten angefügt. Steht ein Name an der falschen Stelle der Reihe, hieß die Straße früher anders. Eine Lücke deutet auf einen aufgegebenen Namen.
- **Fremde Schlüssel nicht gleichsetzen.** Betriebliche Systeme haben eigene Straßen- und Objektschlüssel. Sie werden nur über eine bestätigte Zuordnungstabelle mit dem amtlichen Schlüssel verbunden. Gleiche Nummern in verschiedenen Systemen sind keine Identität.
- **Derselbe Schlüssel in zwei Ortsteilzeilen** ist ein Hinweis auf eine geteilte Straße oder auf eine abweichende Zuordnung in einer Quelle.

## Schreibweise

| Begriff | Bedeutung |
|---|---|
| **Amtliche Schreibweise** | Die Zeichenfolge der wirksamen Benennung oder Berichtigung. Sie wird unverändert gespeichert. |
| **Suchschlüssel** | Eine vereinheitlichte Form nur für das Auffinden von Kandidaten. Er ersetzt die amtliche Schreibweise nie. |
| **Schreibvariante** | Eine in einer Quelle beobachtete abweichende Schreibung derselben Straße. Wird für die Suche erhalten. |
| **Altname** | Ein früher gültiger Name. Wird mit Gültigkeitsende geführt. |

Für die Kandidatensuche dürfen Großschreibung, Leerraum, Bindestrichvarianten und Abkürzungen wie „Str.“ oder „St.“ vereinheitlicht werden. Dabei gelten Grenzen:

- **Bedeutungstragende Bestandteile bleiben.** „Am“, „An der“, „Oberer“, „Unterer“ und römische Ordnungszahlen können verschiedene Straßen unterscheiden.
- **Kollisionen brauchen eine Einzelprüfung.** Nach Vereinheitlichung von ß und ss fallen „Masse“ und „Maße“ zusammen.
- **Schreibregeln dienen nur der Fehlersuche.** Welche Form amtlich ist, entscheidet die Benennung der Gemeinde und keine Rechtschreibregel.
- **Hausnummernzusätze bleiben erhalten.** `218 A` und `218a` sind derselbe Suchkandidat. Ein Treffer für Haus 218 ohne Zusatz ist das nicht.

## Entscheidungsstatus

Je Merkmal einer Adresse vergeben wir einen von vier Status: *amtlich bestätigt*, *plausibel*, *betrieblich festgelegt*, *offen*. Die Definitionen und Folgen stehen in [04 – Richtigkeit und Entscheidungsregeln](04-richtigkeit-und-entscheidungsregeln.md#entscheidungsstatus-je-merkmal).

## Qualitätsstufen der Hauskoordinaten

`A` steht für einen Punkt in der erfassten Gebäudegeometrie, `B` für einen Punkt im Flurstück, `C` für eine katasterinterne Nummer. Im Saarland bedeutet `C` zusammen mit der Hausnummer `00` einen Straßeneintrag ohne Haus. Einzelheiten in [07 – Kataster und Hauskoordinaten](07-kataster-und-hauskoordinaten.md#qualitätsangaben-und-der-sonderfall-00).
