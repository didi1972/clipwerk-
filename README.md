# Clipwerk Studio

Kostenloser Video-Editor für TikTok, Reels, Shorts und YouTube – mit Ein-Klick-Schnitt, Musik, Effekten und KI.

## Download für Windows

**[⬇ Clipwerk-Setup.exe herunterladen](https://github.com/didi1972/clipwerk-/raw/main/Clipwerk-Setup.exe)**

1. Auf den Link oben klicken – die Datei landet im Ordner **Downloads**.
2. Doppelklicken. Bei „Der Computer wurde durch Windows geschützt“: **Weitere Informationen → Trotzdem ausführen**.
3. **Weiter** klicken. Das Setup lädt ca. 150 MB Programmteile aus dem Internet (1–5 Minuten) und prüft sie automatisch auf Echtheit.
4. Fertig – **Clipwerk Studio** liegt auf dem Desktop.

## So machst du einen TikTok-Clip

1. Clipwerk starten.
2. Fotos und Videos ins große Feld ziehen – **das Video entsteht sofort automatisch**.
3. Optional: andere Stimmung, Format oder Länge anklicken, oder **Neu mischen**.
4. **Video speichern** – das Video liegt in **Videos → Clipwerk**.

## Weiterbearbeiten – jederzeit, auch mit einem anderen Konto

Dieses Repository enthält **alles**, was man braucht: Quellcode, Bauanleitung, Setup-Skripte und eine Übergabe-Datei für KI-Assistenten.

- **Mit Claude, Codex oder einem anderen KI-Assistenten:** Repository `didi1972/clipwerk-` verbinden und sagen: *„Lies AGENTS.md und mach dann …“*. Dort steht, wie alles aufgebaut ist.
- **Mit einem anderen GitHub-Konto:**
  - Nur ansehen oder eine eigene Kopie: oben rechts auf **Fork** klicken – das Repository ist öffentlich.
  - Direkt hier mitarbeiten: Der Besitzer (`didi1972`) fügt das andere Konto unter **Settings → Collaborators → Add people** hinzu.
- **Fester Stand:** Jede fertige Version liegt zusätzlich in einem eigenen Branch (z. B. `version-1.3.0`, oben links im Branch-Menü). Damit kommt man immer auf genau diesen Stand zurück, egal was später auf `main` geändert wird.

## Für Entwickler

Quellcode in `src/`, Desktop-Hülle in `desktop/`, Setups in `installer/`. Aufbau, Build-Anleitung, Sicherheitskonzept und Stand stehen in [AGENTS.md](AGENTS.md).

```bash
python3 build.py vendor/mediabunny.min.cjs   # Browser-Version: dist/Clipwerk-Studio.html
./tools/build-windows.sh                      # Windows-Setups in dist/
```
