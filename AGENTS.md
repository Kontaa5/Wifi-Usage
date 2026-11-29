# AGENTS.md – Anleitung für KI-Assistenten

Lies das zuerst. Gilt für jede KI (Claude, Codex, Cursor, Copilot …), die in diesem Ordner arbeitet.

## Wie Gabriel arbeiten will

- **Antworten kurz, auf Deutsch, in Stichworten.** Technisch vollständig, aber kein Füllstoff. Selbstverständliches („gefunden“, „gepusht“) einmal sagen, fertig. Details nur auf Nachfrage.
- **Bei Aufgaben als Checkliste berichten**, auch zwischendurch:
  - 🔄 mache gerade
  - ✅ erledigt (und wie geprüft)
  - ⚠️ Problem – mit Ursache
  - ⏳ offen / brauche dich
  - 🔒 Security – nach jeder Code-Änderung: was geprüft, was offen
- **Nie „geht nicht“ ohne Prozentzahl.** Erst testen, dann behaupten. Sonst: „70 % sicher, weil …“ + wie man es prüft. (Frühere KI hat fälschlich behauptet, Instant Hotspot und Verbinden mit bekannten WLANs seien für Fremd-Apps unmöglich – beides ging.)
- **Kein „AI slop“**: nichts als „OK“ melden, ohne die Ausgabe wirklich angesehen zu haben. Fehler offen zugeben.
- **Security ist extrem wichtig.** Fremde Daten nie ungeprüft in HTML, Shell, SQL, Formatstrings. Prozesse nur mit Argument-Array und absoluten Pfaden.
- **Schlüsselbund, Passwörter, Systemeinstellungen nie anfassen** – auch keine Abfrage, die ein Keychain-/Passwort-Popup auslöst. Bei Workarounds stoppen und fragen.
- **Keine SSH-/Remote-Befehle von selbst** (`ssh`, `git ls-remote`, `fetch`/`pull` per SSH) – jeder Zugriff löst Secretive/Touch ID aus. Prüfen nur über öffentliches HTTPS.
- **Git:** committen ohne zu fragen, direkt auf `main`, nie `.DS_Store` stagen. Commits sind unsigniert (global `commit.gpgsign false`, `tag.gpgsign false`) – nur der Push fragt Touch ID. **Pushen nur, wenn Gabriel es sagt** – einmal, ohne Zusatzprüfungen.
- Gründliche Audits: eigener Skill `insurance-security` (in `~/.claude/skills/`, falls vorhanden) – Security- + Rechts-Prüfliste, beheben, mit bösem Input gegenprüfen.

## Was das Projekt ist

**Wifi Usage** – macOS-Menüleisten-App (Swift, ohne Xcode-Projekt, nur `swiftc`). Zeigt Datenverbrauch pro WLAN mit Statistik, wechselt WLANs aus dem Menü, verbindet sich mit dem iPhone-Hotspot.

| Datei | Zweck |
|---|---|
| `WifiUsage.swift` | gesamter Code (~2700 Zeilen) |
| `build-app.sh` | baut die `.app`; `VERSION`/`BUILD` hier hochzählen. `--dev` = Entwicklungs-Signatur |
| `WifiUsage.entitlements` | einzige Berechtigung: Ortungsdienste (Pflicht unter Hardened Runtime) |
| `install-widget.sh` | lokal bauen (`--dev`) + LaunchAgent `at.datenmonitor.widget` laden |
| `at.datenmonitor.widget.plist` | LaunchAgent (KeepAlive nur bei Absturz) |
| `Formula/wifi-usage.rb` | Homebrew-Formel, gepinnt auf Tag **und** Commit-SHA |
| `tools/make-icon.swift` | erzeugt `AppIcon.icns` (eigenes Icon) |
| `docs/screenshots/` | aus aktuellem Code erzeugt, keine echten Netznamen |
| `LICENSE.md` | PolyForm Noncommercial 1.0.0 – ansehen/ändern ja, verkaufen nein |

