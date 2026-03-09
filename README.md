# NutriCalc — Hydroponic Nutrient Calculator

**NutriCalc** is a professional hydroponic nutrient formulation solver with chemical pricing and MQTT integration for automated pump control.

## Quick Start

```bash
pip install -r nutricalc/requirements.txt
cd nutricalc
python server.py
# Open http://localhost:8100
```

## Features

- **Advanced Solver** - Least-squares nutrient formula optimization
- **Chemical Database** - 21+ built-in compounds with custom support
- **Pricing Integration** - Automated chemical price scraping
- **MQTT Dispatch** - Publish formulas to pump controllers
- **Live Updates** - WebSocket progress broadcasting
- **Formula Storage** - Save & recall nutrient recipes

## How It Works

1. **Input** - Select target nutrient levels (PPM) and available compounds
2. **Solve** - Algorithm calculates optimal weights per liter
3. **Review** - Check EC estimate, cost per batch, deviation analysis
4. **Dispatch** - Publish via MQTT to LoRaLink pump controllers
5. **Monitor** - Track real-time farm automation

## Interface with LoRaLink

NutriCalc publishes nutrient formulas to LoRaLink-controlled pump systems:

```
NutriCalc Server (port 8100)
    ↓ MQTT publish
  [Broker]
    ↓
LoRaLink Device (port 8000)
    ↓ relays to hardware
Pump Controllers
```

**Topics:**
- `nutricalc/dose` - Formula summary (volume, EC, pH targets)
- `nutricalc/pump/{id}` - Per-pump channel (grams, ml, label)
- `nutricalc/ack/{pump_id}` - Pump completion feedback

See `INTEGRATION.md` in the LoRaLink repository for full details.

## API Reference

### Chemistry
- `GET /api/chemicals` - List compounds & elements
- `POST /api/chemicals` - Add custom compound
- `PATCH /api/chemicals/{id}` - Update compound pricing

### Solver
- `POST /api/solve` - Calculate nutrient formula
- `POST /api/reverse_solve` - Calculate PPM from weights

### Formulas
- `GET /api/formulas` - List saved formulas
- `POST /api/formulas` - Save formula
- `GET /api/formulas/{id}` - Retrieve formula
- `DELETE /api/formulas/{id}` - Delete formula

### MQTT
- `GET /api/mqtt/config` - Get broker settings
- `PUT /api/mqtt/config` - Update broker settings
- `POST /api/mqtt/publish` - Dispatch to pumps
- `GET /api/mqtt/status` - Connection status

### Pricing
- `GET /api/prices` - All scraped prices
- `GET /api/prices/{id}` - Prices for compound
- `POST /api/prices/refresh` - Trigger scrape
- `GET /api/prices/status` - Scrape progress

## Configuration

### MQTT Connection (nutricalc/mqtt_config.json)
```json
{
  "host": "localhost",
  "port": 1883,
  "topic_prefix": "nutricalc",
  "client_id": "nutricalc-server",
  "pump_map": {"Pump A": "1", "Pump B": "2"}
}
```

### Price Scraping (nutricalc/price_config.json)
```json
{
  "source_types": ["bulk_retail", "lab_supplier"],
  "auto_refresh_on_startup": false,
  "delay_seconds": 1.5
}
```

## Development

```bash
# Add new compound
curl -X POST http://localhost:8100/api/chemicals \
  -H "Content-Type: application/json" \
  -d '{"name":"Potassium Chloride","formula":"KCl","elements":{"K":52.4,"Cl":47.6}}'

# Run solver
curl -X POST http://localhost:8100/api/solve \
  -H "Content-Type: application/json" \
  -d '{"targets":{"N":200,"P":50,"K":150},"compound_ids":[1,2,3],"volume_L":100}'
```

## Specifications

- **Compounds:** 21 built-in + unlimited custom
- **Elements:** 17 (N, P, K, Ca, Mg, S, Fe, Mn, Zn, Cu, B, Mo, Cl, Na, Al, Co, Li)
- **Solver Speed:** ~100ms per formula
- **Batch Range:** 1-1000L
- **Accuracy:** ±2% deviation

## Requirements

- Python 3.9+
- FastAPI, Uvicorn
- Paho MQTT
- scipy, numpy
- beautifulsoup4 (price scraping)

## Deployment

See `docs/` for production setup guides:
- Docker deployment
- MQTT broker configuration
- Reverse proxy setup

## Support

For LoRaLink integration, see the companion repository:
https://github.com/thynk3rbot/loralink

---

**Status:** Production Ready
**License:** Open Source
