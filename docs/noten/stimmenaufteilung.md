[Home](/) > [Notenverwaltung](/noten) >

# Stimmenaufteilung

Die Stimmenaufteilung ist der **automatische Weg, die [Stimmen-PDFs eines Stücks bereitzustellen](/noten/bereitstellen)** (Schritt 3 im [Ablauf](/noten)) – die Alternative zum manuellen Aufteilen mit einem PDF-Programm.

Du hast ein Sammel-PDF – eine Partitur mit allen Einzelstimmen, oder einen Stapel eingescannter Stimmen – und möchtest daraus einzelne, sauber benannte Stimmen-PDFs. Auch mehrere PDFs, die zum selben Stück gehören (z.B. Partitur und Stimmen in getrennten Dateien), kannst du zusammen verarbeiten. Die **Stimmenaufteilung** nimmt dir das ab: Sie liest jede Seite KI-gestützt, erkennt Instrument, Seitenzahl und Mehrfach-Kopien, fügt zusammengehörende Seiten zu einer Stimme zusammen und benennt die Dateien nach deinem Nummernschema. Du prüfst das Resultat und lädst es als ZIP herunter.

!!! warning "Noch in Erprobung"
    Die Stimmenaufteilung steckt noch in der Testphase. Wenn etwas nicht klappt oder eine Stimme falsch aufgeteilt wird, melde es uns bitte an [info@bin-dabei.ch](mailto:info@bin-dabei.ch) – mit Angabe deines **Vereins** und des **Stücktitels**, damit wir es nachvollziehen können.

