# 🚀 Space Invaders Java

Ein klassisches Space Invaders-Spiel, entwickelt in Java mit Swing — komplett ohne externe Abhängigkeiten.

![Java](https://img.shields.io/badge/Java-17%2B-orange)
![License](https://img.shields.io/badge/License-MIT-blue)
![Status](https://img.shields.io/badge/Status-Spielbar-brightgreen)

## 🎮 Spielbeschreibung

Verteidige die Erde gegen Wellen von Alien-Invasoren! Steuere dein Raumschiff, weiche feindlichem Feuer aus und zerstöre alle Aliens, bevor sie dich erreichen.

### Features

- Klassisches Space-Invaders-Gameplay mit Wellen-System
- Steigende Schwierigkeit mit jeder Welle
- Score-System mit Highscore-Tracking (pro Session)
- Spielschleife mit einem Swing-Timer (Ziel: 60 Bilder pro Sekunde)
- Getrennte Pakete für Spiellogik, Spielobjekte und Darstellung
- Komplett ohne externe Libraries — nur Java Standard (Swing/AWT)

## 🕹️ Steuerung

| Taste | Aktion |
|-------|--------|
| ← / A | Nach links bewegen |
| → / D | Nach rechts bewegen |
| Leertaste | Schießen |
| Enter | Spiel starten / Neustart |
| Escape | Spiel beenden |

## 🛠️ Installation & Starten

### Voraussetzungen
- JDK 17 oder höher ([Download](https://adoptium.net/)) und eine grafische Desktop-Umgebung

### Kompilieren & Starten

```bash
git clone https://github.com/Voyeger12/space-invaders-java.git
cd space-invaders-java
```

**Windows (PowerShell)**

```powershell
$sources = (Get-ChildItem src -Recurse -Filter *.java -File).FullName
javac --release 17 -encoding UTF-8 -d out $sources
java -cp out de.duncan.spaceinvaders.Main
```

**Linux/macOS (Bash)**

```bash
find src -name '*.java' -print > sources.txt
javac --release 17 -encoding UTF-8 -d out @sources.txt
java -cp out de.duncan.spaceinvaders.Main
```

Die vorhandenen Skripte [`build.bat`](build.bat) und [`build.sh`](build.sh) bündeln Build und Start.

## 📁 Projektstruktur

```text
space-invaders-java/
├── src/main/java/de/duncan/spaceinvaders/
│   ├── Main.java                 # Entry Point
│   ├── entity/                   # Spielobjekte
│   │   ├── Entity.java           # Basisklasse
│   │   ├── Player.java           # Spieler
│   │   ├── Alien.java            # Gegner
│   │   └── Bullet.java           # Projektil
│   ├── engine/                   # Logik
│   │   ├── GameState.java        # Enums
│   │   ├── GameEngine.java       # Hauptlogik
│   │   ├── InputHandler.java     # Eingabe
│   │   └── CollisionDetector.java # AABB-Kollision
│   └── ui/                       # Grafik
│       ├── GameWindow.java       # JFrame
│       ├── GamePanel.java        # Game Loop
│       └── Renderer.java         # Rendering
├── build.sh                      # Linux/macOS Script
└── build.bat                     # Windows Script
```

## 🏗️ Architektur

`GameEngine` verwaltet Spielzustand, Wellen und Punkte. `CollisionDetector` vergleicht die rechteckigen Trefferflächen der von `Entity` abgeleiteten Spielobjekte. `GamePanel` aktualisiert die Spiellogik mit einem `javax.swing.Timer` auf dem Swing-Thread und stößt das Zeichnen an.

## Tests

Für einen manuellen Kurztest im Startmenü Enter drücken, mit den Pfeiltasten bewegen, mit der Leertaste schießen und das Fenster mit Escape schließen. Im Repository liegen keine automatisierten Tests.

## 📄 Lizenz

MIT-Lizenz — siehe [LICENSE](LICENSE).
