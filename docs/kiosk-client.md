# Kiosk-Client: Abteilungsansicht auf einem zweiten Pi

Ein Raspberry Pi ohne eigene Task-App zeigt die Abteilungsansicht (`/?abteilung=…`) des Servers per HDMI am
Fernseher. Er nutzt dieselben Skripte wie der Kiosk am Server (`~/bin/kiosk.sh`, `~/bin/kiosk-neustart.sh`,
beide nicht im Repo). Erprobt am 01.12.2026 mit einem Pi 4 (4 GB), Fernseher 1080p im Hochformat.

Platzhalter: `<server>` ist der Pi mit der Task-App (Name oder IP, wie ihn die PCs aufrufen), `<benutzer>` der
Benutzer dort.

## 1. Vorab prüfen

Am PC `http://<server>/?abteilung=<abteilung>` öffnen. Fehlen Stationen, unter Einstellungen → Stationen die
Abteilung eintragen.

## 2. SD-Karte

Raspberry Pi Imager → Raspberry Pi 4 → „Raspberry Pi OS (other)“ → **Legacy 64-bit mit Desktop** (Bookworm).
Neuere Images laufen mit Wayland und ignorieren den LXDE-Autostart. Hostname nach Wahl, SSH an, Zeitzone
Europe/Berlin, Tastatur de. Fernseher an **HDMI0** (Buchse neben USB-C).

## 3. Grundeinrichtung

```bash
sudo raspi-config
#   Advanced Options → Wayland → X11
#   System Options → Boot / Auto Login → Desktop Autologin
#   Display Options → Screen Blanking → aus
sudo apt install -y unclutter
curl -fsS http://<server>/api/fs/health && echo OK   # sonst <server>.local oder IP probieren
```

## 4. Skripte und Autostart

```bash
mkdir -p ~/bin ~/.config/lxsession/LXDE-pi
scp <benutzer>@<server>:bin/kiosk.sh <benutzer>@<server>:bin/kiosk-neustart.sh ~/bin/
chmod +x ~/bin/kiosk*.sh
```

In `~/bin/kiosk.sh` anpassen:

| Variable | Wert am Client | Grund |
|---|---|---|
| `URL_BASE` | `http://<server>`, nur ändern, wenn der Name vom Client aus nicht auflöst | Dieselbe Adresse dient auch der Health-Prüfung |
| `APP_PATH` | `/?abteilung=<abteilung>` | Abteilung des Clients |
| `MAX_WAIT` | `0` (unbegrenzt warten) | Sonst startet Chromium nach 180 s auf einer Fehlerseite, die nicht von selbst neu lädt, z. B. wenn nach einem Stromausfall der Server länger braucht |
| `SCALE` | nach Bildschirm, z. B. `1.0` bei 1080p | `1.35` am Server gilt für dessen 4K-Bildschirm |

Autostart (`~/.config/lxsession/LXDE-pi/autostart`):

```
@xset s off
@xset -dpms
@xset s noblank
@xrandr --output HDMI-1 --mode 1920x1080 --rate 60 --rotate left
@/home/<client-benutzer>/bin/kiosk.sh
```

- **Die `xrandr`-Zeile ist Pflicht.** Ohne sie erkennt der Pi 4 den Fernseher zwar (`connected`), schaltet den
  Ausgang aber nicht ein: Der Fernseher meldet „Kein Signal“, `DISPLAY=:0 xrandr` zeigt keine Auflösung mit `*`.
- `--rotate`: `left` oder `right` für Hochformat (je nach Drehrichtung des Fernsehers), `inverted` für 180°,
  `normal` für Querformat. Live testen mit `DISPLAY=:0 xrandr --output HDMI-1 --rotate left && ~/bin/kiosk-neustart.sh`.
- Im Hochformat passen bei `SCALE` 1.0 drei Stationsspalten. Bei mehr Stationen `SCALE` verkleinern.

## 5. Prüfen

`sudo reboot` mit eingeschaltetem Fernseher. Nach rund einer Minute erscheint die Abteilungsansicht. Die Daten
lädt die Seite alle 60 s im Hintergrund neu. Startet der Server oder die Task-App neu, bleibt das Bild stehen
und holt den neuen Stand, sobald sie wieder antwortet. Nach Änderungen an `kiosk.sh` reicht
`~/bin/kiosk-neustart.sh` (auch per SSH).

Kein Bild? Diese Ausgaben zeigen, wo es hängt:

```bash
for f in /sys/class/drm/card*-HDMI-A-*; do echo "$f: $(cat $f/status)"; done
ps -eo pid,args | grep -E 'Xorg|lxsession|kiosk\.sh|chromium' | grep -v grep | cut -c1-120
DISPLAY=:0 xrandr | head -5
```
