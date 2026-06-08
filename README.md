# ACTESA2TAK

A Node-RED flow that polls the ACT Emergency Services Agency (ESA) live incident feed and publishes incidents as Cursor-on-Target (CoT) events to a TAK server.

## What it does

- Polls `https://esa.act.gov.au/feeds/currentincidents.xml` every 2 minutes
- Parses each incident from the GeoRSS feed
- Maps incident types to appropriate TAK icons (fire, MVA, hazmat, rescue, etc.)
- Sends CoT point events to a TAK server over TLS TCP

## Prerequisites

- Node-RED with the following nodes installed:
  - `node-red-contrib-tak` (TAK serialiser node)
  - Built-in: `xml`, `http request`, `tcp out`
- A running TAK server accessible over TCP with TLS
- A valid TAK client certificate and key

## Configuration

Before importing, set the following values in the flow:

| Node | Field | Description |
|---|---|---|
| `tcp out` (ESA Channel) | Host | Your TAK server hostname or IP |
| `tcp out` (ESA Channel) | Port | Your TAK server TCP port (typically 8089) |
| `tls-config` (ESA) | Certificate name | Your TAK client certificate filename (.pem) |
| `tls-config` (ESA) | Key name | Your TAK client key filename (.key) |

These are marked as `YOUR_TAK_SERVER`, `YOUR_TAK_PORT`, `YOUR_CERT_NAME`, and `YOUR_KEY_NAME` in the flow JSON.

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