!!! warning "Kosten"
    Bis **31.12.2026** ist das Noten-KI-Paket (Stimmenaufteilung und [Zuteilungsvorschlag](/noten/stimmen-zuteilen#automatischer-vorschlag)) für deinen Verein **kostenlos**. Ab **1.1.2027** kostet es **CHF 25 pro Jahr inkl. MWST**, darin sind **5'000 gelesene Seiten** pro Jahr enthalten.

    Nutzt dein Verein das Paket schon, läuft es 2027 automatisch weiter. Wer es nicht mehr möchte, kündigt **bis 31.12.2026** per Mail an [info@bin-dabei.ch](mailto:info@bin-dabei.ch).

!!! note "Seitenkontingent"
    Damit die Nutzung fair bleibt, hat jeder Verein ein **Seitenkontingent** pro Zeitraum (je nach Verein pro Tag, Monat oder Jahr – eingestellt durch die bin-dabei-Administration). Oben auf der Seite siehst du, **wie viele Seiten du im laufenden Zeitraum schon verbraucht hast** und **wann das Kontingent zurückgesetzt wird**. Gezählt werden die **gelesenen Seiten** eines Laufs.

    Ist das Kontingent ausgeschöpft, ist der Upload bis zum nächsten Reset gesperrt – du erhältst dann einen entsprechenden Hinweis. Brauchst du mehr, melde dich bei [info@bin-dabei.ch](mailto:info@bin-dabei.ch).

!!! note "Datenschutz: Schweizer KI von Infomaniak"
    Fürs Lesen der Seiten nutzt bin-dabei den KI-Dienst von **[Infomaniak](https://www.infomaniak.com/de/hosting/ai-services)** – das ist bewusst gewählt:

    - Die KI läuft auf einem **quelloffenen (Open-Source-)Modell** – keine Blackbox eines US- oder asiatischen Konzerns.
    - Betrieben wird sie **in der Schweiz**, in Infomaniaks eigenen Rechenzentren – ohne Abhängigkeit von ausländischen Anbietern.
    - Der Dienst ist **datenschutzkonform** nach Schweizer DSG und EU-DSGVO.
    - Die an die KI gesendeten Seiten werden **weder gespeichert noch zum Training** der KI verwendet – «Was du der KI anvertraust, gehört dir» (Infomaniak).
    - Und ökologisch: Der Betrieb läuft mit erneuerbarer Energie, deren Abwärme weiterverwendet wird und im Winter rund 6000 Wohnungen heizt.

!!! note "Voraussetzung"
    Die Stimmenaufteilung muss für deinen Verein freigeschaltet sein (durch die bin-dabei-Administration). Danach findest du sie im Menü unter **«Noten» → «Stimmenaufteilung»**. Zugriff haben nur Bibliothekar:innen und Vereinsadmins.

## 1. PDF(s) hochladen

Ziehe ein oder mehrere PDFs in das Upload-Feld oder wähle sie aus. Alle PDFs, die du in einem Schritt hochlädst, gehören zu **einem Stück** – typisch sind das eine Partitur-Datei und eine Datei mit allen Stimmen, oder auch alles in einem einzigen PDF.

Du musst Titel und Komponist **nicht** vorab eintippen: Sie werden beim Lesen vorgeschlagen und du bestätigst oder korrigierst sie nachher.

## 2. Verarbeitung

Nach dem Hochladen siehst du einen Fortschrittsbalken. Die Verarbeitung läuft im Hintergrund und dauert je nach Umfang ein paar Minuten – jede Seite wird einzeln gelesen. Du kannst die Seite offen lassen; sie aktualisiert sich von selbst und zeigt das Ergebnis, sobald es fertig ist.

!!! tip
    Ein grosses PDF (z.B. 100 Seiten) braucht ein paar Minuten. Das ist normal: Der Lesedienst ist auf rund eine Seite pro Sekunde begrenzt. Du kannst in der Zwischenzeit anderswo weiterarbeiten und später auf die Aufteilung zurückkommen.

## 3. Ergebnis prüfen und korrigieren

Von oben nach unten: zuerst **Stücktitel** und **Komponist**, darunter das **Dateinamen-Muster**, und zuunterst die Tabelle mit allen erkannten Stimmen.

### Stücktitel und Komponist

Oben bestätigst oder korrigierst du **«Stücktitel»** und **«Komponist/Arrangeur»** – sie fliessen in die Dateinamen ein.

### Dateinamen-Muster

Das **Dateinamen-Muster** (direkt unter Titel/Komponist) bestimmt, wie die heruntergeladenen Stimmen-PDFs heissen. Du baust es aus Platzhaltern und freiem Text zusammen:

- `{sortiercode}` – das Sortier-Präfix der Stimme (z.B. `04b`)
- `{komponist}` – Komponist/Arrangeur
- `{titel}` – Stücktitel
- `{instrument}` – Instrumentbezeichnung

Beispiel: `{titel} [{sortiercode} - {instrument}]` ergibt `Beispielstück [04b - Klarinette 2]`. Leere Platzhalter (z.B. ein Stück ohne Komponist) werden samt überflüssiger Trennzeichen automatisch entfernt.

In der Tabelle unten siehst du dann pro Stimme in der Spalte **«Dateiname»** **live**, wie die Datei heissen wird – die Vorschau aktualisiert sich, sobald du das Muster, Titel/Komponist oder eine Zeile änderst.

!!! note "Standard pro Verein"
    Lässt du das Feld leer, gilt das **Standard-Muster deines Vereins** (von einem Vereinsadmin in den Vereinseinstellungen festlegbar). Hier beim Stück überschreibst du es nur für dieses eine Stück.

!!! tip "Fester Text pro Stück – z.B. Signatur"
    Weil das Muster pro Stück anpassbar ist, kannst du auch **festen Text** einbauen, der nur für dieses Stück gilt – etwa eine **Signatur/Archivnummer**: `{sortiercode}_{titel}_{instrument}_MB-1343` ergibt `04b_Beispielstück_Klarinette 2_MB-1343`.

### Die Stimmen-Tabelle

Die Tabelle listet alle erkannten Stimmen:

| Spalte | Bedeutung |
| --- | --- |
| **Übernehmen** | Häkchen entfernen, um eine Stimme **nicht** ins ZIP aufzunehmen. |
| **Sortiercode** | Das Nummern-Präfix der Stimme (z.B. `04b`), aus dem **Benennungsprofil deines Vereins** (von bin-dabei gepflegt). Bestimmt Dateiname und Sortierreihenfolge – pro Zeile frei editierbar, leer lassen heisst «kein Präfix». |
| **Instrument** | Die Stimmenbezeichnung. Editierbar; sie wird in den Dateinamen übernommen. |
| **Seiten** | Welche Seiten des Quell-PDFs zu dieser Stimme gehören. |
| **Kopien** | Wie viele identische Exemplare im PDF gefunden wurden (es wird nur eines extrahiert). |
| **Hinweis** | Automatische Anmerkungen, z.B. «4 copies → kept 1» oder «1 page(s) rotated 180°». |
| **Dateiname** | Live-Vorschau, wie die Datei am Schluss heissen wird (gemäss «Dateinamen-Muster» oben). |
| **Vorschau** | Öffnet die Stimme im **Betrachter**: nach unten scrollen zeigt ihre Seiten, mit **‹ ›** (oder den Pfeiltasten) blätterst du zur vorherigen bzw. nächsten Stimme – ohne die Überprüfung zu verlassen. |

Was die Aufteilung dabei automatisch erledigt:

- **Mehrfach-Kopien** derselben Stimme werden zu einer zusammengefasst (in der Spalte «Kopien» siehst du, wie viele es waren).
- Die **Partitur** wird als eigene Stimme «Partitur» mitgeliefert.
- **Auf dem Kopf stehende Folgeseiten** werden – soweit automatisch erkannt – aufrecht gedreht; kontrolliere im Zweifel kurz die Vorschau.
- **Quer/seitwärts eingescannte Seiten** werden automatisch aufrecht gedreht.
- **A3-Bögen** (gefaltete Stimmen-Hefte mit zwei A4-Seiten pro Blatt) kannst du einfach so hochladen, wie sie aus dem Scanner kommen: Die Blätter werden aufgerichtet, in der Falzmitte in einzelne Seiten getrennt und **leere Rückseiten** weggelassen. Weil beim Broschürendruck aussen die **letzte** neben der **ersten** Seite liegt, bringt die Aufteilung die Seiten anhand der **gedruckten Seitenzahlen** (bzw. der Taktzahlen) in die richtige Lesereihenfolge – in der Spalte «Hinweis» steht dann «pages reordered (booklet)». Konnte die Reihenfolge nicht sicher bestimmt werden, erscheint «page order not verified – please check»: Wirf dann kurz einen Blick in die Vorschau und korrigiere nötigenfalls mit einem PDF-Programm.
- Verlage drucken oft in GROSSBUCHSTABEN – Titel und Stimmennamen werden in normale Schreibweise gebracht.

!!! tip "Falsch getrennte Stimme wieder zusammenführen"
    Liest die KI eine mehrseitige Stimme versehentlich als zwei (z.B. «E Horn 2» und «Eb Horn 2»), gib einfach beiden dasselbe Instrument. Sobald zwei aufeinanderfolgende Zeilen identisch heissen, erscheint ein Häkchen **«↑ mit voriger zusammenführen»** (standardmässig angekreuzt). Beim Herunterladen werden die Teile dann zu **einer** PDF verbunden. Ein Hinweis über der Tabelle erinnert dich daran.

    Das gilt auch, wenn eine **einzelne Seite** fälschlich in eine obere und eine untere Hälfte zerschnitten wurde (passiert manchmal, wenn ein Instrument mitten in der Stimme wechselt): Gib beiden Hälften denselben Namen und führe sie zusammen – sie werden wieder zur **ganzen Originalseite**.

!!! tip "Nicht getrennte Stimmen nachträglich aufteilen"
    Stecken zwei Stimmen in **einer** PDF (z.B. Horn 1 und Horn 2), trennst du sie im **Betrachter**: Zwischen je zwei Seiten steht der Knopf **«✂ Hier trennen»**. Nach einer Rückfrage werden deine Änderungen gespeichert, und der hintere Teil erscheint als **neue Zeile direkt darunter**. Die KI liest dabei seine erste Seite und schlägt Instrument und Nummer vor (das zählt als **eine gelesene Seite**); prüfe den Namen kurz und korrigiere ihn nötigenfalls in der Tabelle. Kann die Seite nicht gelesen werden oder ist das Kontingent aufgebraucht, behält der neue Teil vorerst den bisherigen Namen. Die Seitenzahl im Kopf des Betrachters hilft beim Erkennen: Hat eine Stimme deutlich mehr Seiten als die anderen, stecken oft zwei darin.

### Stimmen ansehen und drehen

Statt jede Stimme einzeln als PDF zu öffnen, prüfst du sie im **Betrachter**: Klick auf **«Vorschau»** in einer Zeile. Nach unten scrollen zeigt alle Seiten dieser Stimme, mit **‹** und **›** – oder den Pfeiltasten – wechselst du zur vorherigen bzw. nächsten Stimme. So gehst du eine Aufteilung in einem Durchgang durch. Mit dem PDF-Symbol öffnest du eine Stimme bei Bedarf weiterhin als Datei.

Liegt eine Stimme **quer** oder steht sie **auf dem Kopf**, drehst du sie gleich hier: Die Knöpfe ↺ ↻ oben drehen die **ganze Stimme**, die kleinen unter jeder Seite nur **diese eine Seite**. Die Drehung wird sofort angezeigt und beim **Speichern** übernommen – die fertigen PDFs sind dann richtig gedreht, egal ob du sie als ZIP herunterlädst oder in den Cloud-Ordner ablegst. Gedrehte Stimmen erkennst du in der Tabelle am Vermerk **↻ gedreht**.

Manche Verlage setzen ein ganzes Stimmenheft **quer** auf die Seite. Erkennt die Aufteilung das, erscheint über der Tabelle ein Hinweis wie «29 von 30 Stimmen liegen vermutlich quer» – mit zwei Knöpfen, die **alle betroffenen Stimmen auf einmal** drehen. Die Richtung wählst du, denn die automatische Erkennung sieht zwar, *dass* eine Seite quer liegt, aber nicht, in welche Richtung sie gedreht werden muss. Betrifft es nur einzelne Stimmen, sind stattdessen diese Zeilen mit **«liegt quer?»** markiert.

### Plausibilitäts-Hinweise

Über der Tabelle können zwei Hinweise erscheinen:

- **«Einige Seiten konnten nicht gelesen werden»** – einzelne Seiten sind beim Lesen ausgefallen (meist vorübergehende Überlastung des Dienstes). Lass die Aufteilung in diesem Fall nochmals laufen.
- **«Einige Seiten sind in keiner Stimme enthalten»** – diese Seiten des Quell-PDFs sind in keiner Stimme gelandet. Bei Titel- oder Leerseiten ist das normal; sonst lohnt sich ein Blick, ob eine Seite verloren ging.

In beiden Hinweisen sind die **Seitenzahlen anklickbar** – ein Klick öffnet die betreffende Quellseite in einem neuen Tab, sodass du gleich siehst, worum es geht (z.B. ob es bloss eine Titelseite war).

## 4. Herunterladen

Zwei Tasten, die **beide zuerst deine Korrekturen speichern**:

- **«Überprüfung speichern»** – speichert die Bearbeitung, ohne herunterzuladen (du kannst später weitermachen).
- **«Speichern & ZIP herunterladen»** – speichert und gibt das ZIP mit allen übernommenen Stimmen aus.

Die Dateien im ZIP heissen nach dem **oben gewählten Dateinamen-Muster** (Standard: `{sortiercode}_{komponist}_{titel}_{instrument}`), sodass sie in deinem Notenarchiv gleich richtig einsortiert sind.

!!! note "Kurz kontrollieren lohnt sich"
    So gut die Erkennung ist – ein kurzer Blick in die Vorschau lohnt sich, bevor du die Stimmen ins Archiv übernimmst. Das gilt besonders bei Scans mit gedrehten oder A3-Seiten (siehe Hinweise in der Tabelle).

## 5. In den Cloud-Ordner ablegen (statt ZIP)

Ist der Noten-Speicher deines Vereins mit **Schreibzugriff** eingerichtet, erscheint unter der Tabelle zusätzlich der Abschnitt **«In den Cloud-Ordner des Vereins ablegen»**. Damit landen die Stimmen in einem Schritt direkt als **neues Stück** in eurem Cloud-Speicher (Dropbox oder OneDrive) – du musst nichts herunterladen und von Hand hochladen.

Du füllst aus:

- **Zielordner** – ein Vorschlag aus Komponist und Titel ist schon eingetragen; du kannst ihn anpassen oder aus den bestehenden Ordnern wählen.
- **Hörbeispiel (optional)** – eine Audiodatei (z.B. MP3), die gleich mit hochgeladen und am Stück verknüpft wird.
- **Kategorien (optional)** – ordne das Stück gleich einer oder mehreren Kategorien zu (Mehrfachauswahl mit gedrückter Ctrl-/Cmd-Taste), dann musst du den Stückeintrag nachher nicht mehr bearbeiten.

Ein Klick auf **«In Cloud-Ordner ablegen»** **speichert – wie der ZIP-Knopf – zuerst deine Korrekturen** und lädt dann die Stimmen im Hintergrund hoch (mit Fortschrittsanzeige). Danach erscheint der Link **«Jetzt Stimmenverteilung öffnen?»**, der dich direkt zur [Stimmen-Zuteilung](/noten/stimmen-zuteilen) des neuen Stücks bringt.

!!! tip "One-Stop-Shop"
    Aufteilen → ablegen → zuteilen in einem Durchgang: Das Stück ist nach dem Ablegen samt Stimmen-PDFs, Hörbeispiel und Kategorien fertig im Archiv – bereit zum Zuteilen an die Mitglieder.

!!! warning "Bestehender Ordner"
    Gibst du den Namen eines **bereits bestehenden** Ordners ein, wirst du gewarnt: Dateien mit gleichem Namen würden überschrieben. Du kannst trotzdem fortfahren (z.B. um Stimmen zu ergänzen) oder einen anderen Namen wählen.

!!! note "Voraussetzung"
    Der Ablege-Schritt erscheint nur, wenn der Noten-Speicher deines Vereins für das **Schreiben** eingerichtet ist. Ist nur Lesezugriff eingerichtet, siehst du wie bisher nur «Speichern» und «ZIP herunterladen». Möchtest du direkt ablegen können, melde dich bei [info@bin-dabei.ch](mailto:info@bin-dabei.ch) – wir verknüpfen euren Speicher einmalig neu mit Schreibrechten.
