# GPS → notas microtonales (Python)

Convierte un recorrido registrado por Google (o un GPX/TCX) en notas microtonales. Genera audio, un archivo MIDI con pitch bend, la escala en formato Scala y un gráfico de las notas.

## Qué hace

| Dato del recorrido | Parámetro musical |
|---|---|
| Latitud | Altura, cuantizada a una escala microtonal |
| Longitud | Paneo estéreo (con `--lon-voz`, una segunda voz con su propia altura) |
| Velocidad | Amplitud / velocity |
| Tiempo (o distancia recorrida) | Onsets de las notas |

La latitud se normaliza al rango de cada recorrido, así que una ruta corta ocupa todo el ámbito de alturas.

## Requisitos

```bash
pip3 install numpy matplotlib
```

`matplotlib` es opcional: solo se usa para el gráfico.

## Formatos de entrada

- `Records.json` (Takeout clásico del Historial de ubicaciones)
- `Timeline.json` (exportación nueva desde el teléfono Android)
- Exportación de Timeline desde iPhone (lista JSON)
- `Semantic Location History` (archivos mensuales de Takeout)
- `.gpx`
- `.tcx` (carpeta `Activities` de Google Fit)
- Una **carpeta**: lee todos los `.tcx`, `.gpx` y `.json` que contengan coordenadas
- Cualquier otro JSON con latitud, longitud y hora (lector de respaldo)

> Los JSON de resumen de Google Fit (`fitnessActivity`, `aggregate`…) no contienen coordenadas. Hay que usar los `.tcx` de la misma carpeta.

## Cómo indicar el archivo

Edita la variable `RUTA` al inicio del script, entre comillas y **sin barras invertidas**:

```python
RUTA = "/Users/x_x/Documents/DOC/año 1/2do_Semestre/Taller II/sonificacion/Records.json"
```

O pásala al ejecutar (tiene prioridad sobre `RUTA`):

```bash
python3 gps_a_microtonal.py "/ruta/con espacios/archivo.tcx"
```

<details>
<summary><b>Ejemplos de uso</b></summary>

```bash
# Con la ruta fijada en el script
python3 gps_a_microtonal.py

# 31 divisiones de la octava, 3 octavas, 90 s, dos voces
python3 gps_a_microtonal.py --edo 31 --octavas 3 --dur 90 --lon-voz --salida paseo

# Escala personalizada en cents (una octava)
python3 gps_a_microtonal.py --escala "0,90,204,294,386,498,590,702" --timing distancia

# Solo un día
python3 gps_a_microtonal.py --desde 2024-03-10 --hasta 2024-03-11

# Sintetizador MIDI con otro rango de pitch bend (en semitonos)
python3 gps_a_microtonal.py --bend 12
```

</details>

<details>
<summary><b>Opciones de línea de comandos</b></summary>

| Opción | Descripción | Por defecto |
|---|---|---|
| `entrada` | Archivo o carpeta | `RUTA` |
| `--edo` | Divisiones iguales de la octava | 24 |
| `--escala` | Cents de una octava, separados por comas | — |
| `--octavas` | Número de octavas del ámbito | 3 |
| `--base` | Frecuencia base en Hz | 110 |
| `--dur` | Duración total en segundos | 60 |
| `--timing` | `tiempo` (ritmo real) o `distancia` (metros recorridos) | `tiempo` |
| `--min-metros` | Descarta puntos más cercanos que esto | 25 |
| `--lon-voz` | Segunda voz: longitud → altura | desactivado |
| `--desde`, `--hasta` | Filtro de fechas ISO | — |
| `--bend` | Rango de pitch bend del sintetizador (semitonos) | 2 |
| `--salida` | Prefijo de los archivos de salida | `recorrido` |

</details>

## Archivos que genera

| Archivo | Contenido |
|---|---|
| `.wav` | Audio sintetizado estéreo |
| `.csv` | Eventos: tiempo, lat, lon, cents, Hz, duración, amplitud, paneo |
| `.mid` | MIDI con pitch bend por canal |
| `.scl` | Escala en formato Scala (Surge XT, Pianoteq, Vital…) |
| `_escala.csv` | Tabla de la escala: cents, Hz, nota MIDI más cercana, desvío |
| `_grafico.png` | Piano roll de las notas (color = velocidad) |

## Notas sobre el MIDI

- El sintetizador debe usar un rango de pitch bend de **±2 semitonos** (o el valor que indiques con `--bend`). Si no coincide, las notas sonarán desafinadas.
- Cada nota va en su propio canal (rotando 15 canales, sin el 10) para que los pitch bend no se pisen.
- Si tu software ignora el pitch bend por canal, carga el `.scl` en un sintetizador microtonal.

## Código

Las secciones, en orden, forman el script completo `gps_a_microtonal.py`. Al final hay una versión completa para copiar de una vez.

*Aquí se escribe la ruta del archivo (variable `RUTA`).*

<details>
<summary><b>1. Cabecera, importaciones y RUTA</b></summary>

```python
#!/usr/bin/env python3
"""
GPS (Google Takeout / GPX) -> notas microtonales (CSV + WAV).

Mapeos por defecto:
  latitud   -> altura (cuantizada a una escala microtonal)
  longitud  -> panorama estéreo
  velocidad -> amplitud
  tiempo    -> onsets (tiempo real comprimido, o distancia recorrida)

Formatos de entrada: Records.json (Takeout clásico), Timeline.json
(export nuevo del teléfono, "semanticSegments") y GPX.

Requiere: numpy
Ejemplos:
  python gps_a_microtonal.py Records.json --edo 31 --octavas 3 --dur 90
  python gps_a_microtonal.py recorrido.gpx --escala "0,90,204,294,386,498,590,702" --timing distancia
"""
import argparse, csv, json, math, os, re, wave
import xml.etree.ElementTree as ET
from datetime import datetime
import numpy as np

# >>> ESCRIBE AQUÍ LA RUTA DE TU ARCHIVO (entre comillas, sin barras invertidas) <<<
RUTA = "/Users/x_x/Documents/DOC/año 1/2do_Semestre/Taller II/sonificacion/Records.json"
```

