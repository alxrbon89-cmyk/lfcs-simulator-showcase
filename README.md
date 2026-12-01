# LFCS-Simulator

Prüfungstraining für die **LFCS** (Linux Foundation Certified System Administrator) an **echten virtuellen Maschinen**.
Jede Aufgabe wird im Browser-Terminal auf einer echten Ubuntu- oder CentOS-VM gelöst und danach automatisch am System
geprüft: nicht ob der Befehl stimmt, sondern ob das Ergebnis da ist.

**Stand:** voll funktionsfähig und seit Herbst 2026 im täglichen Einsatz für die Prüfungsvorbereitung, kein Prototyp
und kein halbfertiger Entwurf. Alle Aufgaben, Prüfpunkte und Störungen laufen auf echten VMs.

> Dieses Repository stellt das Projekt vor. **Der Quellcode ist nicht öffentlich**, Einsicht auf Anfrage.

*English version below.*

![Übersicht des Simulators](docs/bilder/uebersicht.png)

## Was der Simulator kann

- **187 Prüfungsaufgaben** über alle fünf LFCS-Themengebiete, dazu 48 Zusatz-Aufgaben und 5 Übungen zum Nachschlagen in
  man-Pages. Insgesamt **809 Prüfpunkte**, jede Aufgabe mit eigenem Zurücksetzen und ausführlicher Lösung.
- **Zwei Systeme:** Ubuntu 24.04 (apt, AppArmor, ufw) und CentOS Stream 9 (dnf, SELinux, firewalld).
- **Prüfungsmodus:** 20 Aufgaben wie in der echten Prüfung, gewichtet nach Themengebiet, 2 Stunden Countdown,
  automatische Abgabe, bestanden ab 67 %.
- **Übungsprüfung:** 20 gemischte Aufgaben, mit Auswertung „Mit Prüfungszeit (2 Std.)“.
- **Störungssuche:** echte Fehler werden auf der VM eingebaut und müssen gefunden und behoben werden, in drei Stufen.
- **Tagesplan:** Wiederholung mit wachsendem Abstand, höchstens 12 Aufgaben am Tag, Phasen bis zum Prüfungsdatum.
- **Neustart-Check:** prüft, ob eine Lösung dauerhaft eingerichtet ist und einen Neustart übersteht.
- **Übungssitzung:** Alles, was beim Üben auf den VMs entsteht, wird beim Verlassen zurückgenommen.
- **Lernhilfen**, einzeln abschaltbar, im Prüfungsmodus aus: Hinweise in Stufen, Werkzeug-Frage, Lösung zum Ausfüllen,
  Tipp bei gescheitertem Prüfpunkt, Zeitziel mit Bestzeit, Befehl erklären.
- **Rundenbilanz** mit Prüfungscheck: Hätte die Zeit zum Bestehen gereicht?
- **Zweisprachig** (Deutsch/Englisch), helles und dunkles Erscheinungsbild.

## Bilder

*Beispiel-Lernstand. Die Terminal-Ausgaben stammen aus der Lösung der jeweiligen Aufgabe und wurden auf einer Übungs-VM
gemessen.*

**Aufgabe mit Browser-Terminal: LVM-Volume im laufenden Betrieb vergrößern, geprüft am System**

![Aufgabe mit Terminal](docs/bilder/aufgabe.png)

**Rundenbilanz mit Prüfungscheck**

![Rundenbilanz](docs/bilder/bilanz.png)

**Störungssuche: Auswahl nach Schwierigkeit und Thema**

![Störungssuche](docs/bilder/stoerungssuche.png)

**Laufende Störung: Meldung wie vom Kunden, Hilfen in Stufen, Fehlersuche im Terminal**

![Laufende Störung](docs/bilder/stoerung-aktiv.png)

## Aufbau

```
Browser (React)  ──HTTP/WebSocket──►  Lab-Bridge (Node.js)  ──SSH──►  Übungs-VMs
  Aufgaben, Terminal (xterm.js),        Terminal, Prüfen,              Ubuntu 24.04
  Plan, Auswertung                      Zurücksetzen, Sitzung          CentOS Stream 9
```

| Teil | Technik |
|---|---|
| Oberfläche | React 19, TypeScript, Vite, Tailwind CSS, zustand, xterm.js — rund 12.500 Zeilen |
| Bridge | Node.js, Express, ws, ssh2, Bash-Skripte auf den VMs — rund 3.800 Zeilen |
| Aufgaben und Störungen | je eine JSON-Datei: Text (DE/EN), Zurücksetzen, Prüfpunkte, Lösung, Erklärung |
| Lernstand | im Browser, automatische Sicherung als Datei über die Bridge |

