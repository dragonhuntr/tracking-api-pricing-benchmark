# 2026 Package Tracking API Pricing Benchmark (USPS, UPS, FedEx, DHL & 90 Carriers)

Reproducible unit-cost dataset comparing direct carrier tracking APIs against multi-carrier tracking APIs from 100 to 15,000 unique shipments/month.

- **Live interactive calculator & carrier guides**: https://lastscanned.com/cheapest-tracking-api
- **Live JSON feed**: https://lastscanned.com/pricing-benchmark.json
- **Live Markdown table**: https://lastscanned.com/pricing-benchmark.md

## Monthly Cost Comparison (1,000 to 15,000 Unique Shipments/Month)

| Volume | lastscanned (free re-polls) | EasyPost ($0.01–$0.03) | Shippo ($0.02 Starter) | Ship24 Tracking API | AfterShip Premium (API) | HaulSense ($0.28/ea) |
|---|---:|---:|---:|---:|---:|---:|
| 1,000/mo | **$19.99** ($0.0200/ea · Pro) | $10.00–$30.00 | $20.00 | $39.00 | $118.00 | $280.00 |
| 2,500/mo | **$42.49** ($0.0170/ea · Pro) | $25.00–$75.00 | $50.00 | $106.50 | Custom | $700.00 |
| 5,000/mo | **$79.99** ($0.0160/ea · Pro) | $50.00–$150.00 | Custom | $219.00 | Custom | $1400.00 |
| 10,000/mo | **$99.99** ($0.0100/ea · Growth) | $100.00–$300.00 | Custom | $444.00 | Custom | $2800.00 |
| 15,000/mo | **$99.99** ($0.0067/ea · Growth) | $150.00–$450.00 | Custom | $669.00 | Custom | $4200.00 |

## Carrier Direct-API Breakdown (90 Carriers)

See `carriers.csv` and `volumes.csv` for machine-readable tables, or browse individual breakdowns on https://lastscanned.com/cheapest-tracking-api.

| Carrier | Region | Direct Carrier API | Direct Cost & Catch | Full Breakdown |
|---|---|---|---|---|
| **USPS** (`usps`) | US | USPS Tracking API v3r2 | $0 for authorized shippers using their own Mailer ID (MID); commercial recipient-side data contracts cited from $599/mo | [Pricing](https://lastscanned.com/cheapest-tracking-api/usps) |
| **UPS** (`ups`) | US | UPS Tracking API (v1) | $0 via UPS Developer Portal with a UPS shipper account | [Pricing](https://lastscanned.com/cheapest-tracking-api/ups) |
| **FedEx** (`fedex`) | US | FedEx Track API | $0 for standard polling (30 numbers/req); paid commercial visibility tiers for automated webhooks (Advanced Integrated Visibility) | [Pricing](https://lastscanned.com/cheapest-tracking-api/fedex) |
| **DHL** (`dhl`) | Global | DHL Shipment Tracking - Unified API | $0 starter key, throttled to 250 calls/day | [Pricing](https://lastscanned.com/cheapest-tracking-api/dhl) |
| **DHL eCommerce** (`dhlecommerce`) | US | DHL eCommerce Solutions API | Contract-gated to commercial DHL eCommerce shippers | [Pricing](https://lastscanned.com/cheapest-tracking-api/dhlecommerce) |
| **Amazon Logistics** (`amazon`) | US | Amazon Selling Partner API (SP-API) | Requires Amazon Seller Central account + SP-API / LWA / IAM approval | [Pricing](https://lastscanned.com/cheapest-tracking-api/amazon) |
| **OnTrac** (`ontrac`) | US | OnTrac Shipper API | Shipper-contract gated (formerly LaserShip + OnTrac) | [Pricing](https://lastscanned.com/cheapest-tracking-api/ontrac) |
| **UniUni** (`uniuni`) | US | UniUni Commercial Shipper API | Commercial merchant contract only; no open self-serve developer portal | [Pricing](https://lastscanned.com/cheapest-tracking-api/uniuni) |
| **GOFO** (`gofo`) | US | GOFO Express Commercial Integration | Shipper contract only; no public self-serve API | [Pricing](https://lastscanned.com/cheapest-tracking-api/gofo) |
| **SpeedX** (`speedx`) | US | SpeedX Merchant Integration | Commercial shipper onboarding only; no self-serve API | [Pricing](https://lastscanned.com/cheapest-tracking-api/speedx) |
| **Veho** (`veho`) | US | Veho Shipper API | Enterprise DTC shipper contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/veho) |
| **Better Trucks** (`bettertrucks`) | US | Better Trucks Shipper API | Commercial shipper account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/bettertrucks) |
| **AxleHire** (`axlehire`) | US | Jitsu (AxleHire) Shipper API | Commercial shipper account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/axlehire) |
| **CDL Last Mile** (`cdl`) | US | CDL Last Mile Shipper Integration | Commercial shipper integration only | [Pricing](https://lastscanned.com/cheapest-tracking-api/cdl) |
| **Spee-Dee** (`speedee`) | US | Spee-Dee Delivery | No public JSON REST tracking API | [Pricing](https://lastscanned.com/cheapest-tracking-api/speedee) |
| **TForce Final Mile** (`tforce`) | US | TForce Logistics / Final Mile API | Commercial shipper contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/tforce) |
| **GLS US** (`glsus`) | US | GLS US (GSO) Web Services | GLS US shipper account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/glsus) |
| **Cirro** (`cirro`) | US | CIRRO E-Commerce / Parcel | Commercial shipper integration only | [Pricing](https://lastscanned.com/cheapest-tracking-api/cirro) |
| **OSM Worldwide** (`osm`) | US | OSM Worldwide Shipper Portal | Commercial consolidator contract only | [Pricing](https://lastscanned.com/cheapest-tracking-api/osm) |
| **Pitney Bowes** (`pitneybowes`) | US | Pitney Bowes Shipping / Tracking API | Commercial ShipAccel / enterprise Pitney Bowes contract | [Pricing](https://lastscanned.com/cheapest-tracking-api/pitneybowes) |
| **Canada Post** (`canadapost`) | Canada | Canada Post Tracking Web Service | $0 via Canada Post Developer Program (Basic auth) | [Pricing](https://lastscanned.com/cheapest-tracking-api/canadapost) |
| **Purolator** (`purolator`) | Canada | Purolator E-Ship Web Services (SOAP) | Requires Purolator commercial account & SOAP credentials | [Pricing](https://lastscanned.com/cheapest-tracking-api/purolator) |
| **Intelcom** (`intelcom`) | Canada | Intelcom / Dragonfly Shipper API | Enterprise shipper contract only; no self-serve API | [Pricing](https://lastscanned.com/cheapest-tracking-api/intelcom) |
| **Chit Chats** (`chitchats`) | Canada | Chit Chats Shipper API | Account-scoped to your own Chit Chats shipments | [Pricing](https://lastscanned.com/cheapest-tracking-api/chitchats) |