</details>

*Lee `Records.json`, `Timeline.json`, la exportación del iPhone, Semantic Location History, `.gpx`, `.tcx`, carpetas completas y, como respaldo, cualquier JSON con coordenadas.*

<details>
<summary><b>2. Carga de datos</b></summary>

```python
# ---------------------------------------------------------------- carga
def _ts(v):
    if isinstance(v, (int, float)):
        return v / 1000 if v > 1e11 else float(v)
    v = str(v)
    if v.isdigit():
        return int(v) / 1000
    return datetime.fromisoformat(v.replace("Z", "+00:00")).timestamp()


def _latlng(s):  # "-33.4372°, -70.6506°"
    a = re.findall(r"-?\d+(?:\.\d+)?", s)
    return float(a[0]), float(a[1])


def _e7(o):
    return o["latitudeE7"] / 1e7, o["longitudeE7"] / 1e7


def _from_segments(items, pts):
    """Export del teléfono como lista: startTime / visit / activity / timelinePath."""
    for it in items:
        if not isinstance(it, dict):
            continue
        t0 = _ts(it["startTime"]) if "startTime" in it else None
        t1 = _ts(it["endTime"]) if "endTime" in it else t0
        for q in it.get("timelinePath", []):
            la, lo = _latlng(q["point"])
            off = float(q.get("durationMinutesOffsetFromStartTime", 0)) * 60
            if t0 is not None:
                pts.append((t0 + off, la, lo))
        act = it.get("activity")
        if act and t0 is not None:
            for key, t in (("start", t0), ("end", t1)):
                if key in act:
                    la, lo = _latlng(act[key]); pts.append((t, la, lo))
        vis = it.get("visit")
        if vis and t0 is not None:
            loc = vis.get("topCandidate", {}).get("placeLocation")
            if loc:
                la, lo = _latlng(loc); pts.append((t0, la, lo))


def _from_timeline_objects(objs, pts):
    """Takeout 'Semantic Location History' (archivos mensuales)."""
    for o in objs:
        if "placeVisit" in o:
            v = o["placeVisit"]
            la, lo = _e7(v["location"])
            pts.append((_ts(v["duration"]["startTimestamp"]), la, lo))
        if "activitySegment" in o:
            s = o["activitySegment"]
            raw = s.get("simplifiedRawPath", {}).get("points", [])
            for q in raw:
                la, lo = _e7(q)
                pts.append((_ts(q.get("timestamp") or q["timestampMs"]), la, lo))
            if not raw:
                for key, tk in (("startLocation", "startTimestamp"), ("endLocation", "endTimestamp")):
                    if key in s:
                        la, lo = _e7(s[key]); pts.append((_ts(s["duration"][tk]), la, lo))


def _scan(o, pts, ctx_t=None):
    """Respaldo: recorre cualquier JSON y recoge todo lo que parezca (lat, lon, tiempo)."""
    if isinstance(o, list):
        for x in o:
            _scan(x, pts, ctx_t)
        return
    if not isinstance(o, dict):
        return
    t = None
    for k in ("timestamp", "time", "timestampMs", "startTime", "startTimestamp"):
        v = o.get(k)
        if isinstance(v, (str, int, float)):
            try:
                t = _ts(v); break
            except Exception:
                pass
    if t is None:
        t = ctx_t
    la = lo = None
    try:
        if "latitudeE7" in o and "longitudeE7" in o:
            la, lo = _e7(o)
        elif "latitude" in o and "longitude" in o:
            la, lo = float(o["latitude"]), float(o["longitude"])
        elif "lat" in o and ("lng" in o or "lon" in o):
            la, lo = float(o["lat"]), float(o.get("lng", o.get("lon")))
        else:
            for k in ("point", "LatLng", "latLng", "placeLocation", "location"):
                v = o.get(k)
                if isinstance(v, str) and len(re.findall(r"-?\d+(?:\.\d+)?", v)) >= 2:
                    la, lo = _latlng(v); break
    except (ValueError, TypeError):
        la = lo = None
    if la is not None and -90 <= la <= 90 and -180 <= lo <= 180:
        pts.append((t if t is not None else float(len(pts)), la, lo))
    for v in o.values():
        if isinstance(v, (list, dict)):
            _scan(v, pts, t)


def load_file(path):
    pts = []
    if path.lower().endswith(".gpx"):
        for el in ET.parse(path).getroot().iter():
            if el.tag.endswith("trkpt"):
                t = next((c.text for c in el if c.tag.endswith("time")), None)
                pts.append((_ts(t) if t else float(len(pts)),
                            float(el.get("lat")), float(el.get("lon"))))
    elif path.lower().endswith(".tcx"):                          # Google Fit / Garmin
        for el in ET.parse(path).getroot().iter():
            if el.tag.endswith("Trackpoint"):
                t = la = lo = None
                for c in el.iter():
                    if c.tag.endswith("}Time") or c.tag == "Time":
                        t = c.text
                    elif c.tag.endswith("LatitudeDegrees"):
                        la = float(c.text)
                    elif c.tag.endswith("LongitudeDegrees"):
                        lo = float(c.text)
                if la is not None and lo is not None:
                    pts.append((_ts(t) if t else float(len(pts)), la, lo))
        if not pts:
            raise SystemExit("El .tcx no tiene coordenadas (Fit a veces guarda actividades sin GPS)")
    else:
        d = json.load(open(path, encoding="utf-8"))
        if isinstance(d, list):                                  # export iOS (lista)
            _from_segments(d, pts)
        elif isinstance(d, dict):
            if "locations" in d:                                 # Records.json
                for l in d["locations"]:
                    la, lo = _e7(l)
                    pts.append((_ts(l.get("timestamp") or l.get("timestampMs")), la, lo))
            if "semanticSegments" in d:                          # Timeline.json Android
                for s in d["semanticSegments"]:
                    for q in s.get("timelinePath", []):
                        la, lo = _latlng(q["point"]); pts.append((_ts(q["time"]), la, lo))
                for s in d.get("rawSignals", []):
                    q = s.get("position")
                    if q and "LatLng" in q:
                        la, lo = _latlng(q["LatLng"]); pts.append((_ts(q["timestamp"]), la, lo))
            if "timelineObjects" in d:                           # Semantic Location History
                _from_timeline_objects(d["timelineObjects"], pts)
        if not pts:
            _scan(d, pts)
        if not pts:
            if isinstance(d, dict) and "fitnessActivity" in d:
                raise SystemExit("Este JSON es un resumen de actividad de Google Fit y no contiene "
                                 "coordenadas. Usa los archivos .tcx de la carpeta 'Activities' del mismo Takeout.")
            tipo = "lista" if isinstance(d, list) else f"objeto con claves {list(d)[:8]}"
            ej = d[0] if isinstance(d, list) and d else None
            raise SystemExit(f"Formato JSON no reconocido: {tipo}"
                             + (f"; primer elemento con claves {list(ej)[:8]}" if isinstance(ej, dict) else ""))
    pts.sort()
    return pts


def load_points(path):
    """Acepta un archivo o una carpeta (lee todos los .tcx/.gpx/.json que contengan coordenadas)."""
    if not os.path.isdir(path):
        return load_file(path)
    pts, n = [], 0
    for raiz, _, nombres in os.walk(path):
        for nom in sorted(nombres):
            if nom.lower().endswith((".tcx", ".gpx", ".json")):
                try:
                    pts += load_file(os.path.join(raiz, nom)); n += 1
                except (SystemExit, Exception) as e:
                    print(f"  (omito {nom}: {e})")
    if not pts:
        raise SystemExit("No encontré coordenadas en esa carpeta")
    print(f"{n} archivos leídos")
    return sorted(pts)
```

