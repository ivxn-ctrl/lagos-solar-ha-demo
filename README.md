# Lagos Solar HA Demo

A Home Assistant project that simulates a Lagos home coping with unreliable grid power. When the grid drops or the battery runs low, it automatically switches off a load to protect the battery, and brings it back when it is safe.

## The problem
In many Lagos homes, grid power cuts out often and the inverter battery drains fast. A smart system should protect the battery without anyone having to do it by hand.

## How it works
Four automations, written for Home Assistant (see `config/automations.yaml`):

| # | Rule | What it does |
|---|------|--------------|
| 1 | Grid off, shed load | When the grid turns off, the light turns off |
| 2 | Grid back, restore load | When the grid returns, the light turns on, but only if the battery is above 30% |
| 3 | Low battery, shed load | When the battery drops below 30%, the light turns off |
| 4 | Battery recovered, restore load | When the battery rises above 40%, the light turns on |

Rules 3 and 4 use different thresholds (30% to shed, 40% to restore) so the light does not flicker on and off when the battery hovers around one level.

## Dashboard
![Grid on](screenshots/grid-on-server.png) 
![Grid on](screenshots/grid-on-companion.png)
![Grid off](screenshots/grid-off-server.png)
![Grid off](screenshots/grid-on-companion.png)

## What is real and what is simulated
- **Simulated:** the grid status (a toggle helper) and the battery level (a slider helper), because my inverter does not share this data with Home Assistant.
- **Real:** Home Assistant running in Podman on Fedora Linux, and the automations themselves. I also tested with a real Tuya Zigbee light through a Tuya gateway.

## Limitations
- The Tuya gateway uses the cloud, so it needs internet. In a real power cut, the router, gateway and Home Assistant machine would also need backup power.
- Next step: detect the grid with a real sensor, such as a smart plug on a grid-only socket, in place of the toggle.

## Tools
Home Assistant, Podman, Fedora Linux, YAML, Git/GitHub.

## Contact
Need help setting up Home Assistant? Contact me at [ivanonyeji@gmail.com].