Repo: `github.com/Kontaa5/Wifi-Usage` (alter Name `WLAN-Consumption-Mac-Widget` leitet weiter; lokales Remote zeigt noch auf den alten Namen, funktioniert).

## Getroffene Entscheidungen (nicht wieder aufrollen)

- **Passwörter: macOS speichert, die App liest und speichert nichts.** Kein eigener Tresor, kein Keychain-Zugriff. Bekannte Netze: privates CoreWiFi `knownNetworkProfiles` + `associate` mit Profil. Neues Netz: Passwort-Dialog → CoreWLAN `associate(to:password:)`, Passwort nur im Speicher; macOS merkt es sich (`rememberJoinedNetworks`).
- **iPhone-Hotspot immer anzeigen** (Einstellung): privates `Sharing.framework` `SFRemoteHotspotSession` weckt den Hotspot per Bluetooth wie Apples Instant Hotspot (~8–10 s). Während eines Wechsels kein Menü-Scan (blockiert sonst den WLAN-Chip, „Resource busy“). Akkuanzeige entfernt (lieferte immer 75 %). Der Menü-Scan läuft beim Klick oft noch (~10 s „Resource busy“, beim Verbinden „tmpErr“): `MenuScan.running` – Verbindungsversuche warten, bis er fertig ist, und lesen dann den System-Zwischenspeicher; Menü-Scan nur, wenn der letzte > 10 s her ist. `tmpErr` einmal nach 1 s wiederholen, bei Misserfolg ein zweiter Durchgang (#4). **Live gemessen (2.12):** geweckte Hotspots senden versteckt (normale Suche sieht sie nie) und CoreWLAN liefert ~13 s das gemerkte Ergebnis einer zu frühen Suche → gespeicherte Hotspots über `CoreWiFi.scanFresh` (SSID als `NSString`, `includeHidden`, Cache-Alter 0), dann `joinKnown`: 7–15 s statt 15–17 s + Fehlversuche. Geräte-Objekte gehören zur Bluetooth-Suche – nach `stop()` verworfen (mit alten schlug Wecken fehl).
- **Wechsel abbrechbar:** `connect()` gibt `wanted()` an die Versuche – wurde inzwischen ein anderes Netz gewählt, verbindet der alte Versuch nicht mehr (vorher sprang das WLAN trotzdem zum Hotspot). Klick auf das schon verbundene Netz (auch wenn die Messung es noch nicht weiß) verbindet nicht neu, sondern bricht einen laufenden Wechsel ab.
- **Evil-Twin-Schutz:** bei gesichertem Profil werden offene Netze gleichen Namens ignoriert. Auch im CoreWLAN-Rückfallweg: in der Netzliste schlägt ein geschützter Sender jeden offenen gleichen Namens, `joinWithPassword` nimmt mit Passwort nur geschützte, ohne nur offene Sender.
- **macOS 27.2.1 (live 19.11.):** CoreWiFi liefert der App 0 Profile, Suche/Verbinden scheitern mit „Couldn't communicate with a helper application“ (Ursache vermutlich neue Apple-Sperre, ~75 %). Fallbacks: Profil per `knownNetworkProfileMatchingScanResult:`, `scanFresh` gibt bei Fehler nil → sofort CoreWLAN; Hotspot verbindet mit dem Passwort vom iPhone, offene Netze direkt, gespeicherte geschützte Netze: Dialog „WLAN-Einstellungen öffnen“ (Apple verbindet dort ohne Passwort) oder „Passwort eingeben“ (kein Keychain-Zugriff). Live 29.11.: CoreWLAN `associate(password: nil)` auf gespeichertes WPA-Netz scheitert mit tmpErr −3900 – kein Weg ohne Passwort. CoreWiFi-Suche bekommt höchstens 60 % der Hotspot-Zeit.
- **Umbenannte Netze:** gleiche BSSID + neuer Name → Statistik wird zusammengeführt, ab dann neuer Name. Nutzer können in der App nicht umbenennen.
- **Private APIs** vor jedem Aufruf mit `responds(to:)` prüfen; `NSError**` als `AutoreleasingUnsafeMutablePointer` (sonst Absturz durch Doppel-Release).
- **Log nur mit `NSLog("%@", text)`** – nie Text mit WLAN-Namen o. Ä. direkt als Formatstring (ein Netzname aus `%@%@…` brachte die App zum Absturz).
- **Datenordner** `~/Library/Application Support/Datenmonitor` wird beim Start auf 700 gesetzt (WLAN-Namen/BSSIDs = ungefährer Ortsverlauf).
- **Datenlimit pro WLAN:** optional, pro Monat in GB, gesetzt in der Übersicht (Netz aufklappen). Hinweis an der Notch (aus AudioPilot): „Limit gesetzt“ / „Limit erreicht“ (einmal pro Monat + Netz). Popup-Ebene `.popUpMenu` – mit `.statusBar` liegt es im Vollbild unter dem schwarzen Notch-Streifen (Ebene 26). `NSAppSleepDisabled`, damit die 20-s-Messung im Hintergrund nicht gebremst wird.
- **Gesperrte WLANs** (Einstellungen, UserDefaults `blockedNetworks`, #2): Wifi Usage verbindet nie; verbindet sich macOS selbst (automatisch beitreten), wechselt die App zum stärksten erlaubten gespeicherten Netz in Reichweite, sonst `disassociate()` (geht ohne Admin-Abfrage, live getestet 2.12; macOS verbindet danach nicht von selbst neu) – max. alle 30 s je Netz, erst nach der ersten Netzsuche (sonst beim Start mangels Alternativen nur Trennen). Das macOS-Profil („automatisch verbinden“) wird nicht angefasst (Systemeinstellung).
- **WLAN ohne Ausgang verlassen:** nur macOS-Signal (`NWPathMonitor`, kein Gateway/keine Route) – keine eigenen Netzwerkaufrufe. Nach 30 s zum stärksten gespeicherten Netz in Reichweite (keine Hotspots als Ziel, gesperrte nicht, gerade verlassene 5 min nicht). Ausnahme: im Menü selbst gewähltes Netz bleibt (Fehlersuche). Zeit (Nie/10/30/60 s) nur im Entwicklermodus einstellbar, sonst immer 30 s.
- **Entwicklermodus** (Einstellungen, `developerMode`, #3): zusätzlicher Abschnitt „Alle Sender“ – jede BSSID mit Kanal, Band, Signal; Klick verbindet mit genau diesem Sender (CoreWLAN, bei Schloss Passwort/Einstellungen wie unten), ⌥-Klick kopiert die BSSID. Beim verbundenen Netz Gateway + BSSID, Router-MAC im Tooltip.
- **Signatur:** ad hoc + Hardened Runtime + Entitlement `personal-information.location` (ohne fragt macOS nie nach Ortungsdiensten – fiel nur nicht auf, weil alte Freigaben von vor 2.9 weiterliefen). Release (Homebrew) an cdhash gebunden → macOS fragt nach jedem Update einmal neu nach Ortungsdiensten (nötig für den WLAN-Namen). `--dev` bindet nur an die Bundle-ID → keine Abfrage bei jedem Neubau.
- **Installort `/Applications`** (nicht `~/Applications`): macOS 27 blendet Menüleisten-Symbole von Apps außerhalb `/Applications` aus, sobald eine App wie Hidden Bar Symbole versteckt – auch wenn sie dort auf „Visible“ stehen (live getestet 21.11., Hidden-Bar-Quellcode `AccessibilityMenuBarInventory.swift`). Homebrew-Formel installiert in den Cellar → dort gleiches Problem; Lösung (Cask o. Ä.) offen.
- **Autostart macht die App selbst** (Einstellung „Bei Anmeldung starten“, schreibt den LaunchAgent; Cellar-Pfad → opt-Pfad).
- **Log:** `~/Library/Logs/…` wird nach 90 Tagen rollend gekürzt (beim Start + täglich, in place – launchd öffnet im Append-Modus).
- **Kaputte `usage.json`** wird gesichert (`usage.unlesbar-<Datum>.json`), nicht überschrieben.
- **Homebrew direkt aus dem Haupt-Repo**, kein eigenes Tap-Repo:
  ```
  brew tap kontaa5/wifi-usage https://github.com/Kontaa5/Wifi-Usage
  brew install kontaa5/wifi-usage/wifi-usage
  ```
  Voll qualifizierter Name nötig (Homebrew 7 „untrusted tap“).
- Single-Instance-Schutz, keine Netzwerkaufrufe, keine Telemetrie – keine Daten verlassen das Gerät.

## Release-Ablauf

Version `X.Y` oder `X.Y.Z` (Bugfix), Tag immer mit `v` davor (z. B. `v2.10.1`).

1. Code ändern, `VERSION`/`BUILD` in `build-app.sh` erhöhen.
2. `./install-widget.sh` → lokal testen (läuft danach als LaunchAgent).
3. `AGENTS.md` nachziehen: Zeile unter „Verlauf“, ggf. Dateitabelle und „Getroffene Entscheidungen“ – im selben Commit wie der Code.
4. Commit „Wifi Usage X.Y[.Z]: …“, Tag `vX.Y[.Z]`.
5. Formel: `tag:` + `revision:` (SHA des Release-Commits) setzen, eigener Commit „Formel: wifi-usage X.Y[.Z]“.
6. Push nur auf Gabriels Ansage: `git push origin main vX.Y[.Z]`.
7. Danach Brew-Installation über HTTPS testen (tap, install, `wifi-usage` startet, uninstall, untap).

## Verlauf (Kurzfassung)

- bis 2.8: Statistik, WLAN-Wechsel, Einstellungen, eigener Passwort-Tresor (Keychain) → ständige Keychain-Popups.
- 2.9: Tresor entfernt, Wechsel über macOS-Profile, Instant Hotspot, Umbenennungs-Erkennung, Lizenz PolyForm, Hardened Runtime.
- 2.9.x: Security-Audits, Absturz-Fix CoreWiFi, Akkuanzeige raus, Log-Aufbewahrung 90 Tage, Dev-/Release-Signatur.
- 2.10: Audit mit `insurance-security` – Evil-Twin-Schutz, eigenes Icon, Datenschutz-Abschnitt im README.
- 2.10.1: Aufräumen (toter Code, alte Handoff-Datei, `.DS_Store`), Screenshots neu.
- 2.10.2: Security-Fix – Formatstring-Lücke in `NSLog` (bösartiger WLAN-Name → Absturz/Speicher im Log).
- 2.10.3: Ortungsdienste-Entitlement – neue Installationen bekamen sonst nie die Abfrage (keine WLAN-Namen).
- 2.11: Datenlimit pro WLAN mit Hinweis an der Notch (auch im Vollbild).
- 2.12: Issues #4 (Hotspot schneller + zuverlässiger, Wechsel abbrechbar), #2 (WLAN sperren), #3 (Entwicklermodus), WLAN ohne Internet automatisch verlassen.
- 2.12.1: macOS 27.2.1 sperrt CoreWiFi für die App (#6) → Rückfall auf CoreWLAN; Hover hängt nicht mehr (#5); Festplattenvollzugriff-Zeile raus; Audit: Evil Twin im Rückfallweg, Datenordner 700.
- 2.12.2: Installort `/Applications` (Hidden Bar unter macOS 27, Homebrew offen in #7); gespeicherte geschützte Netze: Dialog „WLAN-Einstellungen öffnen“ / „Passwort eingeben“; Entwicklermodus: Klick auf Sender verbindet, ⌥-Klick kopiert; Evil Twin bei der Sicherheitserkennung.

## Offen / nur Gabriel

- Alte Keychain-Einträge „Datenmonitor – WLAN-Zugangsdaten“ / „Wifi Usage – WLAN-Zugangsdaten“ selbst löschen.
- Buy Me a Coffee: ohne verbundene Auszahlung kein Bezahlknopf → Spenden-Interesse erst messbar, wenn verbunden.
- Optional: GitHub „Keep my email addresses private“.
