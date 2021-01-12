# 1.1 Administrationsbereich öffnen
Für Nutzer mit Administratorenrechten besteht nach dem Login die Möglichkeit in den Administrationsbereich zu wechseln. In diesem können die in diesem
Kapitel beschriebenen Schritte durchgeführt werden.

>![Administrationsbereich öffnen](https://tutorials.etrax.at/github_wiki_grafiken/1_1_Administrationsbereich.png)
>
>(1) Menü öffnen <br/>(2) Administrationsbereich öffnen

# 1.2 Einstellungen der Organisation

Für jede Organisation müssen einige grundlegende Informationen im System
hinterlegt und festgelegt werden:

## 1.2.1 Allgemeine Informationen

Feld | Beschreibung
-----|-------------
**Bezeichnung** | Vollständiger Name der Organisation \*
**Kürzel** | Abkürzung der Organisation - dieses sollte sinnvoll gewählt werden, da dieses in vielen Auswahllisten aufscheint (z.B. Login, Organisationsfreigabe, …)
**Anschrift** | Postanschrift der Organisation \*
**Notrufnummer** | Wird eine Notrufnummer angegeben, wird diese auf den Handzetteln derVermissten Person als Information ausgedruckt \*
**Land und Bundesland** | Diese werden einerseits für die Sortierung der Organisationen für die  Organisationsfreigabe benötigt, andererseits schränkt sie das verfügbare Kartenmaterial im Punkt  Auswahl Kartenmaterial ein.
**Land und Bundesland** | Diese werden einerseits für die Sortierung der Organisationen für die Organisationsfreigabe benötigt, andererseits schränkt sie das verfügbare Kartenmaterial im Punkt  Auswahl Kartenmaterial ein.
**Ansprechperson** |Hauptansprechperson der Organisation
**Datenschutzbeauftragter** | Name, Adresse und Kontaktdaten des Datenschutzbeauftragten der Organisation. Diese Informationen scheinen auch nach Login im Punkt Datenschutzinfo für die jeweilige Organisation auf.
**Administrator**|Name, Adresse und Kontaktdaten des Administrators (Hauptnutzers) der Organisation.

\* Diese Punkte werden auch im Rahmen der Einsatzdokumentation benötigt.

## 1.2.2 Technische Informationen
Feld | Beschreibung
-----|-------------
**Organisations-ID** | Einzigartige ID je Organisation. Diese wird vom System automatisch vergeben.
**Organisations Token** | Dieser Token wird für die BOS Schnittstelle benötigt. Er wird vom System automatisch vergeben.
**User Sync eingerichtet** | Für den Fall, dass die Userdaten synchronisiert werden (individuelle Programmierung vorausgesetzt), wird durch diese Checkbox das Bearbeiten und Hinzufügen von Usern (vgl. Userverwaltung) deaktiviert.
**Software-Lizenzen** | Hier wird angezeigt für welche Datenbanken (=Installationen) bis zu welchem Stichtag eine Nutzung des Systems möglich ist. Dadurch ist es möglich in etwaigen Nutzungsverträgen hinterlegte Fristen abzubilden.

## 1.2.3 Organisationsfreigabe
Jede Organisation muss explizit festlegen, mit welcher der im System vorhandenen Organisationen sie zusammenarbeiten möchte. Die jeweilige Organisation erhält dann Leserechte für ausgewählte Mitgliederdaten (Name, Funktion, Zusatzausbildungen, ...). Anhand der Farbe der Doppelpfeile lässt sich erkennen, ob keine (grau), einseitige (blau bzw. rot) oder wechselseitige (grün) Freigabe zur Zusammenarbeit besteht.
Organisationen mit wechselseitiger Freigabe können beim Anlegen eines neuen Einsatzes auch als Primärorganisation angelegt werden.

## 1.2.4 Organisationslogo
Das Logo wird für den Einsatzbericht (vgl. 2.13 Einsatzdokumentation drucken ) benötigt und den Mitgliedern nach Login in der App angezeigt (vgl. 3.3.2 Einsatzwahl ). Die Auflösung muss 1200x1200px betragen. Als Format ist JPEG oder PNG zulässig.

##1.2.5 Beschreibung der Sucharten
In der Einsatzplanung können vier unterschiedliche Arten von Sucharten - Wegsuche, Flächensuche, Punktsuche, Mantrailing - unterschieden werden. Für jede dieser Sucharten ist es möglich, eine Beschreibung der Suchart anzulegen, welche dann auf der zweiten Seite des PDFs der Suchgebietskarten abgedruckt wird. Arbeiten mehrere Organisationen bei einem Einsatz zusammen, wird immer der Beschreibungstext der Primärorganisation abgedruckt.

## 1.2.6 Statusliste
In **eTrax | rescue** werden 15 Statusmeldungen unterstützt, welche mittels App übermittelt werden können. Sollte die Organisation die BOS-Schnittstelle nützen und eigene Statusmeldungen nützen ist es in dieser Tabelle möglich einzutragen, welcher übermittelte Text welchen Status in **eTrax |rescue** triggern soll. Dabei ist auf exakte Schreibweise zu achten. Sonderzeichen werden grundsätzlich nicht empfohlen.
Feld | Beschreibung
-----|-------------
**Schnittstellen Text** | Jener Wert, der bei Verwendung der BOS-Schnittstelle für den jeweiligen Status übergeben wird.
**Verfügbarkeit** | Legt fest, ob dieser Status in der **eTrax  rescue App** verfügbar ist.
**Tracking** | Legt fest, ob und mit welcher Genauigkeit das Tracking in der **eTrax  rescue App** bei diesem Status aktiviert ist. Generell ist zu beachten, dass höhere Genauigkeiten potentiell zu einem höheren Stromverbrauch am Endgerät führen. <br/>**Kein Tracking:** Es werden keine Positionsdaten geschrieben. Es ist der logische Wert wenn ein Status nicht verfügbar ist.<br/>**+- 10km**<br/>**+- 100m**<br/>**+- 3m:** Sollen Usertracks im Suchgebiet aufgezeichnet werden, ist unbedingt dieser Wert zu empfehlen.<br/>Empfohlene Einstellungen für die Genauigkeit, sind in der Tabelle unterhalb angeführt.
**Dokumentieren** | Legt fest, ob die Übermittlung dieses Status im Ereignisprotokoll geschrieben wird. Die Dokumentation ist nur möglich, wenn der Status auch verfügbar ist.

![Empfehlungen für die Tracking Genauigkeit](https://tutorials.etrax.at/github_wiki_grafiken/1_2_6_Trackinggenauigkeit.png)