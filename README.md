[![IPS-Version](https://img.shields.io/badge/Symcon_Version-8.2+-red.svg)](https://www.symcon.de/service/dokumentation/entwicklerbereich/sdk-tools/sdk-php/)
![Code](https://img.shields.io/badge/Code-PHP-blue.svg)
[![License](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-green.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## Dokumentation

**Inhaltsverzeichnis**

1. [Funktionsumfang](#1-funktionsumfang)
2. [Voraussetzungen](#2-voraussetzungen)
3. [Installation](#3-installation)
4. [Funktionsreferenz](#4-funktionsreferenz)
5. [Konfiguration](#5-konfiguration)
6. [Anhang](#6-anhang)
7. [Versions-Historie](#7-versions-historie)

## 1. Funktionsumfang

Berechnung von täglichen Schaltzeiten.
Die Verwendung von festen Zeit in Ereignissen gibt es unter Umständen ein paar Nachteile:
- bei Verwendung von Astrozeiten (z.B. Sonnenauf- und Untergange) kann es sein, das z.B. im Sommer die morgendliche Aktion sehr früh erfolgt
(weil Sonnenaufgang schon um kurz nach 5 Uhr ist), also vor dem Aufstehen.
- keine Berücksichtigung von Wochenende und Feiertagen

Daher bietet das Modul die Möglichkeit, das etwas besser zu konfigurieren:
- beliebig viele Schaltzeitpunkte pro Tag
- Angabe der zulässigen Grenzen der Schaltzeiten pro Schaltzeitpunkt
- zu jedem Schaltzeitpunkt wird eine Referenzvariable angegeben (z.B. die Variablen aus der _Location_-Instanz)
- optionale Angabe eines Zeitversatzes zu jedem Bereich
- Unterstützung von Wochentagen durch Nutzung eines Wochenplans
- Ermittlung des neuen Zeitpunkts direkt bei Änderung der zugrunde liegenden Referenz-Variablen oder zu einer bestimmten Uhrzeit
- optionale Ermittlung eines zusätzlichen zufälligen Zeitversatzes

Neben der Ermittlung der Schaltzeiten und setzen der Variablen, können
- diese auch in einem beliebigen Datumsformat als String-Variablen abgelegt werden
- Ereignisse angegeben werde, die mit den Schaltzeiten synchronisiert werden
- Aktionen zum Ereigniszeitpunkt ausgelöst werden

## 2. Voraussetzungen

- Symcon ab Version 8.2

Hinweis: Die Statusvariablen werden ausschließlich vom Modul beschrieben; ein `SetValue()` aus eigenen Skripten auf diese Variablen ist nicht möglich (ab Version 2.0).

## 3. Installation

### a. Installation des Moduls

Im [Module Store](https://www.symcon.de/service/dokumentation/komponenten/verwaltungskonsole/module-store/) ist das Modul unter dem Suchbegriff
*Schaltzeiten ermitteln* zu finden.<br>
Alternativ kann das Modul über [Module Control](https://www.symcon.de/service/dokumentation/modulreferenz/module-control/) unter Angabe der URL
`https://github.com/demel42/IPSymconSwitchtimeDetermination.git` installiert werden.

### b. Einrichtung in IPS

- Definition mindestens eines Schaltzeiten-Bereiches unter Angaben einer Bezeichnung (was auch die Bezeichnung der hierzu erzeugten Variablen ist).<br>
- Angabe eines Wochenplans; diese Wochenplan kann über die Aktion _Wochenplan-Ereignis erzeugen_ angelegt werden (Funktion steht nur zur Verfügung, wenn die ID des Ereignisses leer ist).
  Der Wochenplan kann natürlich auch mit mehreren Instanzen geteilt werden, einfach den passenden Plan eintragen.
  ![Wochenplan](docs/img/wochenplan.png?raw=true "Wochenplan")

## 4. Funktionsreferenz

`SwitchtimeDetermination_CheckConditions(bool $force)`<br>
Schaltzeiten neu berechnen, dabei ggfs (_force=true_) ein eventuell heute bereits erfolgter Lauf ignorieren

## 5. Konfiguration

### Schaltzeiten ermitteln (SwitchtimeDetermination)

#### Properties

| Eigenschaft               | Typ     | Standardwert | Beschreibung |
| :------------------------ | :------ | :----------- | :----------- |
| Instanz deaktivieren      | boolean | false        | Instanz temporär deaktivieren |
|                           |         |              | |
| Bereich-Definition        | array   |              | Definition der Schaltzeit-Bereiche |
| ... ID                    | integer |              | Fortlaufende Nummer der Bereiche, nur informativ und wird bei der Darstellung der Instanzseite ermittelt  |
| ... Name                  | string  |              | Bezeichnung des Schaltzeit-Bereichs |
| ... Referenz-Variable     | integer | 0            | Variable vom Typ ~UnixTimestamp _[1]_ |
| ... Zeitversatz           | integer | 0            | Zeitversatz zur Referenz (positiv oder negativ) |
| ... Einheit               | integer | Minuten      | Einheit des Zeitversatzes (Sekunden, Minuten, Stunden) |
| ... Ereignisse            | array   |              | optionale Liste von Ereignissen, die bei Setzen einer Schaltzeit angepasst werden sollen _[2]_ |
| ... Aktionen              | array   |              | optionale Liste von Aktionen, die bei dem Erreichen einer Schaltzeit ausgeführt werden sollen |
|                           |         |              | |
| Wochenplan-Ereignis       | integer | 0            | Wochenplan _[3]_ |
|                           |         |              | |
| zufälliger Zeitversatz    | integer | 0            | Maximaler zusätzlicher zufälliger Zeitversatz in Sekunden, der zu der ermittelten Zeit hinzugefügt wird. |
|                           |         |              | |
| Erkennung von Feiertagen  | integer | 0            | Skript zur Erkennung von Feiertagen (behandeln wie Sonntage) _[4]_ |
|                           |         |              | |
| sofort neu ermitteln      | boolean | true         | Schaltzeiten unverzüglich nach Änderungen neu ermitteln _[5]_ |
|                           | string  | 00:00:00     | Uhrzeit für die zyklische Ermittlung der Schaltzeiten |
|                           |         |              | |
| Format                    | string  |              | Format für die String-Repräsentation _[6]_ |
|                           |         |              | |

_Darstellungen statt Variablenprofilen_ (ab Symcon 9.0): die Variablen mit Standardprofilen (`~UnixTimestamp`) erhalten statt des Variablenprofils eine passende Darstellung.
Voreinstellung: bei einer neu angelegten Instanz Darstellungen, bei bestehenden Instanzen weiterhin Variablenprofile. Eine eigene Darstellung bzw. ein eigenes Profil an einer Variable hat Vorrang. Unter Symcon < 9.0 ist die Einstellung nicht sichtbar.

_[1]_: wird keine Referenzvariable angegeben, wird damit automatisch der Startpunkt der entsprechenden Aktion aus dem Wochenplan genommen - damit
handelt es sich dann also um eine feste Uhrzeit-Angabe. Gibt es heute (bzw. nach Ablauf der heutigen Startzeit auch morgen) keinen Abschnitt für die Aktion im Wochenplan, wird keine Schaltzeit gesetzt (Wert 0, angegebene Ereignisse werden deaktiviert).<br>
Ist eine Referenzvariable angegeben, die nicht (mehr) existiert, meldet die Instanz einen Konfigurationsfehler.

_[2]_: Liste von Ereignissen, die bei Setzen einer Schaltzeit angepasst werden sollen.<br>
Dabei muss es sich um _zyklische Ereignisse_ handeln; _Datumsintervall_ und _Zeitintervall_ sollte auf _einmalig_ stehen. Bei Setzen des korrespondierenden Schaltzeitpunkts
- wird _Datumsintervall_ und _Zeitintervall_ auf _einmalig_ geändert
- ist ein Schaltzeitpunkt vorhanden wird Datum und Zeit gemäß Schaltzeitpunkt gesetzt und das Ereignis auf _aktiv_ gesetzt
- ist kein Schaltzeitpunkt vorhanden (weil z.B. der Wochenplan inaktiv ist) wird das Ereignis auf _inaktiv_ gesetzt

_[3]_: der Wochenplan muss den Bereich _Ruhephase_ mit der ID 0 enthalten sowie für jeden Bereich eine Aktion mit der ID ab 1 (entsprechend der Position in der Tabelle).<br>
Im Plan wird dann für jede Aktion der Bereich definiert, innerhalb dessen eine gültige Schaltzeit liegen darf; werden die Grenzen verletzt wird der jeweilige
Grenzwert (also die Anfangs- bzw Endezeit) verwendet, damit ist die Schaltzeit immer innerhalb des angegebenen Bereichs.
Die anderen Zeiträume im Wochenplan sind durch die _Ruhephase_ zu belegen.

_[4]_: Beispiel-Script siehe [docs/retrieve_holidays.php](docs/retrieve_holidays.php)<br>
Das Ergebnis wird je Tag zwischengespeichert (bis zum Speichern der Konfiguration bzw. einem Neustart), das Script wird also pro Tag nur einmal aufgerufen.<br>
Übergeben wird als _TSTAMP_ der zu prüfenden Zeitpunkt; der Rückgabewert ist im positiven Fall entweder _"true"_, _true_ oder der Name des Feiertags, andernfalls
"false", _false_ oder ein Leerstring.

_[5]_: ist der Schalter aktiv, werden die Schaltzeiten neu ermitteln, sobald sich ein Referenzwert ändert oder den Wochenplan angepasst wird.<br>
Dabei gibt es noch eine Besonderheit: in manchen Module werden nur Uhrzeiten verwendet, nicht ein Zeitstempel; das kann u.U. zu doppelter Auslösung führen.
Z.b. Astro-basierten Zeiten können sich so ändern, das bei Auslösen des ersten Zeitpunkts der nächste Zeitpunkt nicht nur gemäß Zeitstempeln sondern auch
nach Uhrzeit in der Zukunft liegt (im Herbst ist der Sonnenaufgang jeden Tag um bis zu 2 min später - damit könnte, wenn nur die Uhrzeit betrachtet wird, der Schaltvorgang am gleichen
Tage zweifach stattfinden).
Daher wird die Variable-Veränderung solange verzögert, bis die Uhrzeit in der Vergangenheit liegt.
Zusätzlich bzw wenn der Schalter inaktiv ist, wird die Neuermittlung der Schaltzeitpunkte zu der angegebenen Uhrzeit durchgeführt.

_[6]_: hiermit kann für jede Zeitstempel-Variable eine Zusatz-Variable erzeugt werden, die den Zeitstempel formatiert enthält,
unterstützte Formate siehe [hier](https://www.php.net/manual/de/datetime.format.php).
Beispiel: mit der Formatangabe `H:i` wird die Uhrzeit des Zeitstempels als _hh:mm_ in einer zusätzlichen String-Variable abgelegt.

Im Panel _Protokollierung und Debug_ stehen die Schaltflächen _Modul-Informationen_ und _Ressourcenverbrauch_.

#### Aktionen

| Bezeichnung                                  | Beschreibung |
| :------------------------------------------- | :----------- |
| Wochenplan-Ereignis erzeugen                 | Wochenplan passend zu den definierten Schaltzeit-Bereichen unterhalb der Instanz anlegen |
| Bedingungen prüfen                           | Bedingungen prüfen und ggfs Variablen der Schaltzeiten anpassen |
| Bedingungen prüfen, heutigen Lauf ignorieren | Bedingungen prüfen und ggfs Variablen der Schaltzeiten anpassen, dabei wird ein eventuell heute bereits erfolgter Lauf ignoriert  |

### Variablenprofile

Es werden keine Variablenprofile angelegt.

## 6. Anhang

### GUIDs
- Modul: `{0C1859DD-4610-4990-D3D9-6A6F058F4102}`
- Instanzen:
  - SwitchtimeDetermination: `{A7DF41FE-B7D0-391E-5D9C-10F3659F06AC}`
- Nachrichten:

### Quellen

## 7. Versions-Historie

Siehe [CHANGELOG.md](CHANGELOG.md).
