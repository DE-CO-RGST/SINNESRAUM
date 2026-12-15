# Unterführung · Sinnesraum

#1 Ein Raum zwischen zwei Seiten · Raumgestaltung (DE/CO) · Universität Siegen
Estelle, Gökdeniz und Nick

Live: https://nickstre.github.io/Unterfuehrung_Synaesthesie/

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | Der Sinnesraum (v14). In der Gangmitte (27,5 m, Wand gegenüber dem Schaltkasten) hängt die Umfragewand. Wer näher als 2,4 m herangeht, kann mit **E** oder per Tippen antworten. |
| `auswertung.html` | Auswertung der Antworten: Mittelwerte, jede Antwort als Punkt auf den drei Skalen, Sterne, Alter, Geschlecht, Filter, CSV-Export. Erreichbar unter `…/Unterfuehrung_Synaesthesie/auswertung.html` (nicht verlinkt). |
| `README.md` | Diese Anleitung. |

## Die Umfrage

| Frage | Antwort | gespeicherter Wert |
|---|---|---|
| Wie riecht es hier für dich? | Schieberegler Urin · neutral · Parfüm | −100 … 0 … +100 |
| Wie stark ist der Luftzug? | Schieberegler windstill · spürbarer Windzug | 0 … 100 |
| Wie klingt es hier? | Schieberegler komplette Stille · Zug fährt los | 0 … 100 |
| Wie findest du diesen neuen Sinneseindruck? | 1 bis 5 Sterne | 1 … 5 |
| Alter | Auswahl: unter 18, 18–24, 25–34, 35–49, 50–64, 65+, keine Angabe | Text |
| Geschlecht | Auswahl: weiblich, männlich, divers, keine Angabe | Text |

Keine Namen, keine E-Mail, keine IP-Adressen in der Tabelle. Jede Person sieht die Umfrage nur einmal pro Browser.

## Antworten sammeln (Google Formular, einmalig ca. 10 Minuten)

GitHub Pages kann selbst nichts speichern. Deshalb gehen die Antworten an ein Google-Formular und landen in einer Google-Tabelle.

1. **Formular anlegen** auf forms.google.com, leeres Formular.
2. **Sieben Fragen**, alle vom Typ **Kurzantwort**, in dieser Reihenfolge und mit genau diesen Titeln:
   `geruch`, `luft`, `klang`, `sterne`, `alter`, `geschlecht`, `version`
3. **Einstellungen → Antworten**: „E-Mail-Adressen erfassen“ auf **Nicht erfassen**, „Anmeldung erforderlich / auf 1 Antwort beschränken“ **aus**.
4. **Vorausgefüllten Link holen**: oben rechts ⋮ → *Vorausgefüllten Link abrufen*. In jedes Feld genau das Wort des Titels eintragen (`geruch` in das Feld geruch, `luft` in luft usw.) → *Link abrufen* → *Link kopieren*.
5. In `index.html` nach `vorausgefuellterLink:''` suchen und den Link zwischen die Anführungszeichen setzen:
   ```js
   vorausgefuellterLink:'https://docs.google.com/forms/d/e/1FAIpQL…/viewform?usp=pp_url&entry.123…=geruch&entry.456…=luft&…',
   ```
   Die Seite liest daraus selbst die Formular-Adresse und die Feldnummern.
6. `index.html` neu zu GitHub hochladen. Einmal selbst testen: zur Wand gehen, ausfüllen, absenden. Die Antwort steht nach wenigen Sekunden im Formular unter *Antworten*.

Solange kein Link eingetragen ist, läuft die Umfrage im **Testmodus**: Antworten werden nur im eigenen Browser abgelegt und nicht gesammelt.

## Antworten anschauen

- **Im Formular**: Reiter *Antworten* zeigt Google-eigene Diagramme. Mit *In Tabellen verknüpfen* entsteht die Google-Tabelle.
- **In `auswertung.html`**: In der Google-Tabelle *Datei → Freigeben → Im Web veröffentlichen* → Blatt *Formularantworten 1* → Format **CSV** → *Veröffentlichen*. Den Link in `auswertung.html` einfügen und *Laden* drücken. Damit die Seite ihn immer automatisch lädt, den Link in `auswertung.html` bei `const CSV_URL=''` eintragen.
  Hinweis: Wer diesen CSV-Link kennt, kann die (anonymen) Antworten lesen.
- **Ohne Veröffentlichen**: In der Tabelle *Datei → Herunterladen → CSV* und in `auswertung.html` über *CSV-Datei öffnen* laden.
- *Testantworten dieses Browsers* zeigt nur die eigenen Probeantworten aus dem Testmodus. Sie sind ausdrücklich kein Teil der Erhebung.

## Hochladen zu GitHub

Repository `nickstre/Unterfuehrung_Synaesthesie` → *Add file → Upload files* → `index.html`, `auswertung.html` und `README.md` hineinziehen → *Commit changes*. Nach ein bis zwei Minuten ist die neue Version live.