</details>

*Distancia entre puntos (haversine), descarte de puntos muy cercanos y normalización.*

<details>
<summary><b>3. Geometría</b></summary>

```python
# ------------------------------------------------------------ geometría
def hav(a, b):
    """Distancia en metros entre (t,lat,lon) a y b."""
    p1, p2 = math.radians(a[1]), math.radians(b[1])
    dl = math.radians(b[2] - a[2])
    h = math.sin((p2 - p1) / 2) ** 2 + math.cos(p1) * math.cos(p2) * math.sin(dl / 2) ** 2
    return 12742000 * math.asin(math.sqrt(h))


def thin(pts, min_m):
    out = [pts[0]]
    for p in pts[1:]:
        if hav(out[-1], p) >= min_m:
            out.append(p)
    return out


def norm(v):
    v = np.asarray(v, float)
    lo, hi = v.min(), v.max()
    return np.full_like(v, 0.5) if hi == lo else (v - lo) / (hi - lo)
```

</details>

*Construye la escala (N-EDO o cents personalizados) y convierte la posición en altura.*

<details>
<summary><b>4. Escala microtonal</b></summary>

```python
# ---------------------------------------------------------------- escala
def degrees(edo, escala):
    """Grados de una octava en cents (incluye el 0)."""
    if escala:
        return sorted(set([0.0] + [float(x) for x in escala.split(",")]))
    return [i * 1200 / edo for i in range(edo)]


def build_scale(edo, escala, octavas):
    """Lista de alturas en cents sobre la nota base, a lo largo de N octavas."""
    deg = degrees(edo, escala)
    return sorted(o * 1200 + d for o in range(octavas) for d in deg) + [octavas * 1200.0]


def pitch(normed, scale, base):
    idx = np.rint(normed * (len(scale) - 1)).astype(int)
    cents = np.array(scale)[idx]
    return cents, base * 2 ** (cents / 1200)
```

</details>

*Sintetiza el audio con numpy y lo escribe como `.wav` estéreo.*

<details>
<summary><b>5. Síntesis y WAV</b></summary>

```python
# --------------------------------------------------------------- síntesis
def render(events, sr=44100, tail=2.0):
    total = max(e["t"] + e["dur"] for e in events) + tail
    out = np.zeros((int(total * sr) + sr, 2))
    for e in events:
        n = int(e["dur"] * 1.5 * sr)
        t = np.arange(n) / sr
        env = np.minimum(t / 0.01, 1.0) * np.exp(-4 * t / e["dur"])
        sig = sum(np.sin(2 * np.pi * e["freq"] * k * t) / k ** 1.5 for k in (1, 2, 3))
        sig = sig * env * e["amp"]
        i = int(e["t"] * sr)
        out[i:i + n, 0] += sig * math.cos(e["pan"] * math.pi / 2)
        out[i:i + n, 1] += sig * math.sin(e["pan"] * math.pi / 2)
    out /= max(np.abs(out).max(), 1e-9) / 0.9
    return sr, (out * 32767).astype(np.int16)


def write_wav(path, sr, data):
    with wave.open(path, "wb") as w:
        w.setnchannels(2); w.setsampwidth(2); w.setframerate(sr)
        w.writeframes(data.tobytes())
```

</details>

*Escribe el `.mid` (pitch bend por canal), el `.scl`, la tabla de la escala y el piano roll.*

<details>
<summary><b>6. MIDI, Scala, tabla de escala y gráfico</b></summary>

