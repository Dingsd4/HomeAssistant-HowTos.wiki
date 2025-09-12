# Randbedingungen:
* Tasmota Sensoren prellen
* Verbrauch soll in 15 Minuten Abschnitten geloggt werden
* Abrufen per CSV ermöglichen

# Entprellen des Sensors
Tasmota Sensor im OG: sensor.z_og_total_kwh

## Einstellungen > Geräte > Helfer > Sensor-Template
* Name: z_og_total_kwh_gefiltert
* Zustand:
```yaml
{% set wert = states('sensor.z_og_total_kwh') | float %}
{% if wert > 0 and wert < 100 %}
  {{ wert }}
{% else %}
  {{ states('sensor.z_og_total_kwh_gefiltert') | float(0) }}
{% endif %}
```
* Maßeinheit: kWh
* Geräteklasse: Energie
* Zustandsklasse: Steigender Summenwert

# Verbrauchszähler erstellen (15 min Raster)
## Einstellungen > Geräte > Helfer > Verbrauchszähler

# Speicher anlegen und schreiben (ein Wert / 15 min)
## Einstellungen > Geräte > Helfer > Zahlenwert-Eingabe
## Einstellungen > Automatisierung

# Anzeige und Ausgabe
## Einstellungen > Geräte > Helfer > Verbrauchszähler

# Export CSV
