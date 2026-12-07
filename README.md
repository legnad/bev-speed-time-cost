# Schneller fahren = schneller ankommen?

Interaktiver Rechner für Elektroautos: Wie verändern sich Reisezeit (inklusive Ladestopps) und Stromkosten mit dem Autobahntempo? Verglichen werden 22 aktuelle Modelle von Mercedes-Benz, BMW, VW, Škoda, Audi, Tesla, Hyundai, Kia, Volvo, Zeekr, BYD und Renault. Zehn davon sind beim Start eingeblendet, die übrigen lassen sich per Klick zuschalten.

**Live:** https://legnad.github.io/bev-speed-time-cost/

## Was der Rechner zeigt

- Gesamtreisezeit über dem Tempo, mit der Zahl der Ladestopps
- Stromkosten der Fahrt (Heimstrom für den Start-Akku, Schnellladepreis für unterwegs)
- Akkuverlauf beim gewählten Tempo, mit Dauer und Ladehub jedes Stopps
- Akkustand und Restreichweite bei Ankunft

## Modell

- **Verbrauch** bei konstantem Tempo `v` (km/h):
  `base + aero · v² + aux_kw · 100 / v` in kWh/100 km.
  `base` steht für Roll- und Antriebsverluste, `aero` für den Luftwiderstand. Beide sind auf Test- und WLTP-Autobahnwerte kalibriert.
- **Laden:** Die Ladekurve (Akkustand → kW) wird linear interpoliert und durch die Leistung der Ladesäule begrenzt. Geladen wird ab 10 % bis höchstens 80 %, beim letzten Stopp nur bis zum Bedarf plus 10 % Reserve. Pro Stopp kommen 7 Minuten fürs Rangieren dazu.
- **Kosten:** Verbrauchter Strom aus dem Start-Akku zum Hauspreis plus 10 % Ladeverluste, unterwegs geladener Strom zum Schnellladepreis plus 5 %.
- **Vereinfachungen:** Konstantes Tempo, keine Steigungen, kein Stau, keine Temperaturabhängigkeit der Ladekurve.

Das ist ein Modell und keine Messung. Es zeigt Größenordnung und Rangfolge, aber keine minutengenauen Werte.

## Daten

Alle Fahrzeugdaten und Annahmen stehen in [`cars.yaml`](cars.yaml), mit Quellen zu jedem Auto. So kommt ein neues Auto dazu:

```yaml
  - id: mein-auto           # eindeutig, ohne Leerzeichen
    name: Kurzname          # erscheint in Legende und Tabelle
    full_name: Hersteller Modell Variante
    color: "#123456"
    line: dashed            # solid (Mercedes) oder dashed (andere)
    default_visible: false  # optional: beim Start ausgeblendet
    battery_kwh: 77         # netto
    vmax_kmh: 180
    consumption: { base: 6.0, aero: 0.00095 }
    charge_curve: [[0, 150], [10, 175], [50, 140], [80, 80], [100, 20]]
    sources:
      - https://...
```

Korrekturen und neue Autos gerne als Issue oder Pull Request, am besten mit Quelle.

## Lokal starten

Die Seite lädt `cars.yaml` per `fetch`. Über `file://` funktioniert das nicht, deshalb einen kleinen Webserver verwenden:

```sh
python3 -m http.server
# dann http://localhost:8000 öffnen
```

Chart.js und js-yaml werden über cdnjs geladen, einen Build-Schritt gibt es nicht.
