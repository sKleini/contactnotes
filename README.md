# ContactNotes

Notizen, Kinder und Geburtstage direkt an deinen Google-Kontakten.

Verteilpunkt der Android-App **ContactNotes**. Hier liegt immer nur die
aktuelle Fassung – die App lädt sie für ihr Selbst-Update von
`contactnotes.apk` und fragt vorher `contactnotes-version.txt` ab.

**Herunterladen:** [contactnotes.apk](https://github.com/sKleini/contactnotes/raw/main/contactnotes.apk)

Dieses Repo wird bei jedem Release automatisch neu aufgesetzt; bitte
nichts von Hand ändern.

## Welche Daten die App überträgt

ContactNotes hat keinen eigenen Server und kein Konto. Es gibt keine Werbung, keine
Nutzungsstatistik und keine Absturzberichte – der Entwickler bekommt keine Daten.

**Auf dem Gerät.** Die App liest und schreibt die Kontakte des gewählten Google-Kontos über
Android (Berechtigung *Kontakte*; *Telefonanrufe* nur, wenn Wischen nach rechts direkt anrufen
soll). Ihre eigenen Angaben – auch Wiedervorlagen und die Einstellungen – stehen am Kontakt bzw. an
einem eigenen Einstellungskontakt. Nur auf dem Gerät
bleiben Zwischenstände wie die gemerkten Antworten von genderize.io. Die Android-Sicherung ist für
die App abgeschaltet.

**Was das Gerät verlässt:**

| Gegenstelle | Was | Wann |
|---|---|---|
| Google (Kontakte-Sync von Android) | alles, was die App am Kontakt speichert | bei jeder Änderung, wie in der Kontakte-App; es gelten die Bedingungen von Google |
| [genderize.io](https://genderize.io) | nur **Vornamen** von Kontakten, die die eingebaute Namensliste nicht kennt (bis zu 10 je Anfrage, mit `country_id=DE`) – nie Nachnamen, Nummern oder anderes | von selbst, jeder Name nur einmal; abschaltbar unter *Einstellungen → Google-Felder → Geschlecht online nachschlagen* |
| [Photon](https://photon.komoot.io) (komoot, Daten von OpenStreetMap) | der getippte Adresstext | beim Tippen einer Straße im Adress-Dialog (ab 3 Zeichen) |
| GitHub (öffentliches Repo `sKleini/contactnotes`) | nur die Anfrage selbst (IP-Adresse, Zeitpunkt) | Update-Prüfung beim Start und über *Nach Update suchen* |

Bei genderize.io gehen Daten **anderer Leute** – Vornamen aus dem eigenen Telefonbuch – an einen
fremden Dienst. Wer das nicht möchte, schaltet es aus; das Geschlecht lässt sich auch von Hand
setzen.

Anrufen, WhatsApp, Google Maps, E-Mail, Teilen und der Notiz-Export übergeben an die jeweilige App
bzw. an den gewählten Speicherort; was dort geschieht, regelt jene App.

### Speicherdauer und Löschung

- **Am Google-Kontakt:** bleibt, bis Sie es löschen – in der App je Person über *Löschen … → Nur
  ContactNotes-Daten* (für mehrere über *Mehrere auswählen*) oder direkt in Google Kontakte. Wie
  lange Google Gelöschtes noch vorhält, regelt Google.
- **Auf dem Gerät:** Die gemerkten Antworten von genderize.io (ein „weiß nicht“ wird nach 30 Tagen
  erneut gefragt) und die übrigen Zwischenstände verschwinden mit „Daten löschen“ oder der
  Deinstallation.
- **genderize.io, Photon, GitHub:** Die App legt dort nichts ab. Ob und wie lange diese Dienste
  Anfragen protokollieren, regeln ihre eigenen Bestimmungen.

### Hinweis

Privates Hobbyprojekt für den eigenen Gebrauch. Dieses Repo dient nur dem Selbst-Update der App.
Kein Angebot an Dritte, kein Support, keine Gewährleistung; Nutzung auf eigene Gefahr. Haftung ist
ausgeschlossen, soweit gesetzlich zulässig.
