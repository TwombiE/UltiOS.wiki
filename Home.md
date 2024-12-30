UltiOS Wiki
Projektübersicht
UltiOS ist ein Open-Source-Projekt, das als Prozess-Manager für Windows dient. Es hilft dabei, unnötige Prozesse zu identifizieren und automatisch zu beenden oder manuell auszuwählen und zu stoppen. Die Software bietet eine grafische Benutzeroberfläche (GUI), die es Benutzern ermöglicht, die Prozesse zu verwalten und den Speicherverbrauch zu optimieren.

Verzeichnisstruktur
css
Code kopieren
UltiOS/
├── src/
│   ├── __init__.py
│   ├── main.py
│   ├── process_manager.py
│   ├── ui.py
│   └── utils.py
├── tests/
│   ├── __init__.py
│   └── test_process_manager.py
├── README.md
└── requirements.txt
Dateibeschreibung
1. main.py
Funktion: Der Einstiegspunkt des Programms.
Aufgabe: Startet die Tkinter-GUI und sorgt dafür, dass die Benutzeroberfläche läuft.
Wichtigste Logik: Ruft die run() Methode der GUI auf.
python
Code kopieren
from ui import UltiOSUI

if __name__ == "__main__":
    ui = UltiOSUI()
    ui.run()
2. process_manager.py
Funktion: Verwaltet alle Funktionen zur Prozessüberwachung und Prozessbeendigung.
Wichtigste Methoden:
get_unnecessary_processes(): Sucht nach Prozessen, die hohe Systemressourcen verbrauchen und im Hintergrund laufen.
terminate_process(pid): Beendet einen Prozess basierend auf seiner Prozess-ID (PID).
auto_terminate_unnecessary_processes(): Beendet automatisch Prozesse, die als unnötig betrachtet werden.
python
Code kopieren
import psutil

class ProcessManager:
    def __init__(self):
        self.excluded_processes = ["explorer.exe", "svchost.exe", "System Idle Process"]

    def get_unnecessary_processes(self):
        """Finde unnötige Prozesse, die hohe Systemressourcen verbrauchen."""
        unnecessary_processes = []
        for proc in psutil.process_iter(attrs=['pid', 'name', 'memory_info', 'cpu_percent']):
            try:
                name = proc.info['name']
                pid = proc.info['pid']
                memory = proc.info['memory_info'].rss / (1024 * 1024)  # In MB
                cpu = proc.info['cpu_percent']
                if name not in self.excluded_processes and memory > 100 and cpu < 1:
                    unnecessary_processes.append({
                        "pid": pid,
                        "name": name,
                        "memory": round(memory, 2),
                        "cpu": cpu,
                    })
            except (psutil.NoSuchProcess, psutil.AccessDenied):
                continue
        return unnecessary_processes

    def terminate_process(self, pid):
        """Beendet den Prozess mit der angegebenen PID."""
        try:
            proc = psutil.Process(pid)
            proc.terminate()
            proc.wait()
            return True
        except (psutil.NoSuchProcess, psutil.AccessDenied) as e:
            raise RuntimeError(f"Fehler beim Beenden des Prozesses: {e}")
3. ui.py
Funktion: Erstellt und verwaltet die grafische Benutzeroberfläche (GUI) mit Tkinter.
Wichtigste Funktionen:
setup_ui(): Erstellt das Fenster, das die Prozesse mit Checkboxes anzeigt.
load_processes(): Lädt die Liste der unnötigen Prozesse und zeigt sie im Fenster.
terminate_selected_processes(): Beendet die ausgewählten Prozesse basierend auf der Benutzerwahl.
python
Code kopieren
import tkinter as tk
from tkinter import ttk, messagebox
from process_manager import ProcessManager

