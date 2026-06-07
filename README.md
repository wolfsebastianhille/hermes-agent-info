# Was ist Hermes Agent?

Hermes Agent ist ein quelloffenes KI-Agenten-Framework von **Nous Research**. Es läuft im Terminal, in Messaging-Plattformen und in IDE-Workflows und kann mit Werkzeugen wie Dateioperationen, Terminalbefehlen, Webzugriff, Browser-Automation, GitHub, Kalendern, Dokumenten und weiteren Integrationen arbeiten.

Kurz gesagt: Hermes ist nicht nur ein Chatbot, sondern ein ausführender KI-Agent, der Aufgaben planen, Werkzeuge benutzen, Ergebnisse prüfen und über Sitzungen hinweg Kontext behalten kann.

## Kernideen

- **Tool-Nutzung:** Hermes kann echte Aktionen ausführen, zum Beispiel Dateien lesen und schreiben, Shell-Befehle ausführen, Repositories verwalten oder Webinhalte abrufen.
- **Skills:** Wiederverwendbare Arbeitsabläufe werden als Skills gespeichert. Dadurch kann Hermes aus erfolgreichen Vorgehensweisen lernen und sie später erneut anwenden.
- **Persistente Erinnerung:** Hermes kann stabile Nutzerpräferenzen, Umgebungsdetails und wiederkehrende Arbeitsweisen über Sitzungen hinweg behalten.
- **Provider-unabhängig:** Hermes kann mit vielen LLM-Anbietern arbeiten, unter anderem OpenRouter, Anthropic, OpenAI, Nous, DeepSeek, Google Gemini und lokalen Modellen.
- **Multi-Plattform-Gateway:** Derselbe Agent kann über Telegram, Discord, Slack, WhatsApp, Signal, Matrix, E-Mail und weitere Plattformen genutzt werden.
- **Profile:** Mehrere getrennte Hermes-Profile können eigene Konfigurationen, Erinnerungen, Skills und Sitzungen besitzen.
- **Erweiterbarkeit:** Hermes unterstützt Plugins, MCP-Server, Webhooks, Cronjobs und eigene Tools.

## Wofür kann man Hermes verwenden?

Hermes eignet sich für Aufgaben wie:

- Softwareentwicklung und Debugging
- GitHub-Workflows wie Repositories, Pull Requests und Issues
- Recherche und Zusammenfassungen
- Systemadministration
- Datenanalyse
- Dokumentation und Content-Erstellung
- Automatisierungen und geplante Aufgaben
- Smart-Home- oder Messaging-Integrationen

## Beispiel

Ein Nutzer kann Hermes bitten:

> Erstelle eine Markdown-Datei, lege ein neues GitHub-Repository an und pushe die Datei dorthin.

Hermes kann dann die GitHub CLI verwenden, lokal ein Repository initialisieren, Dateien schreiben, committen und den Inhalt auf GitHub veröffentlichen.

## Offizielle Quellen

- Dokumentation: <https://hermes-agent.nousresearch.com/docs>
- GitHub: <https://github.com/NousResearch/hermes-agent>

---

Erstellt mit Hermes Agent am 2026-06-07.