```python
# ------------------------------------------------- MIDI / escala / gráfico
NOTAS = ["C", "C#", "D", "D#", "E", "F", "F#", "G", "G#", "A", "A#", "B"]


def midi_exacto(freq):
    return 69 + 12 * math.log2(freq / 440.0)


def nombre_midi(n):
    return f"{NOTAS[n % 12]}{n // 12 - 1}"


def _vlq(n):
    b = [n & 0x7F]; n >>= 7
    while n:
        b.append((n & 0x7F) | 0x80); n >>= 7
    return bytes(reversed(b))


def write_midi(path, events, bend_range=2, ppq=480, tempo_us=500000):
    """MIDI formato 0. Microtonalidad: cada nota usa su canal con pitch bend (±bend_range semitonos).
    Se rotan los canales (menos el 10) para que las notas simultáneas no se pisen."""
    tps = ppq * 1e6 / tempo_us                    # ticks por segundo (960 con los valores por defecto)
    msgs = []                                     # (tick, prioridad, bytes)
    chans = [c for c in range(16) if c != 9]
    for ch in chans:                              # fija el rango del pitch bend (RPN 0)
        for cc, val in ((101, 0), (100, 0), (6, bend_range), (38, 0), (101, 127), (100, 127)):
            msgs.append((0, 0, bytes([0xB0 | ch, cc, val])))
    libre = {c: 0 for c in chans}
    for e in sorted(events, key=lambda e: e["t"]):
        on = int(round(e["t"] * tps))
        off = on + max(1, int(round(e["dur"] * tps)))
        cand = [c for c in chans if libre[c] <= on]
        ch = min(cand or chans, key=lambda c: libre[c])
        libre[ch] = off
        m = midi_exacto(e["freq"])
        n = max(0, min(127, int(round(m))))
        bend = 8192 + int(round((m - n) / bend_range * 8192))
        bend = max(0, min(16383, bend))
        vel = max(1, min(127, int(30 + e["amp"] * 97)))
        msgs.append((on, 2, bytes([0xE0 | ch, bend & 0x7F, bend >> 7])))
        msgs.append((on, 3, bytes([0x90 | ch, n, vel])))
        msgs.append((off, 1, bytes([0x80 | ch, n, 0])))
    trk = bytearray(_vlq(0) + b"\xFF\x51\x03" + tempo_us.to_bytes(3, "big"))
    last = 0
    for tick, _, b in sorted(msgs, key=lambda x: (x[0], x[1])):
        trk += _vlq(tick - last) + b; last = tick
    trk += _vlq(0) + b"\xFF\x2F\x00"
    hdr = b"MThd" + (6).to_bytes(4, "big") + (0).to_bytes(2, "big") + (1).to_bytes(2, "big") + ppq.to_bytes(2, "big")
    with open(path, "wb") as f:
        f.write(hdr + b"MTrk" + len(trk).to_bytes(4, "big") + bytes(trk))


def write_scl(path, deg, nombre):
    """Archivo Scala (.scl): se carga en sintetizadores microtonales (Surge XT, Pianoteq, Vital...)."""
    pasos = [d for d in deg if d > 0] + [1200.0]
    with open(path, "w", encoding="utf-8") as f:
        f.write(f"! {os.path.basename(path)}\n!\n{nombre}\n {len(pasos)}\n!\n")
        for c in pasos:
            f.write(f" {c:.5f}\n")


def write_scale_table(path, scale, base):
    rows = []
    for i, c in enumerate(scale):
        fr = base * 2 ** (c / 1200)
        m = midi_exacto(fr); n = int(round(m))
        rows.append([i, round(c, 3), round(fr, 3), n, nombre_midi(n), round((m - n) * 100, 1)])
    with open(path, "w", newline="", encoding="utf-8") as f:
        w = csv.writer(f)
        w.writerow(["paso", "cents_sobre_base", "freq_hz", "nota_midi_cercana", "nombre", "desvio_cents"])
        w.writerows(rows)
    return rows


def write_plot(path, events, scale, base):
    try:
        import matplotlib
        matplotlib.use("Agg")
        import matplotlib.pyplot as plt
    except ImportError:
        print("  (sin gráfico: instala matplotlib con  pip3 install matplotlib)")
        return False
    t0 = np.array([e["t"] for e in events]); d = np.array([e["dur"] for e in events])
    c = np.array([e["cents"] for e in events]); am = np.array([e["amp"] for e in events])
    fig, ax = plt.subplots(figsize=(13, 6))
    for s_ in scale:
        ax.axhline(s_, color="0.88", lw=0.5, zorder=0)
    ax.hlines(c, t0, t0 + d, colors=plt.cm.viridis(am), linewidth=3, zorder=2)
    octs = int(scale[-1] // 1200)
    ax.set_yticks([o * 1200 for o in range(octs + 1)])
    ax.set_yticklabels([f"{base * 2 ** o:.0f} Hz" for o in range(octs + 1)])
    ax.set_xlabel("tiempo (s)"); ax.set_ylabel("altura (líneas grises = pasos de la escala)")
    ax.set_title("Notas del recorrido (color = velocidad)")
    fig.tight_layout(); fig.savefig(path, dpi=150); plt.close(fig)
    return True
```

</details>

*Argumentos de línea de comandos y flujo completo.*

<details>
<summary><b>7. Programa principal</b></summary>

