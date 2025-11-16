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
* Name: z_dg_15min_ramp
* Eingangssensor: z_dg_filter
* Zyklus: 15min
* Nettoverbrauch: nein
* Differenzwerte: nein
* Rückstellung: nein
* Immer verfügbar: nein

# Speicher anlegen und schreiben (ein Wert / 15 min)
## Einstellungen > Geräte > Helfer > Zahlenwert-Eingabe
Anmerkung: Alle Werte sind in kWh
* Name: z_dg_15min
* Min: 0
* Max: 1000000000

## Einstellungen > Automatisierung > Neue Automatisierung
Ausführen wenn der _counter_ auf 0 zurückspringt oder für 15 Minuten auf 0 gestanden ist.
Den Wert für die letzten 15 Minuten aus dem _counter_ in den _snapshot_ schreiben

```yaml
alias: z_pv_15min
triggers:
  - id: drop
    entity_id: sensor.z_pv_15min_ramp
    trigger: state
  - id: stagnant
    entity_id: sensor.z_pv_15min_ramp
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
      entity_id: input_number.z_pv_15min
    data:
      value: "{{ state_attr('sensor.z_pv_15min_ramp', 'last_period') | float(0) }}"
    action: input_number.set_value
mode: single
```

# Anzeige und Ausgabe
## Einstellungen > Geräte > Helfer > Sensor-Template
* Name: z_dg_15min_anzeige
* Zustand:
```yaml
{{ states('input_number.z_dg_15min') }}
```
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

### Auswertung:
```csharp
using MathNet.Numerics.Interpolation;
using System.Globalization;
using System.Net.Http.Headers;
using System.Text;
using System.Text.Json;
using System.Text.Json.Serialization;

const string server = "";
const string token = "";

const string sensor_og = "z_og_filter";
const string sensor_eg = "z_eg_filter";
const string sensor_ug = "z_ug_filter";
const string sensor_dg = "z_dg_filter";

var dateStart = new DateTime(2025, 10, 1);
var dateEnd = new DateTime(2025, 11, 1);
var sensors = new[] { "smartmeter_ip_bezogene_wirkenergie", sensor_og, sensor_ug, sensor_eg, sensor_dg, };

using var client = new HttpClient();
client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", token);
Dictionary<string, IList<StateEntry>> everything = new();

foreach (var sensor in sensors)
{
    var fileName = $"{dateStart:yyyy-MM-dd}_{sensor}.json";
    var content = string.Empty;
    if (!File.Exists(fileName))
    {
        var url = $"{server}/api/history/period/{dateStart:yyyy-MM-dd}T00:00:00?end_time={dateEnd:yyyy-MM-dd}T00:00:00&filter_entity_id=sensor.{sensor}";
        content = await client.GetStringAsync(url);
        await File.WriteAllTextAsync(fileName, content, Encoding.UTF8);
    }
    else
    {
        content = await File.ReadAllTextAsync(fileName, Encoding.UTF8);
    }

    var options = new JsonSerializerOptions { PropertyNameCaseInsensitive = true };
    var parsed = JsonSerializer.Deserialize<List<List<StateEntry>>>(content, options);
    var data = parsed?[0].Where(x => x.State != "unknown").ToList() ?? throw new Exception();
    Console.WriteLine($"{sensor} Gefundene Einträge: {data.Count}");
    everything[sensor] = data;
}

var net = Interpolate(everything["smartmeter_ip_bezogene_wirkenergie"]);
var dg = Interpolate(everything[sensor_dg]);
var og = Interpolate(everything[sensor_og]);
var eg = Interpolate(everything[sensor_eg]);
var ug = Interpolate(everything[sensor_ug]);

using var resultCsv = File.CreateText("result.csv");
resultCsv.WriteLine("Datum;Uhrzeit Start;Uhrzeit Ende;Netzbezug (kWh);Gesamtverbrauch (kWh);DG (kWh);DG Netz%;EG (kWh);EG Netz%;OG (kWh);OK Netz%;UG (kWh);UG Netz%;");
var part = TimeSpan.FromMinutes(15);

for (DateTime i = dateStart; i < dateEnd; i = i + part)
{
    var next = i + part;

    var c_net = Get(net, next, i);

    var c_dg = Get(dg, next, i);
    var c_eg = Get(eg, next, i);
    var c_ug = Get(ug, next, i);
    var c_og = Get(og, next, i);

    var c_all = c_dg + c_eg + c_ug + c_og;
    var c_max = Math.Max(c_net, c_all);

    resultCsv.Write($"{i:yyyy-MM-dd};");
    resultCsv.Write($"{i:HH:mm:ss};");
    resultCsv.Write($"{next:HH:mm:ss};");
    resultCsv.Write($"{c_net};");
    resultCsv.Write($"{c_all};");
    resultCsv.Write($"{c_dg};");
    resultCsv.Write($"{c_dg / c_all:P};");
    resultCsv.Write($"{c_eg};");
    resultCsv.Write($"{c_eg / c_all:P};");
    resultCsv.Write($"{c_og};");
    resultCsv.Write($"{c_og / c_all:P};");
    resultCsv.Write($"{c_ug};");
    resultCsv.Write($"{c_ug / c_all:P};");
    resultCsv.WriteLine();
}

double Get(IInterpolation spline, DateTime next, DateTime i)
{
    var y1 = spline.Interpolate(next.Ticks);
    var y2 = spline.Interpolate(i.Ticks);
    if (y1 < y2) throw new Exception();
    return Math.Round(y1 - y2, 2);
}

resultCsv.Close();

static IInterpolation Interpolate(IList<StateEntry> data)
{
    var filtered = data.Where(d => double.TryParse(d.State, out _)).ToArray();
    var x = filtered.Select(d => (double)d.LastChanged.Ticks);
    var y = filtered.Select(d => double.Parse(d.State, CultureInfo.InvariantCulture));
    if (filtered.First().Attributes.UnitOfMeasurement == "Wh")
    {
        y = y.Select(i => i / 1000d);
    }
    else if (filtered.First().EntityId.Contains("kwh") && filtered.First().EntityId.Contains("tasmota"))
    {
    }
    else if (filtered.First().Attributes.UnitOfMeasurement != "kWh")
    {
        throw new NotImplementedException();
    }
    return LinearSpline.Interpolate(x, y);
}

public record StateEntry
{
    [JsonPropertyName("entity_id")]
    public string EntityId { get; set; } = string.Empty;

    [JsonPropertyName("state")]
    public string State { get; set; } = string.Empty;

    [JsonPropertyName("last_updated")]
    public DateTimeOffset LastUpdated { get; set; }

    [JsonPropertyName("last_changed")]
    public DateTimeOffset LastChanged { get; set; }

    [JsonPropertyName("attributes")]
    public Attributes Attributes { get; set; } = new();
}

public record Attributes
{
    [JsonPropertyName("state_class")]
    public string StateClass { get; set; } = string.Empty;

    [JsonPropertyName("unit_of_measurement")]
    public string UnitOfMeasurement { get; set; } = string.Empty;

    [JsonPropertyName("device_class")]
    public string DeviceClass { get; set; } = string.Empty;

    [JsonPropertyName("friendly_name")]
    public string FriendlyName { get; set; } = string.Empty;
}
```