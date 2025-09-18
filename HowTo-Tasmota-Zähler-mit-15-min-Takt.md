# Randbedingungen:
* Tasmota Sensoren prellen
* Verbrauch soll in 15 Minuten Abschnitten geloggt werden
* Abrufen per CSV ermöglichen

# Entprellen des Sensors
Tasmota Sensor im DG: sensor.z_dg_total_kwh

## Einstellungen > Geräte > Helfer > Zahlenwert-Eingabe
* Name: z_dg_memory
* Min: 1
* Max: 1000000000

## Einstellungen > Geräte > Helfer > Sensor-Template
* Name: z_dg_filter
* Zustand:
```yaml
{% set neu = states('sensor.tasmota_z_dg_total_kwh')|float(0) %}
{% set alt = states('input.z_dg_memory')|float(0) %}
{{ neu if neu > alt and neu < 1_000_000 else alt }}
```
* Maßeinheit: kWh
* Geräteklasse: Energie
* Zustandsklasse: Steigender Summenwert

## Einstellungen > Automation > Erstellen
Sichern des gefilterten Wertes im Memory für den nächsten Filterlauf
```yaml
mode: single
triggers:
  - platform: state
    entity_id: sensor.z_dg_filter
conditions: []
actions:
  - service: input_number.set_value
    target:
      entity_id: input_number.z_dg_memory
    data:
      value: "{{ states('sensor.z_dg_filter')|float(0) }}"
```

# Verbrauchszähler erstellen (15 min Raster)
## Einstellungen > Geräte > Helfer > Verbrauchszähler
* Name: z_dg_15min_counter
* Eingangssensor: z_dg_total_kwh_gefiltert
* Zyklus: 15min
* Nettoverbrauch: nein
* Differenzwerte: nein
* Rückstellung: nein
* Immer verfügbar: nein

# Speicher anlegen und schreiben (ein Wert / 15 min)
## Einstellungen > Geräte > Helfer > Zahlenwert-Eingabe
Anmerkung: Alle Werte sind in kWh
* Name: z_dg_15min_snapshot
* Min: 0
* Max: 100000
* Schrittweite: 0.001

## Einstellungen > Automatisierung > Neue Automatisierung
Ausführen wenn der _counter_ auf 0 zurückspringt oder für 15 Minuten auf 0 gestanden ist.
Den Wert für die letzten 15 Minuten aus dem _counter_ in den _snapshot_ schreiben

```yaml
alias: Z_DG_15min_verbrauch
description: ""
triggers:
  - id: drop
    entity_id: sensor.z_dg_15min_counter
    trigger: state
  - id: stagnant
    entity_id: sensor.z_dg_15min_counter
    for: "00:15:00"
    trigger: state
conditions:
  - condition: or
    conditions:
      - condition: template
        value_template: >
          {{ trigger.id == 'drop' and (trigger.from_state.state | float(0) >
          trigger.to_state.state | float(0)) }}
      - condition: template
        value_template: |
          {{ trigger.id == 'stagnant' }}
actions:
  - target:
      entity_id: input_number.z_dg_15min_snapshot
    data:
      value: "{{ state_attr('sensor.z_dg_15min_counter', 'last_period') | float(0) }}"
    action: input_number.set_value
mode: single
```


# Anzeige und Ausgabe
## Einstellungen > Geräte > Helfer > Sensor-Template
* Name: z_dg_15min_anzeige
* Zustand: {{ states('input_number.*_15min_snapshot') | float(0) }}
* Maßeinheit: kWh
* Geräteklasse: Energie
* Zustandsklasse: Summenwert


# Export CSV
## Benutzer > Sicherheit > Langlebige Zugriffstoken > Erstellen
Token kopieren und sichern (langer text)

### Windows:
```ps1
$token = "{TOKENDATA}"
$url = "{SERVER}/api/history/period/2025-09-01T00:00:00?end_time=2025-10-01T00:00:00&filter_entity_id=sensor.z_dg_15min_anzeige"
$response = Invoke-RestMethod -Uri $url -Headers @{Authorization = "Bearer $token"} -Method Get
$response | ConvertTo-Json -Depth 10 | Out-File "2025-09-z_dg_15min_anzeige.json"
$data = $response[0] | Where-Object { $_.state -ne "unknown" }
$data.Count
$data | Select-Object `
    @{Name="Zeit";Expression={$_.last_updated}}, `
    @{Name="Wert";Expression={$_.state}} `
    | Export-Csv -Path "2025-09-z_dg_15min_anzeige.csv" -NoTypeInformation -Encoding UTF8
```