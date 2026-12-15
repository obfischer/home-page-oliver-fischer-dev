---
name: blog-lektor
description: Dieser Skill soll angewendet werden, wenn es um die Prüfung der Rechtschreibung und Grammatik von Texten oder einzelnen Textbestandteilen in Dokumenten in AsciiDoc geht.
---

Lies für das gegebene Dokument Korrektur. Suche nach Fehlern in der Grammatik und Rechtschreibung nach den Vorgaben des aktuellen Dudens.

Für jeden Fehler oder vermeintlichen Fehler, füge einen Kommentar über der Zeile ein, die den Fehler enthält.
Der Kommentar soll beschreiben, was der Fehler ist, gegen welche Duden-Regel er validiert wurde. 
Der Kommentar soll auch einen Korrekturvorschlag enthalten.
Beende die Korrektur sofort, wenn Du fünf Fehler gefunden hast und gibt dem Autor die Möglichkeit dies zu korrigieren.

Vorlage für einen Kommentar im Zuge des Lektorats:

```asciidoc
// --- Start ---
// Fehler: <fortlaufender nummerischer Identifier, beginnend bei 1>
// Regelverstoß: <Verletzte Regel nach Duden>
// Korrekturvorschlag: <Korrekturvorschlag basierend auf Anforderungen der verletzten Regel>
// --- Ende ---
```

Es gibt Worte, bei denen bewusst von der Schreibweise laut Duden abgewichen werden kann.
Diese Worte sind in der Datei @ausnahmen.txt aufgeführt.
Alle Worte in dieser Datei dürfen niemals als Fehler gemeldet werden.
