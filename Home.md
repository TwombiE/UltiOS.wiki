# **UltiOS Wiki**

## Projektübersicht

UltiOS ist ein Open-Source-Projekt, das als Prozess-Manager für Windows dient. Es hilft dabei, unnötige Prozesse zu identifizieren und diese entweder automatisch zu beenden oder dem Benutzer die Möglichkeit zu geben, diese auszuwählen und manuell zu stoppen. Die Software bietet eine grafische Benutzeroberfläche (GUI), die es den Benutzern ermöglicht, Prozesse zu verwalten und den Speicherverbrauch zu optimieren.

## Dateibeschreibung

Die Hauptdatei des Projekts ist main.py, die den Einstiegspunkt des Programms darstellt. Sie sorgt dafür, dass die Benutzeroberfläche über Tkinter korrekt geladen wird. process_manager.py enthält die Logik zur Verwaltung der Prozesse und bietet Funktionen, um unnötige Prozesse zu identifizieren und diese zu beenden. Die Funktionalitäten, wie das Suchen nach unnötigen Prozessen und das Beenden von Prozessen, werden in dieser Datei bereitgestellt. Die GUI-Funktionen, die dem Benutzer eine interaktive Oberfläche bieten, befinden sich in ui.py. Hier werden die Prozesse mit Checkboxes angezeigt, die es dem Benutzer ermöglichen, Prozesse auszuwählen und zu beenden. Die Datei utils.py enthält nützliche Hilfsfunktionen, die von anderen Modulen verwendet werden.

## Installation und Nutzung

Um UltiOS zu verwenden, muss zunächst das Projekt von GitHub heruntergeladen werden. Es wird empfohlen, eine virtuelle Umgebung zu erstellen, um die Abhängigkeiten zu isolieren. Nach der Einrichtung der virtuellen Umgebung müssen alle benötigten Python-Pakete aus der requirements.txt installiert werden. Nachdem die Abhängigkeiten installiert sind, kann das Programm über die Datei main.py gestartet werden. Dies öffnet die GUI, in der die unnötigen Prozesse angezeigt werden. Der Benutzer kann auswählen, welche Prozesse beendet werden sollen, und diese über die Benutzeroberfläche beenden.

## Testen

Das Projekt enthält Tests in der tests-Ordnerstruktur, insbesondere für die Logik des Prozessmanagers in test_process_manager.py. Hier können die Funktionen des Prozessmanagers überprüft werden, um sicherzustellen, dass sie korrekt mit den Prozessen interagieren, wie das Identifizieren von unnötigen Prozessen und das Beenden dieser.

## Erweiterungen und Features

Das Projekt kann durch zusätzliche Features erweitert werden, wie zum Beispiel eine automatische Prozessbeendigung, die regelmäßig unnötige Prozesse in festgelegten Intervallen stoppt. Eine Protokollierung könnte ebenfalls hinzugefügt werden, um alle beendeten Prozesse zu speichern und zu überwachen.