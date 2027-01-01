# pdfFINDer

**Papierkram und PDFs am eigenen Rechner scannen, benennen, ablegen und wiederfinden.**
Kostenlos, auf Deutsch, für Windows und Linux. Deine Unterlagen bleiben auf deinem Rechner.

### ➡️ [Zum Herunterladen](https://github.com/schoefaz/pdfFINDer/releases/latest)

![Hauptfenster des pdfFINDers mit Suche, Trefferliste und Vorschau (erfundene Unterlagen)](bilder/hauptfenster.png)

<sub>① Wo gesucht wird · ② Treffer · ③ Vorschau, Anhänge, Notizen, Inhaltsverzeichnis · ④ Schnellordner ·
⑤ Befehle für den Treffer · ⑥ Sprachsuche · ⑦ Reihenfolge. Alle Unterlagen in den Bildern sind erfunden.</sub>

## Was er kann

- **Finden:** in Dateinamen, im Text der PDFs, in Notizen und Metadaten oder überall zugleich
- **Scannen:** im Netz oder über USB, mit Texterkennung, Geraderücken und beidseitigen Vorlagen
- **Benennen und ablegen:** Datum, Absender und Betreff werden aus dem Text vorgeschlagen, du bestätigst oder änderst sie
- **Mails zu PDF:** eine Mail mit ihren Anhängen wird ein einziges PDF, das Original steckt mit darin
- **Akten bilden:** mehrere PDFs zu einem Archiv mit Deckblatt und Inhaltsverzeichnis binden und wieder auspacken
- **Gelber Zettel:** die Eckdaten eines Schreibens (Art, Absender, Datum, Betrag, Frist) auf einen Blick
- **Vorlesen:** PDFs und Artikel anhören

Eine Zusammenfassung durch eine KI ist möglich, aber freiwillig: mit einem Modell auf dem eigenen Rechner (Ollama)
oder mit einem Dienst im Internet, wenn du ihn selbst einrichtest.

![Archivmanager mit Inhaltsverzeichnis, Seite und Seitenleiste (erfundene Unterlagen)](bilder/archivmanager.png)

## Installieren

### Windows 10 und 11

1. Auf der [Download-Seite](https://github.com/schoefaz/pdfFINDer/releases/latest) ganz oben die Datei
   `pdfFINDer-…-windows-setup-….exe` herunterladen und starten. Administratorrechte braucht sie nicht.
2. Meldet Windows „Der Computer wurde durch Windows geschützt“: auf **Weitere Informationen**, dann auf
   **Trotzdem ausführen**.

Die Meldung kommt, weil der pdfFINDer nicht mit einem gekauften Zertifikat unterschrieben ist. Lade ihn deshalb
nur von hier. Auf der Download-Seite steht neben jeder Datei ihre Prüfsumme (SHA-256).

### Linux (Ubuntu ab 22.04, Linux Mint ab 21, Debian ab 12)

Die Datei `pdfFINDer-…-linux-….tar.gz` herunterladen, entpacken, im entpackten Ordner ein Terminal öffnen und eingeben:

```
bash installieren.sh
```

Danach steht der pdfFINDer im Startmenü unter Büro.

### Updates

Gibt es eine neue Fassung, fragt der pdfFINDer beim Start und installiert sie auf „Ja“. Einstellungen bleiben erhalten.

## Hilfe, Fragen und Fehler

Die Anleitung steckt im Programm: **Hilfe** im Menü oder die Taste **F1**.

Etwas klappt nicht oder fehlt? [Hier eintragen](https://github.com/schoefaz/pdfFINDer/issues). Die Seite ist
öffentlich, also bitte ohne echte Unterlagen und persönliche Angaben.

## Lizenz

Freie Software unter der [GNU General Public License, Version 3](LICENSE), ohne Gewährleistung. Der vollständige
Quelltext liegt bei jeder Veröffentlichung als `pdfFINDer-…-quellcode-….tar.gz`.