```python
# ------------------------------------------------------------------ main
def main():
    ap = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("entrada", nargs="?", default=RUTA, help="ruta al JSON/GPX (por defecto, RUTA)")
    ap.add_argument("--edo", type=int, default=24, help="divisiones iguales de la octava (default 24)")
    ap.add_argument("--escala", help='cents de una octava, ej. "0,112,204,316,386,498,582,702"')
    ap.add_argument("--octavas", type=int, default=3)
    ap.add_argument("--base", type=float, default=110.0, help="frecuencia base en Hz")
    ap.add_argument("--dur", type=float, default=60.0, help="duración total en segundos")
    ap.add_argument("--timing", choices=["tiempo", "distancia"], default="tiempo")
    ap.add_argument("--min-metros", type=float, default=25.0, help="descarta puntos más cercanos que esto")
    ap.add_argument("--lon-voz", action="store_true", help="segunda voz: longitud -> altura")
    ap.add_argument("--desde", help="filtro ISO, ej. 2026-10-01")
    ap.add_argument("--hasta", help="filtro ISO, ej. 2026-10-02")
    ap.add_argument("--bend", type=int, default=2, help="rango de pitch bend del sintetizador MIDI, en semitonos (default 2)")
    ap.add_argument("--salida", default="recorrido")
    a = ap.parse_args()
    if not a.entrada:
        a.entrada = input("Ruta del archivo (puedes arrastrarlo aquí y presionar Enter): ").strip().strip("'\"")

    pts = load_points(a.entrada)
    if a.desde: pts = [p for p in pts if p[0] >= _ts(a.desde)]
    if a.hasta: pts = [p for p in pts if p[0] <= _ts(a.hasta)]
    if len(pts) < 2:
        raise SystemExit("Muy pocos puntos tras filtrar")
    pts = thin(pts, a.min_metros)
    print(f"{len(pts)} puntos")

    T = np.array([p[0] for p in pts]); LA = np.array([p[1] for p in pts]); LO = np.array([p[2] for p in pts])
    seg = np.array([0.0] + [hav(pts[i - 1], pts[i]) for i in range(1, len(pts))])
    dt = np.maximum(np.diff(T, prepend=T[0]), 1.0)
    vel = seg / dt
    vel = np.clip(vel, 0, np.percentile(vel, 95) or 1)
    amp = 0.25 + 0.75 * (vel / (vel.max() or 1))

    if a.timing == "distancia":
        cum = np.cumsum(seg); onset = cum / (cum[-1] or 1) * a.dur
    else:
        onset = (T - T[0]) / ((T[-1] - T[0]) or 1) * a.dur
    dur = np.clip(np.append(np.diff(onset), 1.0), 0.08, 1.5)

    scale = build_scale(a.edo, a.escala, a.octavas)
    nlo = norm(LO)
    voces = [("lat", norm(LA), nlo, 1.0)]
    if a.lon_voz:
        voces.append(("lon", nlo, 1 - nlo, 0.6))

    events, rows = [], []
    for nombre, nv, pan, g in voces:
        cents, freq = pitch(nv, scale, a.base)
        for i in range(len(pts)):
            e = dict(t=float(onset[i]), dur=float(dur[i]), freq=float(freq[i]),
                     amp=float(amp[i] * g), pan=float(pan[i]), cents=float(cents[i]))
            events.append(e)
            rows.append([nombre, round(e["t"], 3), LA[i], LO[i], round(cents[i], 2),
                         round(e["freq"], 3), round(e["dur"], 3), round(e["amp"], 3), round(e["pan"], 3)])

    with open(a.salida + ".csv", "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["voz", "t_s", "lat", "lon", "cents", "freq_hz", "dur_s", "amp", "pan"])
        w.writerows(rows)
    sr, data = render(events)
    write_wav(a.salida + ".wav", sr, data)

    write_midi(a.salida + ".mid", events, a.bend)
    deg = degrees(a.edo, a.escala)
    write_scl(a.salida + ".scl", deg, a.escala and "escala personalizada" or f"{a.edo}-EDO")
    tabla = write_scale_table(a.salida + "_escala.csv", scale, a.base)
    graf = write_plot(a.salida + "_grafico.png", events, scale, a.base)

    print(f"\nEscala ({len(deg)} pasos por octava), primera octava:")
    print("  paso   cents      Hz   MIDI más cercana  desvío")
    for r in tabla[:len(deg) + 1]:
        print(f"  {r[0]:>4} {r[1]:>7.1f} {r[2]:>8.2f}   {r[4]:>5} ({r[3]:>3})    {r[5]:+6.1f}¢")
    print(f"\nEscritos: {a.salida}.wav .csv .mid .scl _escala.csv" + (" _grafico.png" if graf else ""))


if __name__ == "__main__":
    main()
```

</details>

---

<details>
<summary><b>Script completo (copiar y pegar)</b></summary>

