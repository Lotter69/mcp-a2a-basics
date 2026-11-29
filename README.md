# MCP- und A2A-Basics

Lernmaterial zum Zusammenspiel von LLM, Werkzeugen und Agenten, am durchgehenden Beispiel eines Patchkabel-Lagerbestands im Netzwerklabor.

| Teil | Frage | Protokoll | Start |
|---|---|---|---|
| Teil 1: MCP-Basics | Wie benutzt ein LLM ein **Werkzeug**? | Model Context Protocol (MCP) | [01_lab.md](01_lab.md) |
| Teil 2: A2A-Basics | Wie beauftragt ein Agent einen **anderen Agenten**? | Agent2Agent-Protokoll (A2A) | [06_a2a_lab.md](06_a2a_lab.md) |

```
Teil 1:  Benutzer ──> MCP-Client + LLM ──MCP──> MCP-Server mit 3 Tools (Bestand, Katalog, Raumbelegung)
                      (LLM wählt das Tool)

Teil 2:  Benutzer ──> Orchestrator + LLM ══A2A══> Lager-Agent        :9999 ──MCP──> Tool Bestand
                      (LLM wählt den      ══A2A══> Bestell-Agent      :9998 ──MCP──> Tool Katalog
                       Fachagenten)       ══A2A══> Raumbuchungs-Agent :9997 ──MCP──> Tool Raumbelegung
```

| Rolle | im Beispiel | Protokoll | LLM |
|---|---|---|---|
| **Orchestrator** | Laborplanungs-Agent (`planungs_agent_ollama.py`) | A2A-Client | ja |
| **Fachagent** | Lager-, Bestell-, Raumbuchungs-Agent | A2A-Server + MCP-Client | nein (Regeln) |
| **Werkzeug** | `mcp_server.py` | MCP-Server | nein |

> **Merksatz:** MCP verbindet einen Agenten mit seinen Werkzeugen. A2A verbindet einen Agenten mit einem Kollegen.

## Kapitel

| Nr. | Kapitel | Art | Inhalt |
|---|---|---|---|
| 01 | [Hinführung zu MCP](01_lab.md) | Hinführung + Labs | Einrichtung, einfacher API-Call ohne MCP, LLM wählt zwischen drei MCP-Tools |
| 02 | [Werkzeugkasten des MCP-Servers](02_tool.md) | Sachwissen | drei Tools: Tool-Beschreibung, Tool-Funktion, Handler |
| 03 | [Systemarchitektur mit MCP und LLM](03_architecture.md) | Sachwissen | Sequenzdiagramm, Datenfluss |
| 04 | [LLM-Kommunikation mit Wireshark](04_client_llm.md) | Laborübung | Mitschnitt Client ↔ Ollama |
| 05 | [MCP-Kommunikation mit dem Inspector](05_inspector.md) | Laborübung | initialize, tools/list, tools/call |
| 06 | [Hinführung zu A2A](06_a2a_lab.md) | Hinführung + Labs | Rollen, Agent und Harness, drei Agent Cards (Discovery), Fachagenten ohne LLM beauftragen (Tasks, Rückfrage, Freigabe, Ablehnung, Streaming), Orchestrator mit LLM wählt den Fachagenten |
| 07 | [Bausteine eines A2A-Agenten](07_a2a_agent.md) | Sachwissen | Agent Card, Skills, AgentExecutor, Parts, Artefakte, JSON-RPC-Methoden, Regeln der drei Fachagenten |
| 08 | [Systemarchitektur mit A2A, MCP und LLM](08_a2a_architecture.md) | Sachwissen | Sequenzdiagramme ohne und mit LLM, Task-Lebenszyklus, Werkzeug oder Kollege, Agent und Harness, Vertrauen |
| 09 | [A2A-Kommunikation mit Wireshark](09_a2a_wireshark.md) | Laborübung | Discovery von drei Agent Cards, SendMessage, Freigabe-Rückfrage, Streaming, Auswahl des LLM im Mitschnitt |
| 10 | [A2A-Kommunikation mit dem A2A Inspector](10_a2a_inspector.md) | Laborübung | Gegenstück zum MCP Inspector: Agent Cards prüfen, Aufträge, Rückfrage, Freigabe, Streaming, Traffic, Fehler; Anhang PowerShell und curl.exe |
| Zusatz | [Vorschläge für weitere Fachagenten](zusatz_fachagenten.md) | Hintergrund | Öffentliche Verzeichnisse und eigene Fachagenten zum Ausbauen |

## Ordner

| Ordner | Inhalt |
|---|---|
| `code/` | Code zu Teil 1 (MCP) |
| `code_a2a/` | Code zu Teil 2 (A2A), mit eigener `requirements.txt`: drei Fachagenten, `fachagenten_starten.py`, `agenten.json`, Client ohne LLM, Orchestrator mit Ollama; `anfragen/` enthält rohe JSON-RPC-Anfragen für den Anhang von Kapitel 10 |
| `images/` | banner.png, next.png, previous.png (für beide Teile) |

## Voraussetzungen und Versionen

- Windows mit PowerShell, Python 3.11 oder höher
- Ollama mit `qwen2.5-coder:3b` (lokal, kein API-Schlüssel nötig)
- Für die Laborübungen: Wireshark mit Npcap (Loopback), Node.js (MCP Inspector), A2A Inspector ab 1.0.0-alpha.2 (eine Programmdatei, kein Python/Node nötig)
- Jeder Teil hat eine eigene `requirements.txt` und eine eigene virtuelle Umgebung
  - Teil 1: `mcp` 2.x, `ollama` 0.6.x
  - Teil 2: `a2a-sdk` 1.3.x (A2A-Spezifikation 1.0), `mcp` 2.x, `uvicorn`, `ollama` 0.6.x

Getestet 11/2026.

## Vorschlag für einen Workshop-Ablauf (Teil 2, ca. 3 Stunden)

| Zeit | Inhalt |
|---|---|
| 0:00 | Rückblick Teil 1: das Werkzeug. Frage: Was ändert sich, wenn das Gegenüber selbst entscheidet? |
| 0:15 | Kapitel 06: Rollen, Einrichtung und Lab 01 (Agent Cards im Browser) |
| 0:35 | Lab 02 (Client ohne LLM): Sie sind der Orchestrator, Zustände bei drei Fachagenten selbst auslösen |
| 1:05 | Kapitel 07: Code des Lager-Agenten lesen, Regeln der anderen Fachagenten vergleichen |
| 1:25 | Lab 03: Orchestrator mit LLM wählt den Fachagenten |
| 1:45 | Pause |
| 1:55 | Kapitel 08: Sequenzdiagramm gemeinsam nachzeichnen, Werkzeug oder Kollege |
| 2:15 | Kapitel 09 (Wireshark) oder Kapitel 10 (A2A Inspector), je nach Gruppe |
| 2:45 | Reflexion und Transfer, z. B. Klassenfahrt: Wer ist Orchestrator, welche Fachagenten, welche Werkzeuge? |

## Lizenz

MIT, siehe [LICENSE](LICENSE).
