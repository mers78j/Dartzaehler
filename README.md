# DartVision Counter

Eine browserbasierte Dartcounter-Web-App (501 / 301) mit Webcam-Treffererkennung, interaktivem Kalibrierungs-Overlay, Checkout-Rechner und Simulations-Dartboard.

## Funktionen

- **Kamera- & Kalibrierungs-Vision:** Greift auf die Webcam zu und erkennt neue Darts im Kamerabild per Frame-Differencing.
- **Interaktive Ausrichtung:** Grünes Zentrum und orangener Radius-Griff per Drag & Drop sowie Drehungs-Slider zur exakten Ausrichtung auf das Dartboard.
- **Simulations-Modus:** Falls keine Webcam aktiv ist, dient die Scheibe als vollwertiges interaktives Touch-/Klick-Dartboard.
- **Vollständiger Scorer:** Unterstützt 501/301 (Double Out & Straight Out), 1–2 Spieler, Bust-Regel, 3-Dart-Average, Live-Checkout-Empfehlungen sowie manuelles Keypad.

## Verwendung

1. Öffne die Datei `index.html` in einem modernen Webbrowser (Chrome, Edge, Firefox, Safari).
2. Für den Webcam-Zugriff empfiehlt sich der Aufruf über `localhost` oder HTTPS (z. B. über GitHub Pages oder VS Code Live Server).
3. Richte das grüne Kalibrierungs-Overlay auf deine Dartscheibe aus, klicke auf **Board leeren (Referenz)** und beginne zu werfen.