```python
#!/usr/bin/env python3
"""
GPS (Google Takeout / GPX) -> notas microtonales (CSV + WAV).

Mapeos por defecto:
  latitud   -> altura (cuantizada a una escala microtonal)
  longitud  -> panorama estéreo
  velocidad -> amplitud
  tiempo    -> onsets (tiempo real comprimido, o distancia recorrida)

Formatos de entrada: Records.json (Takeout clásico), Timeline.json
(export nuevo del teléfono, "semanticSegments") y GPX.

Requiere: numpy
Ejemplos:
  python gps_a_microtonal.py Records.json --edo 31 --octavas 3 --dur 90
  python gps_a_microtonal.py recorrido.gpx --escala "0,90,204,294,386,498,590,702" --timing distancia
"""
import argparse, csv, json, math, os, re, wave
import xml.etree.ElementTree as ET
from datetime import datetime
import numpy as np

# >>> ESCRIBE AQUÍ LA RUTA DE TU ARCHIVO (entre comillas, sin barras invertidas) <<<
RUTA = "/Users/x_x/Documents/DOC/año 1/2do_Semestre/Taller II/sonificacion/Records.json"


# ---------------------------------------------------------------- carga
def _ts(v):
    if isinstance(v, (int, float)):
        return v / 1000 if v > 1e11 else float(v)
    v = str(v)
    if v.isdigit():
        return int(v) / 1000
    return datetime.fromisoformat(v.replace("Z", "+00:00")).timestamp()


def _latlng(s):  # "-33.4372°, -70.6506°"
    a = re.findall(r"-?\d+(?:\.\d+)?", s)
    return float(a[0]), float(a[1])


def _e7(o):
    return o["latitudeE7"] / 1e7, o["longitudeE7"] / 1e7


def _from_segments(items, pts):
    """Export del teléfono como lista: startTime / visit / activity / timelinePath."""
    for it in items:
        if not isinstance(it, dict):
            continue
        t0 = _ts(it["startTime"]) if "startTime" in it else None
        t1 = _ts(it["endTime"]) if "endTime" in it else t0
        for q in it.get("timelinePath", []):
            la, lo = _latlng(q["point"])
            off = float(q.get("durationMinutesOffsetFromStartTime", 0)) * 60
            if t0 is not None:
                pts.append((t0 + off, la, lo))
        act = it.get("activity")
        if act and t0 is not None:
            for key, t in (("start", t0), ("end", t1)):
                if key in act:
                    la, lo = _latlng(act[key]); pts.append((t, la, lo))
        vis = it.get("visit")
        if vis and t0 is not None:
            loc = vis.get("topCandidate", {}).get("placeLocation")
            if loc:
                la, lo = _latlng(loc); pts.append((t0, la, lo))


def _from_timeline_objects(objs, pts):
    """Takeout 'Semantic Location History' (archivos mensuales)."""
    for o in objs:
        if "placeVisit" in o:
            v = o["placeVisit"]
            la, lo = _e7(v["location"])
            pts.append((_ts(v["duration"]["startTimestamp"]), la, lo))
        if "activitySegment" in o:
            s = o["activitySegment"]
            raw = s.get("simplifiedRawPath", {}).get("points", [])
            for q in raw:
                la, lo = _e7(q)
                pts.append((_ts(q.get("timestamp") or q["timestampMs"]), la, lo))
            if not raw:
                for key, tk in (("startLocation", "startTimestamp"), ("endLocation", "endTimestamp")):
                    if key in s:
                        la, lo = _e7(s[key]); pts.append((_ts(s["duration"][tk]), la, lo))


def _scan(o, pts, ctx_t=None):
    """Respaldo: recorre cualquier JSON y recoge todo lo que parezca (lat, lon, tiempo)."""
    if isinstance(o, list):
        for x in o:
            _scan(x, pts, ctx_t)
        return
    if not isinstance(o, dict):
        return
    t = None
    for k in ("timestamp", "time", "timestampMs", "startTime", "startTimestamp"):
        v = o.get(k)
        if isinstance(v, (str, int, float)):
            try:
                t = _ts(v); break
            except Exception:
                pass
    if t is None:
        t = ctx_t
    la = lo = None
    try:
        if "latitudeE7" in o and "longitudeE7" in o:
            la, lo = _e7(o)
        elif "latitude" in o and "longitude" in o:
            la, lo = float(o["latitude"]), float(o["longitude"])
        elif "lat" in o and ("lng" in o or "lon" in o):
            la, lo = float(o["lat"]), float(o.get("lng", o.get("lon")))
        else:
            for k in ("point", "LatLng", "latLng", "placeLocation", "location"):
                v = o.get(k)
                if isinstance(v, str) and len(re.findall(r"-?\d+(?:\.\d+)?", v)) >= 2:
                    la, lo = _latlng(v); break
    except (ValueError, TypeError):
        la = lo = None
    if la is not None and -90 <= la <= 90 and -180 <= lo <= 180:
        pts.append((t if t is not None else float(len(pts)), la, lo))
    for v in o.values():
        if isinstance(v, (list, dict)):
            _scan(v, pts, t)


def load_file(path):
    pts = []
    if path.lower().endswith(".gpx"):
        for el in ET.parse(path).getroot().iter():
            if el.tag.endswith("trkpt"):
                t = next((c.text for c in el if c.tag.endswith("time")), None)
                pts.append((_ts(t) if t else float(len(pts)),
                            float(el.get("lat")), float(el.get("lon"))))
    elif path.lower().endswith(".tcx"):                          # Google Fit / Garmin
        for el in ET.parse(path).getroot().iter():
            if el.tag.endswith("Trackpoint"):
                t = la = lo = None
                for c in el.iter():
                    if c.tag.endswith("}Time") or c.tag == "Time":
                        t = c.text
                    elif c.tag.endswith("LatitudeDegrees"):
                        la = float(c.text)
                    elif c.tag.endswith("LongitudeDegrees"):
                        lo = float(c.text)
                if la is not None and lo is not None:
                    pts.append((_ts(t) if t else float(len(pts)), la, lo))
        if not pts:
            raise SystemExit("El .tcx no tiene coordenadas (Fit a veces guarda actividades sin GPS)")
    else:
        d = json.load(open(path, encoding="utf-8"))
        if isinstance(d, list):                                  # export iOS (lista)
            _from_segments(d, pts)
        elif isinstance(d, dict):
            if "locations" in d:                                 # Records.json
                for l in d["locations"]:
                    la, lo = _e7(l)
                    pts.append((_ts(l.get("timestamp") or l.get("timestampMs")), la, lo))
            if "semanticSegments" in d:                          # Timeline.json Android
                for s in d["semanticSegments"]:
                    for q in s.get("timelinePath", []):
                        la, lo = _latlng(q["point"]); pts.append((_ts(q["time"]), la, lo))
                for s in d.get("rawSignals", []):
                    q = s.get("position")
                    if q and "LatLng" in q:
                        la, lo = _latlng(q["LatLng"]); pts.append((_ts(q["timestamp"]), la, lo))
            if "timelineObjects" in d:                           # Semantic Location History
                _from_timeline_objects(d["timelineObjects"], pts)
        if not pts:
            _scan(d, pts)
        if not pts:
            if isinstance(d, dict) and "fitnessActivity" in d:
                raise SystemExit("Este JSON es un resumen de actividad de Google Fit y no contiene "
                                 "coordenadas. Usa los archivos .tcx de la carpeta 'Activities' del mismo Takeout.")
            tipo = "lista" if isinstance(d, list) else f"objeto con claves {list(d)[:8]}"
            ej = d[0] if isinstance(d, list) and d else None
            raise SystemExit(f"Formato JSON no reconocido: {tipo}"
                             + (f"; primer elemento con claves {list(ej)[:8]}" if isinstance(ej, dict) else ""))
    pts.sort()
    return pts


def load_points(path):
    """Acepta un archivo o una carpeta (lee todos los .tcx/.gpx/.json que contengan coordenadas)."""
    if not os.path.isdir(path):
        return load_file(path)
    pts, n = [], 0
    for raiz, _, nombres in os.walk(path):
        for nom in sorted(nombres):
            if nom.lower().endswith((".tcx", ".gpx", ".json")):
                try:
                    pts += load_file(os.path.join(raiz, nom)); n += 1
                except (SystemExit, Exception) as e:
                    print(f"  (omito {nom}: {e})")
    if not pts:
        raise SystemExit("No encontré coordenadas en esa carpeta")
    print(f"{n} archivos leídos")
    return sorted(pts)


# ------------------------------------------------------------ geometría
def hav(a, b):
    """Distancia en metros entre (t,lat,lon) a y b."""
    p1, p2 = math.radians(a[1]), math.radians(b[1])
    dl = math.radians(b[2] - a[2])
    h = math.sin((p2 - p1) / 2) ** 2 + math.cos(p1) * math.cos(p2) * math.sin(dl / 2) ** 2
    return 12742000 * math.asin(math.sqrt(h))


def thin(pts, min_m):
    out = [pts[0]]
    for p in pts[1:]:
        if hav(out[-1], p) >= min_m:
            out.append(p)
    return out


def norm(v):
    v = np.asarray(v, float)
    lo, hi = v.min(), v.max()
    return np.full_like(v, 0.5) if hi == lo else (v - lo) / (hi - lo)


# ---------------------------------------------------------------- escala
def degrees(edo, escala):
    """Grados de una octava en cents (incluye el 0)."""
    if escala:
        return sorted(set([0.0] + [float(x) for x in escala.split(",")]))
    return [i * 1200 / edo for i in range(edo)]


def build_scale(edo, escala, octavas):
    """Lista de alturas en cents sobre la nota base, a lo largo de N octavas."""
    deg = degrees(edo, escala)
    return sorted(o * 1200 + d for o in range(octavas) for d in deg) + [octavas * 1200.0]


def pitch(normed, scale, base):
    idx = np.rint(normed * (len(scale) - 1)).astype(int)
    cents = np.array(scale)[idx]
    return cents, base * 2 ** (cents / 1200)


# --------------------------------------------------------------- síntesis
def render(events, sr=44100, tail=2.0):
    total = max(e["t"] + e["dur"] for e in events) + tail
    out = np.zeros((int(total * sr) + sr, 2))
    for e in events:
        n = int(e["dur"] * 1.5 * sr)
        t = np.arange(n) / sr
        env = np.minimum(t / 0.01, 1.0) * np.exp(-4 * t / e["dur"])
        sig = sum(np.sin(2 * np.pi * e["freq"] * k * t) / k ** 1.5 for k in (1, 2, 3))
        sig = sig * env * e["amp"]
        i = int(e["t"] * sr)
        out[i:i + n, 0] += sig * math.cos(e["pan"] * math.pi / 2)
        out[i:i + n, 1] += sig * math.sin(e["pan"] * math.pi / 2)
    out /= max(np.abs(out).max(), 1e-9) / 0.9
    return sr, (out * 32767).astype(np.int16)


def write_wav(path, sr, data):
    with wave.open(path, "wb") as w:
        w.setnchannels(2); w.setsampwidth(2); w.setframerate(sr)
        w.writeframes(data.tobytes())


# ------------------------------------------------- MIDI / escala / gráfico
NOTAS = ["C", "C#", "D", "D#", "E", "F", "F#", "G", "G#", "A", "A#", "B"]


def midi_exacto(freq):
    return 69 + 12 * math.log2(freq / 440.0)


def nombre_midi(n):
    return f"{NOTAS[n % 12]}{n // 12 - 1}"


def _vlq(n):
    b = [n & 0x7F]; n >>= 7
    while n:
        b.append((n & 0x7F) | 0x80); n >>= 7
    return bytes(reversed(b))


def write_midi(path, events, bend_range=2, ppq=480, tempo_us=500000):
    """MIDI formato 0. Microtonalidad: cada nota usa su canal con pitch bend (±bend_range semitonos).
    Se rotan los canales (menos el 10) para que las notas simultáneas no se pisen."""
    tps = ppq * 1e6 / tempo_us                    # ticks por segundo (960 con los valores por defecto)
    msgs = []                                     # (tick, prioridad, bytes)
    chans = [c for c in range(16) if c != 9]
    for ch in chans:                              # fija el rango del pitch bend (RPN 0)
        for cc, val in ((101, 0), (100, 0), (6, bend_range), (38, 0), (101, 127), (100, 127)):
            msgs.append((0, 0, bytes([0xB0 | ch, cc, val])))
    libre = {c: 0 for c in chans}
    for e in sorted(events, key=lambda e: e["t"]):
        on = int(round(e["t"] * tps))
        off = on + max(1, int(round(e["dur"] * tps)))
        cand = [c for c in chans if libre[c] <= on]
        ch = min(cand or chans, key=lambda c: libre[c])
        libre[ch] = off
        m = midi_exacto(e["freq"])
        n = max(0, min(127, int(round(m))))
        bend = 8192 + int(round((m - n) / bend_range * 8192))
        bend = max(0, min(16383, bend))
        vel = max(1, min(127, int(30 + e["amp"] * 97)))
        msgs.append((on, 2, bytes([0xE0 | ch, bend & 0x7F, bend >> 7])))
        msgs.append((on, 3, bytes([0x90 | ch, n, vel])))
        msgs.append((off, 1, bytes([0x80 | ch, n, 0])))
    trk = bytearray(_vlq(0) + b"\xFF\x51\x03" + tempo_us.to_bytes(3, "big"))
    last = 0
    for tick, _, b in sorted(msgs, key=lambda x: (x[0], x[1])):
        trk += _vlq(tick - last) + b; last = tick
    trk += _vlq(0) + b"\xFF\x2F\x00"
    hdr = b"MThd" + (6).to_bytes(4, "big") + (0).to_bytes(2, "big") + (1).to_bytes(2, "big") + ppq.to_bytes(2, "big")
    with open(path, "wb") as f:
        f.write(hdr + b"MTrk" + len(trk).to_bytes(4, "big") + bytes(trk))


def write_scl(path, deg, nombre):
    """Archivo Scala (.scl): se carga en sintetizadores microtonales (Surge XT, Pianoteq, Vital...)."""
    pasos = [d for d in deg if d > 0] + [1200.0]
    with open(path, "w", encoding="utf-8") as f:
        f.write(f"! {os.path.basename(path)}\n!\n{nombre}\n {len(pasos)}\n!\n")
        for c in pasos:
            f.write(f" {c:.5f}\n")


def write_scale_table(path, scale, base):
    rows = []
    for i, c in enumerate(scale):
        fr = base * 2 ** (c / 1200)
        m = midi_exacto(fr); n = int(round(m))
        rows.append([i, round(c, 3), round(fr, 3), n, nombre_midi(n), round((m - n) * 100, 1)])
    with open(path, "w", newline="", encoding="utf-8") as f:
        w = csv.writer(f)
        w.writerow(["paso", "cents_sobre_base", "freq_hz", "nota_midi_cercana", "nombre", "desvio_cents"])
        w.writerows(rows)
    return rows


def write_plot(path, events, scale, base):
    try:
        import matplotlib
        matplotlib.use("Agg")
        import matplotlib.pyplot as plt
    except ImportError:
        print("  (sin gráfico: instala matplotlib con  pip3 install matplotlib)")
        return False
    t0 = np.array([e["t"] for e in events]); d = np.array([e["dur"] for e in events])
    c = np.array([e["cents"] for e in events]); am = np.array([e["amp"] for e in events])
    fig, ax = plt.subplots(figsize=(13, 6))
    for s_ in scale:
        ax.axhline(s_, color="0.88", lw=0.5, zorder=0)
    ax.hlines(c, t0, t0 + d, colors=plt.cm.viridis(am), linewidth=3, zorder=2)
    octs = int(scale[-1] // 1200)
    ax.set_yticks([o * 1200 for o in range(octs + 1)])
    ax.set_yticklabels([f"{base * 2 ** o:.0f} Hz" for o in range(octs + 1)])
    ax.set_xlabel("tiempo (s)"); ax.set_ylabel("altura (líneas grises = pasos de la escala)")
    ax.set_title("Notas del recorrido (color = velocidad)")
    fig.tight_layout(); fig.savefig(path, dpi=150); plt.close(fig)
    return True


# ------------------------------------------------------------------ main
def main():
    ap = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("entrada", nargs="?", default=RUTA, help="ruta al JSON/GPX (por defecto, RUTA)")
    ap.add_argument("--edo", type=int, default=24, help="divisiones iguales de la octava (default 24)")
    ap.add_argument("--escala", help='cents de una octava, ej. "0,112,204,316,386,498,582,702"')
    ap.add_argument("--octavas", type=int, default=3)
    ap.add_argument("--base", type=float, default=110.0, help="frecuencia base en Hz")
    ap.add_argument("--dur", type=float, default=60.0, help="duración total en segundos")
    ap.add_argument("--timing", choices=["tiempo", "distancia"], default="tiempo")
    ap.add_argument("--min-metros", type=float, default=25.0, help="descarta puntos más cercanos que esto")
    ap.add_argument("--lon-voz", action="store_true", help="segunda voz: longitud -> altura")
    ap.add_argument("--desde", help="filtro ISO, ej. 2026-10-01")
    ap.add_argument("--hasta", help="filtro ISO, ej. 2026-10-02")
    ap.add_argument("--bend", type=int, default=2, help="rango de pitch bend del sintetizador MIDI, en semitonos (default 2)")
    ap.add_argument("--salida", default="recorrido")
    a = ap.parse_args()
    if not a.entrada:
        a.entrada = input("Ruta del archivo (puedes arrastrarlo aquí y presionar Enter): ").strip().strip("'\"")

    pts = load_points(a.entrada)
    if a.desde: pts = [p for p in pts if p[0] >= _ts(a.desde)]
    if a.hasta: pts = [p for p in pts if p[0] <= _ts(a.hasta)]
    if len(pts) < 2:
        raise SystemExit("Muy pocos puntos tras filtrar")
    pts = thin(pts, a.min_metros)
    print(f"{len(pts)} puntos")

    T = np.array([p[0] for p in pts]); LA = np.array([p[1] for p in pts]); LO = np.array([p[2] for p in pts])
    seg = np.array([0.0] + [hav(pts[i - 1], pts[i]) for i in range(1, len(pts))])
    dt = np.maximum(np.diff(T, prepend=T[0]), 1.0)
    vel = seg / dt
    vel = np.clip(vel, 0, np.percentile(vel, 95) or 1)
    amp = 0.25 + 0.75 * (vel / (vel.max() or 1))

    if a.timing == "distancia":
        cum = np.cumsum(seg); onset = cum / (cum[-1] or 1) * a.dur
    else:
        onset = (T - T[0]) / ((T[-1] - T[0]) or 1) * a.dur
    dur = np.clip(np.append(np.diff(onset), 1.0), 0.08, 1.5)

    scale = build_scale(a.edo, a.escala, a.octavas)
    nlo = norm(LO)
    voces = [("lat", norm(LA), nlo, 1.0)]
    if a.lon_voz:
        voces.append(("lon", nlo, 1 - nlo, 0.6))

    events, rows = [], []
    for nombre, nv, pan, g in voces:
        cents, freq = pitch(nv, scale, a.base)
        for i in range(len(pts)):
            e = dict(t=float(onset[i]), dur=float(dur[i]), freq=float(freq[i]),
                     amp=float(amp[i] * g), pan=float(pan[i]), cents=float(cents[i]))
            events.append(e)
            rows.append([nombre, round(e["t"], 3), LA[i], LO[i], round(cents[i], 2),
                         round(e["freq"], 3), round(e["dur"], 3), round(e["amp"], 3), round(e["pan"], 3)])

    with open(a.salida + ".csv", "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["voz", "t_s", "lat", "lon", "cents", "freq_hz", "dur_s", "amp", "pan"])
        w.writerows(rows)
    sr, data = render(events)
    write_wav(a.salida + ".wav", sr, data)

    write_midi(a.salida + ".mid", events, a.bend)
    deg = degrees(a.edo, a.escala)
    write_scl(a.salida + ".scl", deg, a.escala and "escala personalizada" or f"{a.edo}-EDO")
    tabla = write_scale_table(a.salida + "_escala.csv", scale, a.base)
    graf = write_plot(a.salida + "_grafico.png", events, scale, a.base)

    print(f"\nEscala ({len(deg)} pasos por octava), primera octava:")
    print("  paso   cents      Hz   MIDI más cercana  desvío")
    for r in tabla[:len(deg) + 1]:
        print(f"  {r[0]:>4} {r[1]:>7.1f} {r[2]:>8.2f}   {r[4]:>5} ({r[3]:>3})    {r[5]:+6.1f}¢")
    print(f"\nEscritos: {a.salida}.wav .csv .mid .scl _escala.csv" + (" _grafico.png" if graf else ""))


if __name__ == "__main__":
    main()
```

</details>
