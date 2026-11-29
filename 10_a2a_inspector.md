# Laborübung 2: Analyse der A2A-Kommunikation mit dem A2A Inspector

> Gegenstück in Teil 1: [Analyse der MCP-Kommunikation mit dem Inspector](05_inspector.md)

![line](images/banner.png)

## Lernziele

Nach Abschluss dieser Laborübung können Sie:

- Den A2A Inspector unter Windows einrichten und starten
- Die Agent Cards der drei Fachagenten laden, lesen und gegen die Spezifikation prüfen lassen
- Aufträge an Fachagenten senden und den Lebenslauf einer Aufgabe (Task) verfolgen: eingereicht, in Arbeit, Rückfrage, erledigt, abgebrochen
- Die rohen JSON-RPC-Nachrichten (Header `A2A-Version`, `method`, `message`, `parts`) im Traffic-Protokoll lesen
- Text-Parts und data-Parts gezielt einsetzen
- Fehlermeldungen des Protokolls auslösen, lesen und ihre Ursache zuordnen

In [*MCP-Basics*](05_inspector.md) hat der MCP Inspector die Rolle des MCP-Clients übernommen. Hier übernimmt der **A2A Inspector** die Rolle des **A2A-Clients**, also des Orchestrators. **Sie** wählen den Fachagenten aus und formulieren den Auftrag. Der Inspector zeigt dabei jede Nachricht, die über die Leitung geht.

---

## Voraussetzungen

### Software
- Python-venv mit den Bibliotheken aus `requirements.txt` [siehe Hinführung zu A2A](06_a2a_lab.md)
- A2A Inspector ab Version **1.0.0-alpha.2** (Installation in Schritt 1)
- Ein Browser (Edge, Chrome oder Firefox)

