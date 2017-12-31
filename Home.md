# Vorbereitung für die Verwendung der gitignore Datei
## Branch auf aktuellen Stand bringen
1. Unstaged Changes überprüfen
2. Commits überprüfen

## Ablauf in der Shell
1. In lokales git Verzeichnis des Projekts gehen
2. git rm -r --cached . ausführen (Löscht alle getrackten Dateien --> der Punkt am ende ist nötig!)
3. git add . ausführen (Trackt alle Dateien, mit Ausnahme der in .gitignore aufgeführten Dateien und Ordnern)

Die .gitignore Datei muss sich im lokalen Repository "Praktikum Programmieren" befinden