## Wie eine Aufgabe geprüft wird

Jede Aufgabe beschreibt, wie die VM vorbereitet wird, und mit welchen Befehlen das Ergebnis geprüft wird. Ein Prüfpunkt
gilt als erfüllt, wenn sein Befehl mit dem Rückgabewert 0 endet. Gekürzter Auszug:

```json
{
  "title": "LVM: Volume samt Dateisystem im laufenden Betrieb vergrößern",
  "domain": "Storage",
  "target": "ubuntu",
  "points": 5,
  "reset": ["… zwei Platten, Volume Group vglager, Volume lvarchiv mit 100 MB, eingehängt unter /mnt/archiv …"],
  "checks": [
    { "desc": "lvarchiv ist rund 200 MB groß",
      "cmd": "S=$(sudo lvs --noheadings --units m --nosuffix -o lv_size vglager/lvarchiv | …); test \"$S\" -ge 196 && test \"$S\" -le 220" },
    { "desc": "Das Dateisystem nutzt den neuen Platz (über 170 MB)",
      "cmd": "mountpoint -q /mnt/archiv && test \"$(df -m --output=size /mnt/archiv | tail -1 | tr -d ' ')\" -gt 170" }
  ]
}
```

Die Bridge führt Zurücksetzen und Prüfpunkte per SSH auf der Ziel-VM aus und meldet je Prüfpunkt bestanden oder nicht.
Eine Übungssitzung hält beim Betreten den Zustand der VMs fest und stellt ihn beim Verlassen wieder her.

## Hinweis

Lernprojekt zur Vorbereitung auf die LFCS-Prüfung. Kein Produkt der Linux Foundation und nicht mit ihr verbunden;
„LFCS“ und „Linux Foundation“ sind Marken der Linux Foundation.

Texte und Bilder: © 2026 alxrbon89-cmyk, alle Rechte vorbehalten.

---

# LFCS Simulator (English)

Exam training for the **LFCS** (Linux Foundation Certified System Administrator) on **real virtual machines**. Every
task is solved in a browser terminal on a real Ubuntu or CentOS VM and then checked automatically on the system: not
whether the command was right, but whether the result is there.

**Status:** fully functional and in daily use for exam preparation since autumn 2026 — not a prototype or a work in
progress. All tasks, checks and faults run on real VMs.

> This repository presents the project. **The source code is not public**; access on request.

## Features

- **187 exam tasks** across all five LFCS domains, plus 48 extra tasks and 5 man-page lookup exercises. **809 checks**
  in total; every task has its own reset and a detailed solution.
- **Two systems:** Ubuntu 24.04 (apt, AppArmor, ufw) and CentOS Stream 9 (dnf, SELinux, firewalld).
- **Exam mode:** 20 tasks as in the real exam, weighted by domain, 2-hour countdown, automatic submission, pass mark 67 %.
- **Practice exam:** 20 mixed tasks with an evaluation "with exam time (2 h)".
- **Fault finding:** real faults are injected on the VM and have to be found and fixed, in three levels.
- **Daily plan:** spaced repetition, at most 12 tasks a day, phases up to the exam date.
- **Reboot check:** verifies that a solution is configured persistently and survives a reboot.
- **Practice session:** whatever is created on the VMs during practice is reverted when you leave.
- **Learning aids**, each switchable, off in exam mode; **round summary** with an exam check; **bilingual**
  (German/English), light and dark appearance.

## Screenshot

*Example progress; the terminal output is taken from the task's solution and was measured on a practice VM. More
screenshots in the German section above.*

![Task with terminal (English)](docs/bilder/aufgabe-englisch.png)

## Architecture

```
Browser (React)  ──HTTP/WebSocket──►  Lab bridge (Node.js)  ──SSH──►  Practice VMs
  tasks, terminal (xterm.js),           terminal, check,              Ubuntu 24.04
  plan, evaluation                      reset, session                CentOS Stream 9
```

| Part | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, zustand, xterm.js — about 12,500 lines |
| Bridge | Node.js, Express, ws, ssh2, Bash scripts on the VMs — about 3,800 lines |
| Tasks and faults | one JSON file each: text (DE/EN), reset, checks, solution, explanation |
| Progress | in the browser, automatic file backup through the bridge |

A check passes when its command exits with status 0; the bridge runs resets and checks over SSH on the target VM (see
the abridged example in the German section).

## Note

A learning project to prepare for the LFCS exam. Not a product of, or affiliated with, the Linux Foundation; "LFCS" and
"Linux Foundation" are trademarks of the Linux Foundation.

Text and images: © 2026 alxrbon89-cmyk, all rights reserved.