> **Hinweis:** Der A2A Inspector ist ein Werkzeug des A2A-Projekts (https://github.com/a2aproject/a2a-inspector). Er kennt die A2A-Spezifikation **1.0** (und 0.3). Ältere Versionen des Inspectors (vor 1.0.0) waren eine Python-Anwendung und unterstützten nur A2A 0.3. Mit unseren Fachagenten funktionieren sie **nicht**.

### Vorbereitung

**Fenster 1:** Alle drei Fachagenten starten
```powershell
cd C:\akademietag_2026\a2a_basics\a2a-demo
.\venv\Scripts\Activate.ps1
python fachagenten_starten.py
```

| Fachagent | Adresse |
|---|---|
| Lager-Agent | `http://127.0.0.1:9999` |
| Bestell-Agent | `http://127.0.0.1:9998` |
| Raumbuchungs-Agent | `http://127.0.0.1:9997` |

---

## Aufgaben

### Schritt 1: A2A Inspector installieren

Der A2A Inspector ist **eine einzige Programmdatei**. Python, Node.js oder Docker werden nicht benötigt.

**Aktion:**
1. Öffnen Sie https://github.com/a2aproject/a2a-inspector/releases
2. Laden Sie bei Version **v1.0.0-alpha.2** (oder neuer) unter **Assets** die Datei `a2a-inspector_1.0.0-alpha.2_windows_amd64.zip` herunter
3. Entpacken Sie das Archiv nach `C:\akademietag_2026\a2a_basics\a2a-inspector`

**Prüfung (PowerShell-Fenster 2):**
```powershell
cd C:\akademietag_2026\a2a_basics\a2a-inspector
.\a2a-inspector.exe --version
```

**Erwartetes Ergebnis (Ausschnitt):**
```
a2a-inspector 1.0.0-alpha.2
```

> **Hinweis:** Auf den bereitgestellten Notebooks ist der Ordner bereits vorhanden. Warnt Windows beim ersten Start vor einer unbekannten App, bestätigen Sie mit **Weitere Informationen → Trotzdem ausführen**. Fragt die Windows-Firewall nach, genügt der Zugriff für **private Netzwerke**: Der Inspector lauscht nur auf `127.0.0.1`.

> **Alternative:** Mit installiertem Go: `go install github.com/a2aproject/a2a-inspector@v1.0.0-alpha.2`. Von der Docker-Variante wird hier abgeraten: Die Fachagenten lauschen nur auf `127.0.0.1` und sind aus einem Container heraus nicht erreichbar.

---

### Schritt 2: A2A Inspector starten

**Aktion (PowerShell-Fenster 2):**
```powershell
.\a2a-inspector.exe -a 127.0.0.1:9999
```

Die Option `-a` gibt die **Basis-URL** des ersten Fachagenten an. Mehr braucht der Inspector nicht, den Rest liest er aus der Agent Card.

**Im Terminal erscheint:**
```
A2A Inspector is running at http://127.0.0.1:8080/?token=...
Press Ctrl+C to stop.
```

**Automatisch öffnet sich** der Browser mit dieser Adresse. Öffnet er sich nicht, kopieren Sie die **vollständige** Adresse inklusive `?token=...` in den Browser.

Lassen Sie das Fenster geöffnet, solange Sie mit dem Inspector arbeiten.

**Die Oberfläche hat drei Bereiche:**

| Bereich | Inhalt |
|---|---|
| links **Agents** | Feld **Agent card URL**, Liste **Saved agents** |
| Mitte **Details** | Agent Card des ausgewählten Agenten: Interface, Connection, About, Skills |
| rechts | Reiter **Chat**, **Tasks**, **Traffic**, **Validation** |

> **Vergleich mit dem MCP Inspector:** Dort hat der Inspector den MCP-Server selbst als Unterprozess gestartet (stdio). Hier laufen die Fachagenten bereits als Webserver in Fenster 1, und der Inspector verbindet sich nur über HTTP mit ihnen.

---

### Schritt 3: Die Agent Card lesen (Discovery)

In der Mitte steht die Agent Card des Lager-Agenten:

- Überschrift **Lager-Agent Netzwerklabor**, darunter **Version 1.0.0**, **Card v1.0** und **No problems**
- die Beschreibung und die Zeile **Fetched from http://127.0.0.1:9999/.well-known/agent-card.json**

**Interface:**

| Binding | Version | URL | Declared in |
|---|---|---|---|
| JSONRPC (default) | 1.0 | `http://127.0.0.1:9999` | `supportedInterfaces[0]` |

**About:** Streaming **Yes**, Push notifications **No**, Extended card **No**, Input/Output modes `text/plain`

**Skills:** **Patchkabel-Bestand prüfen** (`bestand_pruefen`) mit Beschreibung, Tags und den drei Beispielaufträgen

**Aktion:** Klappen Sie ganz unten **Raw card JSON** auf. Das ist genau das JSON, das der Fachagent unter `/.well-known/agent-card.json` ausliefert.

**Beobachten Sie:**
- Der Inspector hat aus der Basis-URL `127.0.0.1:9999` selbst die Discovery-Adresse gebildet (Hinweis unter dem Eingabefeld: *Without a path, /.well-known/agent-card.json is used*).
- Aus `supportedInterfaces` weiß er, **wohin** (URL), **wie** (JSONRPC) und **in welcher Version** (1.0) er Aufträge schickt.
- Anders als beim MCP Inspector gibt es **kein Formular** mit Parameterfeldern. Eine Agent Card enthält kein `inputSchema`, nur Beschreibung und Beispiele. Aufträge schreiben Sie frei.

**Aktion:** Reiter **Validation** (rechts)

**Erwartetes Ergebnis:**
```
Card checked against the v1.0 specification: no problems.
```

Der Inspector prüft die Agent Card gegen die Spezifikation. Das ist hilfreich, wenn Sie später eigene Fachagenten bauen.

---

### Schritt 4: Die beiden anderen Fachagenten hinzufügen

**Aktion:**
1. Links im Feld **Agent card URL** eingeben: `127.0.0.1:9998` → **Add**
2. Ebenso: `127.0.0.1:9997` → **Add**

**Erwartetes Ergebnis:** Unter **Saved agents** stehen jetzt drei Einträge, jeweils mit **v1.0 · No problems**:
- Lager-Agent Netzwerklabor
- Bestell-Agent Netzwerklabor
- Raumbuchungs-Agent Netzwerklabor

**Aufgabe:** Klicken Sie die drei Einträge nacheinander an und vergleichen Sie die Skills. Woran erkennt ein Orchestrator, ob „Haben wir 20 gelbe Kabel?“ an den Lager-Agenten oder an den Bestell-Agenten gehört?

> **Hinweis:** Der Inspector speichert die Liste im Browser. Öffnen Sie ihn später wieder unter derselben Adresse (`127.0.0.1:8080`), sind die Agenten noch da.

---

### Schritt 5: Ein einfacher Auftrag (SendMessage)

**Aktion:**
1. Links **Lager-Agent Netzwerklabor** auswählen, rechts Reiter **Chat**
2. Unten das Häkchen bei **Stream** **entfernen** (es ist voreingestellt)
3. In das Nachrichtenfeld eingeben: `Haben wir 30 blaue Patchkabel?` und **Enter** (oder **Send**)

**Erwartetes Ergebnis:** Im Chat erscheinen zwei Einträge:

- **You:** Haben wir 30 blaue Patchkabel?
- **Agent** · **Task** · `…` (Ende der Task-ID) · **completed** · **No problems**
  - Statusnachricht: `Bestandsprüfung abgeschlossen.`
  - **Artifact bestandsauskunft** mit dem Text `30 Stück angefragt, 45 Stück auf Lager: ausreichend.` und den Daten:
    ```json
    { "laenge_m": 1, "fehlmenge": 0, "ausreichend": true, "bestand": 45, "angefragt": 30, "farbe": "blau" }
    ```

Sehen Sie gleichzeitig in **Fenster 1** nach: Dort hat der Lager-Agent den MCP-Aufruf `tools/call patchkabel_bestand_abfragen {'farbe': 'blau'}` protokolliert. Im Inspector taucht er **nicht** auf.

**Beobachten Sie:**
- Aus der Nachricht wurde eine **Aufgabe (Task)** mit Zustand **completed**.
- Das Arbeitsergebnis ist ein **Artefakt** mit zwei **Parts**: Text für Menschen, Daten für Programme.
- **No problems** bedeutet: Der Inspector hat auch die **Antwort** gegen die Spezifikation geprüft.

---

### Schritt 6: Die Nachricht auf der Leitung (Traffic)

**Aktion:**
1. Reiter **Traffic**
2. Den obersten Eintrag **POST /** anklicken
3. Bei **Request** die Zeile **Headers (3)** aufklappen

**Sie sehen:**
```
POST http://127.0.0.1:9999

Request
Headers (3)
A2a-Version    1.0
Content-Type   application/json
User-Agent     a2a-inspector
```
```json
{
  "jsonrpc": "2.0",
  "method": "SendMessage",
  "params": {
    "message": {
      "messageId": "01a20e70-...",
      "parts": [ { "text": "Haben wir 30 blaue Patchkabel?" } ],
      "role": "ROLE_USER"
    }
  },
  "id": "aeef8808-..."
}
```

Darunter steht unter **Response 200** die vollständige Antwort mit `"result": { "task": { ... } }`, darin `status.state` = `TASK_STATE_COMPLETED`, `artifacts` und `history`.

**Beobachten Sie:**

| Element | Bedeutung |
|---|---|
| `POST http://127.0.0.1:9999` | Alle A2A-Aufträge an **diesen** Fachagenten gehen an dieselbe Adresse |
| Header `A2a-Version: 1.0` | Der Client nennt die Protokollversion (Schritt 12 zeigt, was ohne passiert) |
| `"jsonrpc": "2.0"`, `"id"` | JSON-RPC 2.0, wie bei MCP. Die `id` ordnet die Antwort der Anfrage zu |
| `"method": "SendMessage"` | Die gewünschte A2A-Operation |
| `"role": "ROLE_USER"` | Die Nachricht kommt vom Auftraggeber |
| keine `taskId` | Neue Aufgabe |

Weiter unten in der Liste stehen die Einträge **GET /.well-known/agent-card.json**: Das war die Discovery beim Hinzufügen und Auswählen der Agenten.

> **Vergleich:** Dieselben Nachrichten haben Sie in [Laborübung 1](09_a2a_wireshark.md) mit Wireshark im Netzwerkverkehr gesucht. Der Inspector zeigt sie bereits geordnet und formatiert. Wireshark zeigt dafür, was **tatsächlich** über die Leitung geht, auch bei Programmen, die kein Protokoll anzeigen.

---

### Schritt 7: Rückfrage (INPUT_REQUIRED) mit Streaming

**Aktion:**
1. Reiter **Chat**, oben **New conversation**
2. Häkchen bei **Stream** wieder **setzen**
3. Eingabe: `Ich brauche 50 Patchkabel`

**Erwartetes Ergebnis:** Diesmal erscheinen **drei** Agent-Einträge nacheinander:

| Eintrag | Zustand | Text |
|---|---|---|
| Task | submitted | – |
| Status update | working | Lager-Agent prüft die Anfrage ... |
| Status update | **input-required** | Welche Farbe wird benötigt? Im Sortiment sind blau und rot (oder 'gesamt'). |

Unter dem Nachrichtenfeld steht jetzt: **Continues task …xxxxxxxx (input-required)**. Die nächste Nachricht gehört also zu **dieser** Aufgabe.

4. Eingabe: `rot`

| Eintrag | Zustand | Inhalt |
|---|---|---|
| Status update | working | Lager-Agent prüft die Anfrage ... |
| Artifact update | – | Artifact bestandsauskunft: `50 Stück angefragt, 32 Stück auf Lager: es fehlen 18 Stück.` |
| Status update | **completed** | Bestandsprüfung abgeschlossen. |

**Beobachten Sie:**
- Alle Einträge tragen **dieselbe** Task-ID (`…xxxxxxxx`). „rot“ allein wäre unverständlich. Erst die Task-ID verbindet die Antwort mit der Anfrage über 50 Kabel.
- Mit **Stream** kommen **mehrere Ereignisse** (Task, Status update, Artifact update). Ohne Stream (Schritt 5) kam **eine** Antwort mit dem Endzustand.
- Die Rückfrage entsteht durch eine Regel im Lager-Agenten: In „Ich brauche 50 Patchkabel“ steht kein Farbwort aus seiner Liste ([Kapitel 07, Teil C, Abschnitt 3](07_a2a_agent.md#3-den-auftrag-verstehen)). Probieren Sie auch `Ich brauche 50 Kabel in Scharlach`: Der Inspector zeigt wieder **input-required**, denn „Scharlach“ kennt der Lager-Agent nicht.

**Aktion:** Reiter **Traffic**, den obersten Eintrag **POST /** (mit dem Zusatz **· 3 events**) anklicken und beide **Headers** aufklappen.

**Beobachten Sie:**
- Request: `"method": "SendStreamingMessage"`, zusätzlicher Header `Accept: text/event-stream, application/json`
- In der `message` stehen jetzt `taskId` und `contextId` der Aufgabe
- Response: Header `Content-Type: text/event-stream; charset=utf-8` und darunter **mehrere** JSON-Blöcke mit Uhrzeit, je einer pro Ereignis (`task`, `statusUpdate`, `artifactUpdate`)

---

### Schritt 8: Freigabe beim Bestell-Agenten

**Aktion:**
1. Links **Bestell-Agent Netzwerklabor** auswählen (Reiter **Chat**)
2. Eingabe: `Bestelle 100 grüne Patchkabel`

**Erwartetes Ergebnis:**
```
input-required
Die Bestellung über 100 gruene Patchkabel kostet 180.00 Euro. Bestellungen über 50 Euro brauchen eine Freigabe. Freigeben? (ja/nein)
```

3. Eingabe: `ja`

**Erwartetes Ergebnis:** **completed**, Artefakt **bestellbestaetigung**:
```
Bestellt: 100 x gruen für 180.00 Euro, Lieferung in 5 Werktagen.
```
```json
{ "summe_euro": 180, "einzelpreis_euro": 1.8, "bestellnummer": "B-...", "farbe": "gruen", "menge": 100, "lieferzeit_werktage": 5 }
```

**Variante:** **New conversation**, `Bestelle 50 gelbe Patchkabel`, Antwort `nein`. Erwartet: Zustand **canceled**, kein Artefakt.

**Beobachten Sie:**
- Den Preis hat der Bestell-Agent mit seinem MCP-Tool `patchkabel_katalog_abfragen` ermittelt (Fenster 1). Im Inspector sehen Sie nur das Ergebnis seiner Regel.
- Die Anfragen an den Bestell-Agenten gehen an `http://127.0.0.1:9998` (Reiter **Traffic**). Methode, Header und Aufbau sind dieselben wie beim Lager-Agenten. Welcher Fachagent den Auftrag bekommt, entscheidet allein die **Adresse**.

---

### Schritt 9: Gegenvorschlag beim Raumbuchungs-Agenten

**Aktion:**
1. Links **Raumbuchungs-Agent Netzwerklabor** auswählen
2. Eingabe: `Reserviere Raum 104 für Donnerstag`

**Erwartetes Ergebnis** (frisch gestarteter Raumbuchungs-Agent):
```
input-required
Raum 104 ist am Donnerstag belegt. Raum 105 ist frei. Soll ich Raum 105 reservieren? (ja/nein)
```

3. Eingabe: `ja` → **completed**, Artefakt **reservierung**: `Raum 105 ist für Donnerstag reserviert.`

Stellen Sie denselben Auftrag noch einmal (**New conversation**): Jetzt sind beide Räume belegt, Zustand **rejected**.

> **Hinweis:** Der Raumbuchungs-Agent merkt sich Reservierungen, solange er läuft. Ein Neustart von `fachagenten_starten.py` setzt sie zurück.

---

### Schritt 10: Strukturierte Daten senden (data-Part)

**Aktion:**
1. Links **Lager-Agent Netzwerklabor** auswählen, **New conversation**
2. Unter dem Nachrichtenfeld **Attachments, data and metadata** aufklappen
3. Das Nachrichtenfeld **leer** lassen und in das Feld **Data part (JSON)** eingeben:
   ```json
   {"farbe": "rot", "menge": 40}
   ```
4. **Send**

**Erwartetes Ergebnis:** **completed**, Artefakt `40 Stück angefragt, 32 Stück auf Lager: es fehlen 8 Stück.`

**Aktion:** Im Reiter **Traffic** den Request ansehen.

**Beobachten Sie:** In `parts` steht jetzt `{"data": {"farbe": "rot", "menge": 40}}` statt `{"text": ...}`. Ein Part ist entweder `text`, `data`, `raw` (Dateiinhalt, im Inspector über **Files**) oder `url` (Verweis). Strukturierte Daten machen den Auftrag eindeutig, weil der Fachagent nichts interpretieren muss. Der Lager-Agent übernimmt `farbe` und `menge` direkt aus dem data-Part, seine Schlüsselwortsuche kommt gar nicht zum Einsatz.

---

### Schritt 11: Aufgaben abfragen (Tasks)

**Aktion:**
1. Reiter **Tasks**
2. Ohne weitere Angaben auf **List tasks** klicken

**Erwartetes Ergebnis:** Die Aufgaben des ausgewählten Fachagenten mit ihrem Zustand, z. B. `…xxxxxxxx completed`.

3. Kopieren Sie eine vollständige Task-ID (im Chat unter **Raw JSON** eines Agent-Eintrags, Feld `id` bzw. `taskId`) in das Feld **Task ID** und klicken Sie **Get task**.

**Beobachten Sie:**
- **List tasks** und **Get task** entsprechen den A2A-Methoden `ListTasks` und `GetTask`. Im Reiter **Traffic** sehen Sie die zugehörigen `POST /`-Anfragen.
- Mit `GetTask` kann ein Client den Stand einer Aufgabe **jederzeit** abfragen, auch nach einer Unterbrechung. Bei langen Aufgaben ist das die einfachste Form des Wartens (**Polling**).
- `history` enthält den gesamten Dialog zur Aufgabe, `artifacts` die Ergebnisse.

---

### Schritt 12: Fehler auslösen (Edit and resend)

Der Inspector kann eine aufgezeichnete Anfrage **verändert** erneut senden, auch eine, die er selbst nie so senden würde.

**a) Methodenname aus A2A 0.3:**
1. Reiter **Traffic**, einen Eintrag **POST /** an den Lager-Agenten anklicken
2. **Edit and resend**
3. Im Text der Anfrage `"method": "SendMessage"` ändern in `"method": "message/send"`
4. **Send**

Es erscheint ein neuer Eintrag **POST /** mit dem Zusatz **resent**. Anklicken:

```json
{
  "error": { "code": -32601, "message": "Method not found" },
  "id": "...",
  "jsonrpc": "2.0"
}
```

**b) Ohne Versionsangabe:**
1. Erneut **Edit and resend** auf einen Eintrag **POST /**
2. In der Header-Zeile **A2a-Version** Name und Wert löschen
3. **Send**, den neuen Eintrag **resent** anklicken

```json
{
  "error": {
    "code": -32009,
    "message": "A2A version '0.3' is not supported by this handler. Expected version '1.0'.",
    ...
  }
}
```

| Fehler | Code | Ursache |
|---|---|---|
| Version fehlt | `-32009` | Header `A2A-Version` fehlt oder passt nicht. Ohne Header nimmt der Server die ältere Version 0.3 an |
| Method not found | `-32601` | Methodenname unbekannt. `message/send` war der Name in A2A 0.3, seit 1.0 heißt es `SendMessage` |
| Task not found | `-32001` | Die Task-ID ist dem Agenten unbekannt (z. B. nach einem Neustart, da die Tasks nur im Arbeitsspeicher liegen). Probieren Sie es mit **Get task** und einer erfundenen ID |

**Beobachten Sie:** Fehler kommen bei JSON-RPC **nicht** als HTTP-Fehlercode, sondern als Feld `error` in einer Antwort mit HTTP-Status **200**. Das kennen Sie von MCP.

---

## Reflexionsfragen

- Welche Informationen braucht der Inspector mindestens, um einen Fachagenten zu beauftragen? (Vergleichen Sie mit dem Startbefehl `-a 127.0.0.1:9999`.)

- Was ist der Unterschied zwischen `messageId`, `taskId` und `contextId`? Wer vergibt welche ID?

- Beim MCP Inspector gab es für jedes Tool ein Formular mit Pflichtfeldern. Warum gibt es das beim A2A Inspector nicht?

- Im Inspector wählen **Sie** den Fachagenten. Wer übernimmt diese Auswahl im Lab mit `planungs_agent_ollama.py`, und welche Informationen hat er dafür?

- Warum sehen Sie im Inspector den Werkzeugaufruf `tools/call` der Fachagenten nicht?

- Am Verkehr im Reiter **Traffic** erkennen Sie nicht, ob hinter einem Fachagenten ein LLM oder einfache Regeln stecken. Woran könnten Sie es trotzdem merken? (Tipp: Senden Sie dieselbe Nachricht zweimal, und versuchen Sie `Ich brauche 50 Kabel in Scharlach`.)

- Die Fachagenten prüfen nicht, **wer** ihnen schreibt. Jeder, der Port 9998 erreicht, kann Bestellungen freigeben. Welche Felder der Agent Card würden das ändern? (Tipp: Im Bereich **Connection** bietet der Inspector bereits **Auth** mit Bearer token, Basic und API key an.)

---

## Fehlerbehebung

- *Die Agent Card lädt nicht („connection refused“ o. ä.):* Laufen die Fachagenten in Fenster 1 (`python fachagenten_starten.py`)? Adresse und Port prüfen (9999, 9998, 9997).
- *Browser zeigt einen Fehler zur Anmeldung oder zum Token:* Die vollständige Adresse aus dem Terminal verwenden, inklusive `?token=...`. Nach einem Neustart des Inspectors gilt ein neuer Token.
- *Port 8080 ist belegt:* Inspector mit `--port 8081` starten.
- *Saved agents sind leer:* Die Liste hängt an der Adresse im Browser. `localhost:8080` und `127.0.0.1:8080` gelten als verschieden.
- *Zustand bleibt bei input-required, obwohl Sie geantwortet haben:* Stand unter dem Nachrichtenfeld **Continues task …**? Nach **New conversation** beginnt eine neue Aufgabe.

---

## Anhang (optional): Dieselben Nachrichten von Hand mit PowerShell und curl.exe

Wer ohne zusätzliches Werkzeug arbeiten möchte, kann die Nachrichten auch selbst schreiben. Die fertigen Anfragen liegen im Ordner `anfragen\` des Projektordners (Fachagenten laufen in Fenster 1).

> **Hinweis zu Umlauten:** Windows PowerShell 5.1 liest Antworten ohne Zeichensatzangabe als ISO-8859-1. Aus „prüft“ wird dann „prÃ¼ft“. Übertragen wird korrekt in UTF-8. Mit PowerShell 7 (`pwsh`) erscheinen die Umlaute richtig.

**Agent Cards aller Fachagenten abrufen:**
```powershell
cd C:\akademietag_2026\a2a_basics\a2a-demo
$agenten = Get-Content .\agenten.json -Raw | ConvertFrom-Json
foreach ($a in $agenten.PSObject.Properties) {
    $c = Invoke-RestMethod "$($a.Value)/.well-known/agent-card.json"
    "{0,-11} {1,-34} {2}" -f $a.Name, $c.name, $c.skills[0].id
}
```

**Auftrag senden (SendMessage):**
```powershell
$h = @{ "A2A-Version" = "1.0" }
$r = Invoke-RestMethod -Method Post -Uri http://127.0.0.1:9999/ -Headers $h `
       -ContentType "application/json; charset=utf-8" -InFile .\anfragen\01_send_message.json
$r.result.task.status.state                 # TASK_STATE_COMPLETED
$r.result.task.artifacts[0].parts[0].text   # 30 Stück angefragt, 45 Stück auf Lager: ausreichend.
```

Die übrigen Dateien funktionieren genauso: `02_rueckfrage_ausloesen.json` und `03_data_part.json` an Port 9999, `05_bestellung.json` an Port **9998**, `06_raum.json` an Port **9997**.

**Rückfrage beantworten (Folgenachricht mit taskId):**
```powershell
$r = Invoke-RestMethod -Method Post -Uri http://127.0.0.1:9999/ -Headers $h `
       -ContentType "application/json; charset=utf-8" -InFile .\anfragen\02_rueckfrage_ausloesen.json
$task = $r.result.task                      # TASK_STATE_INPUT_REQUIRED
$body = @{
  jsonrpc = "2.0"; id = 5; method = "SendMessage"
  params  = @{ message = @{
      role = "ROLE_USER"; messageId = [guid]::NewGuid().ToString()
      taskId = $task.id; contextId = $task.contextId
      parts = @( @{ text = "rot" } ) } }
} | ConvertTo-Json -Depth 10
$r = Invoke-RestMethod -Method Post -Uri http://127.0.0.1:9999/ -Headers $h `
       -ContentType "application/json; charset=utf-8" -Body $body
$r.result.task.artifacts[0].parts[0].text   # 50 Stück angefragt, 32 Stück auf Lager: es fehlen 18 Stück.
```

**Streaming beobachten (SendStreamingMessage):**

> In Windows PowerShell 5.1 ist `curl` ein Alias für `Invoke-WebRequest`. Schreiben Sie deshalb ausdrücklich **`curl.exe`**.

```powershell
curl.exe -N -H "Content-Type: application/json" -H "A2A-Version: 1.0" `
         --data-binary "@anfragen\04_streaming.json" http://127.0.0.1:9999/
```

Es erscheinen nacheinander vier Zeilen `data: {...}` (Task SUBMITTED, statusUpdate WORKING, artifactUpdate, statusUpdate COMPLETED). `-N` schaltet die Pufferung ab, damit Sie jedes Ereignis sofort sehen. Dieser Befehl eignet sich auch zur Fehlersuche: Er zeigt, was ein Fachagent **tatsächlich** sendet, unabhängig von jedem Client.

---

## Autoren und Urheberrecht
- Created by: Michael Lotter
- Date: 11/2026
- Version: v2.0 (A2A Inspector 1.0.0-alpha.2 statt PowerShell-Übung, PowerShell/curl als Anhang)

![line](images/banner.png)
<p align="center">
<a href="09_a2a_wireshark.md"><img src="images/previous.png" width="150px"></a>
</p>
