# Hass-intel timeline card

A minimal Lovelace card that shows which appliances ran today on a 00:00–24:00 axis: one row per appliance with its icon, a bar for each run, and today's energy. Tap a row for energy, run time, number of runs, average power and every run, with a link to the energy sensor's history.

![Hass-intel timeline card](screenshot.png)

It reads `sensor.hass_intel_energy_timeline`, which [hass-intel](https://github.com/greberg) publishes from its energy model (NILM, version 0.4.0 or later). The card has no dependencies.

## Install with HACS

1. HACS → ⋮ → Custom repositories → add `https://github.com/greberg/hass-intel-timeline-card`, type **Dashboard**.
2. Search for **Hass-intel timeline card** and download it. HACS adds the dashboard resource.
3. Reload the browser.

## Configuration

```yaml
type: custom:hass-intel-timeline-card
entity: sensor.hass_intel_energy_timeline   # optional
title: Maskiner idag                         # optional, "" hides it
min_probability: 0.4                         # hide runs the model is less sure of
group: true                                  # one row per group, e.g. an induction hob
show_unknown: false                          # row for loads the model couldn't identify
show_idle: false                             # also list appliances that didn't run
feedback: true                               # ✓ / ✎ / ✗ per run, to teach the model
```

## Teaching the model

Open a row and each run has three buttons: ✓ (right), ✎ (it was another appliance, picked from a list) and ✗ (not one of the appliances). The card fires the Home Assistant event `hass_intel_feedback` with `{event_id, label}`, and hass-intel (0.5.0 or later) learns from it: real power, spread, duration and time of day per appliance, and hidden signatures for recurring loads that aren't any of them. Labelled runs show "rätt" or what the model first thought, with an undo button. Firing events needs an admin user.

## Data format

The sensor's state is the number of runs today. Its attributes:

```json
{
  "date": "2026-11-29",
  "updated": "09:30",
  "runs": 6,
  "appliances": [
    {"id": "washer", "name": "Washer", "icon": "mdi:washing-machine", "group": null, "kwh": 1.24,
     "runs": [{"s": 505.0, "e": 544.0, "w": 2044, "kwh": 1.33, "p": 0.94}]}
  ],
  "groups": {"induction_hob": {"name": "Induction hob", "icon": "mdi:stove"}}
}
```

`s` and `e` are minutes after midnight, `w` the power in W, `p` the model's probability, and `"on": true` marks a run still in progress, `id` is the event id for feedback, `lbl` the user's label (`"none"` = not an appliance) and `was` the model's pick when the label differs. Each appliance's history link opens `sensor.<id>_energy`.
