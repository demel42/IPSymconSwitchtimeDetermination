# Versions-Historie

- 2.0.1 @ 23.12.2026 15:23
  - Änderung: Schaltflächen _Modul-Informationen_ und _Ressourcenverbrauch_ im neuen Panel „Protokollierung und Debug“ statt im Experten-Bereich
  - interne Änderungen
    - Übersetzungsdateien: eindeutige Gliederungs-Marker (gültiges JSON)
  - update submodule CommonStubs
    - Panel „Protokollierung und Debug“ mit Modul-Informationen/Ressourcenverbrauch, verdeckte Felder mit _einblenden_, Zuordnung des WebHooks prüfbar, Datenfluss-Helfer, Listen im Formular (Referenzen, Ressourcenverbrauch) 5 bis 20 Zeilen hoch

- 2.0 @ 19.12.2026 14:17
  - Änderung: Umstellung auf die Basisklasse `IPSModuleStrict`
    - die Statusvariablen sind schreibgeschützt, `SetValue()` aus eigenen Skripten ist nicht mehr möglich
  - Änderung: Mindestversion Symcon 8.2
  - interne Änderungen
  - update submodule CommonStubs
    - Unterstützung von `IPSModuleStrict`

- 1.11 @ 18.12.2026 15:11
  - Neu: optional Darstellungen statt Variablenprofilen für die Variablen mit Standardprofilen (ab Symcon 9.0; Voreinstellung bei neuen Instanzen)
  - Änderung: Konfigurationsformular: Modul-Informationen und Ressourcenverbrauch im Experten-Bereich, Version in der Kopfzeile
  - Änderung: Mindestversion Symcon 8.0
  - update submodule CommonStubs
    - Darstellungen statt Variablenprofilen
    - Formular: Panel „Protokollierung und Debug“, Modul-Informationen als Dialog und auch im Debug
    - bestehende Instanzen behalten beim Update die Variablenprofile (über `Migrate()`)

- 1.10.1 @ 10.12.2026 08:55
  - Fix: bei deaktivierter Instanz wurden beim Systemstart trotzdem die Bedingungen geprüft
  - Fix: Aktionen konnten ausfallen, wenn zum Schaltzeitpunkt gerade eine Neuberechnung lief (z. B. Aufruf des Feiertags-Scripts); die Ausführung wird nun wiederholt und eine Schaltzeit nicht doppelt ausgeführt
  - Fix: Aktionen werden außerhalb der internen Sperre ausgeführt, lange laufende Aktionen blockieren keine Neuberechnung mehr
  - Fix: Bereich ohne Referenzvariable, für den der Wochenplan heute/morgen keinen Abschnitt hat, schaltete um 00:00 Uhr; nun wird keine Schaltzeit gesetzt
  - Fix: gelöschter Wochenplan bzw. leere Aktion führten zu Fehlern
  - Fix: die seit 1.4 nicht mehr benutzte alte Aktionsliste wird beim Modul-Update geleert (mit Hinweis)
  - Änderung: das Ergebnis des Feiertags-Scripts wird je Tag zwischengespeichert
  - Änderung: eine nicht (mehr) existierende Referenzvariable wird als Konfigurationsfehler gemeldet
  - Fix: Übersetzungen der Konfigurationsprüfung, README (Einheit des Zeitversatzes, Tippfehler)
  - Änderung: Felder "Wochenplan-Ereignis" und "Skript zur Erkennung von Feiertagen" im Konfigurationsformular breiter
  - Änderung: Versions-Historie aus dem README in CHANGELOG.md ausgelagert
  - interne Änderungen
    - GitHub-Action (Style-Check) entfernt
    - Build-Nummer in library.json fortlaufend (Anzahl der Commits)
  - update submodule CommonStubs
    - GetArrayElem() korrigiert
    - neu: GetOAuthState(), CheckOAuthState(), ClearOAuthState()
    - neu: MaskSecrets() inkl. optional unmaskierter Ausgabe im Debug
    - neu: UnregisterOAuth(), Fix UnregisterHook()

- 1.10 @ 11.05.2026 15:02
  - Fix: Änderung von deprecated php code
  - update submodule CommonStubs

- 1.9 @ 02.01.2025 14:28
  - interne Änderung
  - update submodule CommonStubs

- 1.8 @ 06.02.2024 09:46
  - Verbesserung: Angleichung interner Bibliotheken anlässlich IPS 7
  - update submodule CommonStubs

- 1.7 @ 03.11.2023 11:06
  - Neu: Ermittlung von Speicherbedarf und Laufzeit (aktuell und für 31 Tage) und Anzeige im Panel "Information"
  - update submodule CommonStubs

- 1.6 @ 04.07.2023 14:44
  - Vorbereitung auf IPS 7 / PHP 8.2
  - update submodule CommonStubs
    - Absicherung bei Zugriff auf Objekte und Inhalte

- 1.5 @ 02.11.2022 09:57
  - Fix: Fehler beim Hinzufügen von Schaltzeit-Bereichen

- 1.4.3 @ 18.10.2022 19:50
  - Fix: es wurden fehlerhafterweise bei jedem Schaltzeitpunkt alle Bereich ausgeführt

- 1.4.2 @ 18.10.2022 16:26
  - Fix: Ereignissen auch setzen, wenn der Zeitstempel unverändert bleibt

- 1.4.1 @ 18.10.2022 15:22
  - Fix: Verbesserung in MessageSink() um VM_UPDATE-Meldungen zu vermeiden

- 1.4 @ 18.10.2022 10:47
  - Neu: optionale Liste von Ereignissen könne auf den Schaltzeitpunkt gesetzt werden
  - Neu: Oberfläche umstrukturiert
  - Fix: weitere Korrekturen

- 1.3.4 @ 16.10.2022 14:23
  - Fix: weitere Korrekturen

- 1.3.3 @ 10.10.2022 16:58
  - Fix: Problem bei Veränderung von Schalt-Zeitstempeln bei "unverzüglich Neuermittlung"

- 1.3.2 @ 09.10.2022 14:52
  - Fix: Problem bei der wiederholten Ermittlung von Schalt-Zeitstempeln bei "unverzüglich Neuermittlung"

- 1.3.1 @ 08.10.2022 18:11
  - Fix: Behandlung von Sonderfällen bei der Auslösung von Aktionen

- 1.3 @ 08.10.2022 15:50
  - Neu: Umstellung des opionalen PHP-Scripts durch eine Liste von Aktionen (zur erleichterten Konfiguration)
  - Fix: Behandlung von Sonderfällen bei der Auslösung von Aktionen
  - Neu: Absicherung des Zugriffs via Semaphore
  - Neu: Panel "Modul-Aktivität" zur besseren Nachvollziehbarkeit der Abläufe

- 1.2 @ 07.10.2022 13:49
  - Angabe der Zeiteinheit zum Zeitversatz (zur bequemeren Benutzung)
  - update submodule CommonStubs
    Fix: Update-Prüfung wieder funktionsfähig

- 1.1.2 @ 07.10.2022 09:15
  - Fehler in library.json und modul.json

- 1.1.1 @ 07.10.2022 08:59
  - Schreibfehler im README.md korrigiert
  - Instanzseite etwas überarbeitet

- 1.1 @ 06.10.2022 14:38
  - Auswertung de Schalters "Ereignis aktiv" im Wochenplan - ist dieser nicht gesetzt, werden die Zeitstempel gelöscht etc
  - optionale Angabe eines Formates für die Ausgabe in einer zusätzlichen Stringvariable pro Zeitstempel

- 1.0 @ 05.10.2022 13:27
  - Initiale Version
