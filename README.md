# ACTESA2TAK

A Node-RED flow that polls the ACT Emergency Services Agency (ESA) live incident feed and publishes incidents as Cursor-on-Target (CoT) events to a TAK server.

## What it does
- Every 2 minutes: polls `https://esa.act.gov.au/feeds/currentincidents.xml`
- Maps each incident to a TAK icon and CoT type (fire, MVA, hazmat, rescue and more), with status in the callsign
- Every 10 minutes: pulls BOM CAP-AU warnings from the public BOM FTP (`ftp.bom.gov.au/anon/gen/fwo/`, anonymous), resolves each warning area to a polygon (BOM district polygons cached under `node-red/bom_district_polygons`), and sends point + boundary CoT events
- Sends everything to a TAK server over TLS TCP (tab: "ESA Incidnts to TAK (streamlined)")

## Prerequisites
- Node-RED 4.x with:
  - `node-red-contrib-tak` (TAK serialiser node)
  - Built-in: `xml`, `http request`, `tcp out`, `exec`, `function`
- `curl` available to Node-RED (the BOM FTP pull runs it via `exec`)
- A TAK server reachable over TLS TCP, and a TAK client certificate and key

## Configuration
Before importing, set the following values in the flow:

| Node | Field | Placeholder | Description |
|---|---|---|---|
| `tcp out` | Host | `YOUR_TAK_SERVER` | Your TAK server hostname or IP |
| `tcp out` | Port | `YOUR_TAK_PORT` | Your TAK server TLS port (typically 8089) |
| `tls-config` | Certificate | `YOUR_CERT_NAME` | Your TAK client certificate (.pem) |
| `tls-config` | Key | `YOUR_KEY_NAME` | Your TAK client key (.key) |

Certificates and keys are not in this repo: upload them in the `tls-config` node after import.

## Icon set

Uses the Google iconset bundled with TAK clients (UUID `f7f71666-8b28-4b57-9fbb-e38e61d33b79`). This iconset is included by default in ATAK and TAKware.

## Incident type mapping

| Keyword | Icon |
|---|---|
| Fire / Bush Fire / Burn | firedept.png |
| Motor Vehicle Accident | police.png |
| Hazmat | caution.png |
| Animal Rescue | flag.png |
| Tree | parks.png |
| Southcare (aeromedical) | heliport.png |
| Gas Pipeline Incident | square.png |
| Electrical / Power Lines | star.png |
| Pedestrian | cycling.png |
| Ambulance Response | CoT type `a-n-G-E-V-U-A` |

## Data source

ACT ESA current incidents feed: https://esa.act.gov.au/feeds/currentincidents.xml

This is a public feed requiring no authentication.
