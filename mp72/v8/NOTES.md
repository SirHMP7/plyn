# MP72 Media 0.6 – Testkandidat

Basis: 0.5 (`09880c6f9fb80b90a618818f12812a9f5a8597d6`), installierbare Paketversion 0.11.3, App-ID unverändert.

## Befunde und Maßnahmen
- 0.5 öffnete bei restauriertem URI auch beim Wechsel lokal gerenderter SRT/PGS die native Pipeline erneut. 0.6 lässt bei exakt bestätigtem Native-Subtitle-Off derselben aktiven Original-URI-Instanz ausschließlich den separaten Caption-Reader wechseln. Kein Stop/Load/SelectTrack/SetSubtitleEnable für diesen Pfad. Andere ausgewählte Untertitel und nicht zugelassene Quellen behalten die bestehende Strategie.
- Native URI-Initialisierung: bestätigtes Subtitle-Off vor Auswahl der Audio-Spur; danach wie bisher bestätigter Seek und Play. Keine willkürlichen Zeitverzögerungen. Bei tatsächlichem Audio-SID-Wechsel bleibt der bestehende kontrollierte Reconfigure-Pfad erhalten; identische bestätigte Audio-SID ist idempotent. Verweigerter Feed→HBR-Reconfigure fällt nicht mehr auf den alten Feed-Spurwechsel zurück. Überlappende Auswahl bei laufendem Resolve wird abgelehnt; anschließend erneut auswählen.
- Diagnostik bindet Messwerte an aktiven physikalischen Attempt, zeigt bestätigte native Track-SIDs/Off getrennt von Quellangaben, setzt Historie bei Attempt-Wechsel zurück; ohne Attempt werden keine Feed-Messungen behauptet. eARC-Ausgabe bleibt ungemessen.
- Unverändert: DD/DD+-Feed-Auswahl von 0.5, HBR-URI-Eignung und Codec-Gates, Trailer, Poster, Sortierung, Versionen, Löschschutz, Datenschutz, App-ID. Keine Änderungen an NAS, Firmware, Original-App oder main.

## Prüfungen
Lokal: exakter 0.5-Baseline-Patch, inkrementelles Delta auf Baseline anwendbar, git diff --check, 26 Generated- und 68 Dependency-Tests, Flavour-Selbsttest und Workflow-YAML. Rust nicht lokal verfügbar; CI enthält die Tests für exakte native Off/Spuridentität und ID-korrelierte Startup-Abfolge sowie die bisherigen Regressionen; ARM-Paket nur nach erfolgreicher Regression.

## Hardware-Abnahme (nicht durch CI ersetzbar)
Auf LG webOS / Soundbar mit Avengers: deutsche DD 5.1 und DD+ 7.1 Start/Wechsel mit und ohne UT, englische TrueHD Atmos 7.1 und DD, Rückwechsel. Bei GoT TrueHD mit SRT/PGS/Off zum Start und wiederholt bei Wiedergabe, Pause/Resume/Seek/Fortsetzung, Wechsel zu anderen Audiospuren und zurück. Zusätzlich DTS-HD MA, DTS:X, DD+ Atmos; tatsächliche Ausgabe an Soundbar ablesen, Bildbewegung, A/V und UT-Synchronität prüfen. Bei PCM-Rückfall Diagnose mit Attempt-ID/native SID und Soundbar dokumentieren. Keine Garantie, dass gerätespezifischer Passthrough/eARC-Rückfall beseitigt ist: die native Track-Bestätigung beweist nicht den tatsächlichen HDMI-Bitstream. Launcher-Icon sowie Trailer/Poster/Löschschutz erneut stichprobenartig prüfen. Keine automatische Transcodierung auf PCM als Ersatz für verlustfreien Ton.
