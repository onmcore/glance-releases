# Datenschutzrichtlinie

_Zuletzt aktualisiert: 2027-01-01_

[English](PRIVACY.md) | [한글](PRIVACY.ko.md) | [日本語](PRIVACY.ja.md) | [Deutsch](PRIVACY.de.md)

Glance ist eine Windows-Desktop-Anwendung, die darauf ausgelegt ist, möglichst wenige Daten zu erfassen.

## Was Glance automatisch sendet

- **Updateprüfungen.** Um Updates anbieten zu können, fragt Glance bei `glance-api.onmcore.com` ab, ob eine neuere Version vorhanden ist, und sendet dabei nur die **aktuelle Version, das Betriebssystem und die CPU-Architektur**. Dies ist erforderlich, um das korrekte Update bereitzustellen, und wird nicht verwendet, um Sie zu identifizieren.
- **Git-Versionsprüfung.** Beim Öffnen der Einstellungen fragt Glance die öffentliche API von GitHub ab, um die neueste Git-Version zu erhalten, damit Sie darüber informiert werden können, wenn Ihre Version veraltet ist. Es werden keine persönlichen Daten gesendet.
- **Profilbilder.** Um neben Commit-Autoren Bilder anzuzeigen, fragt Glance [Gravatar](https://gravatar.com) mit einem **Hash der E-Mail-Adresse des Autors** ab. Wenn Sie ein GitHub- oder GitLab-Konto verbunden haben und Gravatar kein Bild hat, fragt Glance stattdessen diesen Dienst (GitLab anhand der E-Mail-Adresse des Autors).
- **Automatisches Abrufen.** Glance ruft von den von Ihnen konfigurierten Git-Remotes ab, standardmäßig alle drei Minuten. Das Intervall können Sie in den Einstellungen ändern oder das Abrufen dort abschalten.
- **Verbundene Konten.** Nachdem Sie GitHub oder GitLab verbunden haben, fragt Glance diesen Dienst regelmäßig nach Ihren Pull Requests bzw. Merge Requests und Benachrichtigungen.
- **Bilder in Dokumenten.** Wenn Sie einen Pull Request oder eine Markdown-Datei mit Bildern aus dem Web öffnen, lädt Glance diese von der dort angegebenen Adresse.

Wie bei jeder Netzwerkanfrage können diese Dienste Ihre IP-Adresse sehen.

## Was Sie optional senden können

- **Absturzberichte (nur Stable- und Preview-Kanäle).** Glance sendet Absturzberichte nicht automatisch — es gibt keine Hintergrundtelemetrie und keine Einstellung, um diese zu aktivieren. Falls Glance abstürzt oder das Anwendungsfenster auf einen unerwarteten Fehler stößt, wird immer ein Popup angezeigt, das Sie fragt, ob Sie einen Diagnosebericht an unseren Fehlererfassungsanbieter [Sentry](https://sentry.io) (in den USA gehostet) senden möchten, **bevor** etwas gesendet wird. Ein Bericht kann enthalten: die Fehlermeldung und Stack-Trace, Ihr Betriebssystem und Ihre App-Version, eine pseudonyme Gerätekennung, und — da Glance ein Entwicklerwerkzeug ist — **die Dateipfade und Git-Branchennamen, die zu diesem Zeitpunkt offen waren**. Ihr Windows-Benutzername wird vor dem Senden entfernt; andere Pfade und Namen werden nicht entfernt. Das Ablehnen sendet nichts; beim nächsten Absturz wird erneut danach gefragt.
- **Fehlerberichte.** Wenn Sie die Funktion „Fehler melden" in der App verwenden (Hilfemenü oder die Schaltfläche „Melden" bei einigen Fehlermeldungen), sendet Glance das, was Sie eingegeben haben, plus — nur wenn Sie die Kontrollkästchen aktiviert lassen — einen aktuellen Auszug aus den Protokollen und einen Screenshot des Anwendungsfensters. Sie sehen immer eine Vorschau von genau dem, was gesendet wird, **bevor** Sie absenden. Dies wird über einen Cloudflare Worker an ein **privates** GitHub-Repository gesendet, das nur der Entwickler einsehen kann; es wird nicht automatisch veröffentlicht.
- **KI-Funktionen.** KI-Review und KI-Aufgaben führen das Kommandozeilenwerkzeug Claude Code oder Codex aus, das Sie selbst installiert und angemeldet haben. Der Diff, die von der KI gelesenen Dateien des Repositorys und Ihre Anweisungen werden über dieses Werkzeug mit Ihrem eigenen Konto an **Anthropic oder OpenAI** gesendet. Beim Review eines Pull Requests erhält das Werkzeug außerdem das Token Ihres verbundenen GitHub- oder GitLab-Kontos, damit es den Pull Request lesen kann. KI-Aufgaben laufen nur, wenn Sie sie starten. Ein KI-Review läuft, wenn Sie es starten, oder automatisch in Repositorys, für die Sie das automatische Review eingeschaltet haben.
- **Issue-Tracker.** Wenn Sie Jira verbinden, liest Glance die Issues, die Sie mit einer Aufgabe verknüpfen.

## Was auf Ihrem Gerät verbleibt

- Einstellungen, Fenster-Status und die Liste der von Ihnen geöffneten Repositories werden **nur lokal** gespeichert und nie übertragen.
- Glance benötigt **kein Konto** und erfasst keine allgemeine Nutzungsanalytik.

## Ihre Repositories

Glance liest und schreibt in Ihre lokalen Git-Repositories auf Ihrem Computer. Glance sendet deren Inhalte nie an uns. Inhalte verlassen Ihren Computer nur, wenn Sie pushen oder Git LFS verwenden, etwas in einem Pull Request veröffentlichen, die oben beschriebenen KI-Funktionen nutzen oder sie in einen Fehlerbericht aufnehmen. Absturzberichte können Datei*pfade* und *Branchennamen* enthalten, aber nicht den Inhalt der Dateien. Der Netzwerkzugriff auf Git-Remote-Repositories (fetch / push / clone) erfolgt **direkt zu den von Ihnen konfigurierten Remotes**, genau wie Git selbst — Glance schaltet sich nicht dazwischen.

## Dritte

- **Sentry, Inc.** (Vereinigte Staaten) — verarbeitet Absturzberichte wie oben beschrieben.
- **Cloudflare** — leitet die Übermittlung von Fehlerberichten und Updateprüfungen weiter.
- **GitHub** — hostet das private Repository, an das Fehlerberichte gesendet werden, und stellt die öffentliche API bereit, die für die neueste Git-Versionsprüfung abgefragt wird.
- **Gravatar** — stellt Profilbilder bereit.
- **Anthropic, OpenAI, GitHub, GitLab, Atlassian** — nur wenn Sie die KI-Funktionen nutzen oder ein Konto verbinden; es gilt Ihre eigene Vereinbarung mit dem jeweiligen Dienst.

## Änderungen

Falls diese Richtlinie geändert wird, wird die aktualisierte Version in diesem Repository veröffentlicht.

## Kontakt

Fragen: glance@onmcore.com