class UltiOSUI:
    def __init__(self):
        self.root = tk.Tk()
        self.root.title("UltiOS - Prozessmanager")
        self.root.geometry("700x500")
        self.manager = ProcessManager()
        self.check_vars = []  # Liste für Checkbox-Variablen
        self.processes = []  # Liste der gefundenen Prozesse

        # UI-Elemente erstellen
        self.setup_ui()

    def setup_ui(self):
        """Erstellt das UI mit einer Prozessliste und Buttons."""
        tk.Label(self.root, text="Laufende Prozesse", font=("Arial", 14)).pack(pady=10)

        # Scrollable Frame für Prozesse
        self.canvas = tk.Canvas(self.root)
        self.scrollbar = tk.Scrollbar(self.root, orient="vertical", command=self.canvas.yview)
        self.scrollable_frame = ttk.Frame(self.canvas)

        self.scrollable_frame.bind(
            "<Configure>",
            lambda e: self.canvas.configure(scrollregion=self.canvas.bbox("all"))
        )

        self.canvas.create_window((0, 0), window=self.scrollable_frame, anchor="nw")
        self.canvas.configure(yscrollcommand=self.scrollbar.set)

        self.canvas.pack(side="left", fill="both", expand=True)
        self.scrollbar.pack(side="right", fill="y")

        # Buttons
        btn_frame = tk.Frame(self.root)
        btn_frame.pack(pady=10)

        tk.Button(btn_frame, text="Prozesse laden", command=self.load_processes).pack(side=tk.LEFT, padx=5)
        tk.Button(btn_frame, text="Ausgewählte Prozesse beenden", command=self.terminate_selected_processes).pack(side=tk.LEFT, padx=5)

    def load_processes(self):
        """Lädt Prozesse in die Checkliste."""
        for widget in self.scrollable_frame.winfo_children():
            widget.destroy()

        self.check_vars.clear()
        self.processes = self.manager.get_unnecessary_processes()

        for process in self.processes:
            var = tk.BooleanVar(value=True)  # Checkbox standardmäßig aktiviert
            self.check_vars.append(var)
            frame = ttk.Frame(self.scrollable_frame)
            frame.pack(fill="x", padx=5, pady=2)

            chk = tk.Checkbutton(frame, variable=var)
            chk.pack(side="left")
            lbl = ttk.Label(frame, text=f"{process['name']} (PID: {process['pid']}, Speicher: {process['memory']} MB)")
            lbl.pack(side="left", padx=5)

    def terminate_selected_processes(self):
        """Beendet die ausgewählten Prozesse."""
        selected_processes = [
            process for process, var in zip(self.processes, self.check_vars) if var.get()
        ]

        if not selected_processes:
            messagebox.showinfo("Keine Auswahl", "Es wurden keine Prozesse zum Beenden ausgewählt.")
            return

        for process in selected_processes:
            try:
                self.manager.terminate_process(process["pid"])
                messagebox.showinfo(
                    "Erfolg", f"Prozess {process['name']} (PID: {process['pid']}) wurde beendet."
                )
            except Exception as e:
                messagebox.showerror(
                    "Fehler", f"Prozess {process['name']} (PID: {process['pid']}) konnte nicht beendet werden: {e}"
                )

        self.load_processes()  # Aktualisiere die Liste nach dem Beenden
4. requirements.txt
In dieser Datei sind alle Abhängigkeiten des Projekts aufgeführt:

makefile
Code kopieren
psutil==6.1.1
tkinter
Installation und Nutzung
1. Voraussetzungen
Python 3.x muss installiert sein.
Abhängigkeiten müssen über pip installiert werden.
2. Schritte zur Installation
Klonen des Repositories:

Klone das Repository von GitHub:
bash
Code kopieren
git clone https://github.com/DeinBenutzername/UltiOS.git
Virtuelle Umgebung einrichten (optional, empfohlen):

Erstelle eine virtuelle Umgebung:
bash
Code kopieren
python -m venv venv
Aktiviere die virtuelle Umgebung:
Windows: venv\Scripts\activate
Linux/Mac: source venv/bin/activate
Abhängigkeiten installieren:

Installiere alle benötigten Python-Pakete:
bash
Code kopieren
pip install -r requirements.txt
3. Programm ausführen
Starte das Programm:

Führe main.py aus, um die Benutzeroberfläche zu starten:
bash
Code kopieren
python src/main.py
Benutzung:

Prozesse laden: Klicke auf den Button „Prozesse laden“, um die Liste der unnötigen Prozesse anzuzeigen.
Prozesse beenden: Wähle die Prozesse aus, die du beenden möchtest, und klicke auf „Ausgewählte Prozesse beenden“, um sie zu stoppen.
Testen
Testen von process_manager.py
Testen der Methoden: Du kannst die Methoden von ProcessManager testen, um sicherzustellen, dass sie korrekt mit Prozessen interagieren:
get_unnecessary_processes: Gibt eine Liste von Prozessen zurück, die für das Beenden infrage kommen.
terminate_process: Beendet einen einzelnen Prozess.
Weitere Funktionen
Automatische Prozessbeendigung: Implementiere eine Funktion, die Prozesse in regelmäßigen Abständen automatisch beendet.
Protokollierung: Alle beendeten Prozesse werden in einer Log-Datei gespeichert.

