# 2026 Package Tracking API Pricing Benchmark (USPS, UPS, FedEx, DHL & 96 Carriers)

Reproducible unit-cost dataset comparing direct carrier tracking APIs against multi-carrier tracking APIs from 100 to 15,000 unique shipments/month across **1,087 live carriers**.

- **Updated**: December 18, 2026
- **Live interactive calculator & carrier guides**: https://lastscanned.com/cheapest-tracking-api
- **Live JSON feed**: https://lastscanned.com/pricing-benchmark.json
- **Live Markdown table**: https://lastscanned.com/pricing-benchmark.md

## Guides (December 2026)

- [The Real Cost of USPS Tracking APIs in 2026: Official v3r2 ($599/mo Recipient Gate) vs. Multi-Carrier Aggregators](usps-tracking-api-cost-2026.md)
- [Tracking Two-Hop Cross-Border Handoffs (YunExpress, Yanwen, 4PX, Cainiao → USPS, UniUni, SpeedX) as One Shipment](two-hop-cross-border-handoffs-2026.md)
- [HTTP 402 Package Tracking API for AI Agents: Remote Streamable HTTP MCP Server for Claude, ChatGPT & Cursor](http-402-mcp-package-tracking-2026.md)

## Monthly Cost Comparison (1,000 to 15,000 Unique Shipments/Month)

| Volume | lastscanned (free re-polls) | Shippo ($0.02 Starter) | EasyPost (USPS / other) | Ship24 Tracking API | AfterShip Premium (API) |
|---|---:|---:|---:|---:|---:|
| 100/mo | **$2.00** (MPP: 4×$0.50) | $2.00 | $3.00 / $2.00 | $39.00 (1k min) | $118 ($99 annual) |
| 1,000/mo | **$19.99** (Pro) | $20.00 | $30.00 / $20.00 | $39.00 | $118 ($99 annual) |
| 2,500/mo | **$42.49** (Pro) | $50.00 | $75.00 / $50.00 | $99.00 | $579.00 |
| 5,000/mo | **$79.99** (Pro) | Custom | $150.00 / $100.00 | $99.00 | $579 ($479 annual) |
| 10,000/mo | **$99.99** (Growth) | Custom | $300.00 / $200.00 | $249.00 | Custom (>5k) |
| 15,000/mo | **$99.99** (Growth) | Custom | $450.00 / $300.00 | $349.00 | Custom (>5k) |

## Carrier Direct-API Breakdown (96 Carriers)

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
| **GOFO** (`gofo`) | US | GOFO Express Commercial Integration | Shipper contract only; commercial shipper-gated API | [Pricing](https://lastscanned.com/cheapest-tracking-api/gofo) |
| **SpeedX** (`speedx`) | US | SpeedX Merchant Integration | Commercial shipper onboarding only; account-manager API key required | [Pricing](https://lastscanned.com/cheapest-tracking-api/speedx) |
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
| **Intelcom** (`intelcom`) | Canada | Intelcom / Dragonfly Shipper API | Enterprise shipper contract only; account-manager API key required | [Pricing](https://lastscanned.com/cheapest-tracking-api/intelcom) |
| **Chit Chats** (`chitchats`) | Canada | Chit Chats Shipper API | Account-scoped to your own Chit Chats shipments | [Pricing](https://lastscanned.com/cheapest-tracking-api/chitchats) |
| **Canpar Express** (`canpar`) | Canada | Canpar Express Web Services | Canpar business account credentials required | [Pricing](https://lastscanned.com/cheapest-tracking-api/canpar) |
| **Loomis Express** (`loomis`) | Canada | Loomis Express Web Services | Loomis Express commercial account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/loomis) |
| **Stallion Express** (`stallionexpress`) | Canada | Stallion Express API | Merchant-account scoped | [Pricing](https://lastscanned.com/cheapest-tracking-api/stallionexpress) |
| **Straightship** (`straightship`) | Canada | Straightship Commercial Portal | Commercial shipper contract only | [Pricing](https://lastscanned.com/cheapest-tracking-api/straightship) |
| **Australia Post** (`auspost`) | APAC | Australia Post Shipping & Tracking API | Requires Australia Post Business Credit / MyPost Business approval | [Pricing](https://lastscanned.com/cheapest-tracking-api/auspost) |
| **Sendle** (`sendle`) | APAC | Sendle API | Requires Sendle merchant account for API credentials | [Pricing](https://lastscanned.com/cheapest-tracking-api/sendle) |
| **CouriersPlease** (`couriersplease`) | APAC | CouriersPlease API | Australian commercial shipper account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/couriersplease) |
| **Team Global Express** (`teamglobalexpress`) | APAC | Team Global Express (MyToll) API | Commercial MyToll account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/teamglobalexpress) |
| **NZ Post** (`nzpost`) | APAC | NZ Post ParcelTrack API | NZ Post Developer Portal OAuth + account approval | [Pricing](https://lastscanned.com/cheapest-tracking-api/nzpost) |
| **Dragonfly Australia** (`dragonfly`) | APAC | Dragonfly Shipping Commercial API | Enterprise shipper onboarding only | [Pricing](https://lastscanned.com/cheapest-tracking-api/dragonfly) |
| **Royal Mail** (`royalmail`) | UK | Royal Mail Tracking API v2 | Requires approved Royal Mail business account and Developer Portal subscription | [Pricing](https://lastscanned.com/cheapest-tracking-api/royalmail) |
| **Evri** (`evri`) | UK | Evri Commercial Shipper API | Commercial UK retailer contract only | [Pricing](https://lastscanned.com/cheapest-tracking-api/evri) |
| **DPD UK** (`dpduk`) | UK | DPD UK GeoSession API | UK commercial DPD shipper account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/dpduk) |
| **DPD Local** (`dpdlocal`) | UK | DPD Local Commercial API | UK commercial DPD Local account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/dpdlocal) |
| **DPD** (`dpd`) | Europe | DPD Group Country APIs | Separate commercial accounts per European DPD entity | [Pricing](https://lastscanned.com/cheapest-tracking-api/dpd) |
| **GLS Group Europe** (`gls`) | Europe | GLS Group Track & Trace API | Commercial GLS business contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/gls) |
| **PostNL** (`postnl`) | Europe | PostNL Shipping Status API | PostNL business contract + API key approval | [Pricing](https://lastscanned.com/cheapest-tracking-api/postnl) |
| **La Poste / Colissimo** (`laposte`) | Europe | La Poste Okapi Suivi v2 API | Free developer key with strict rate limits; French commercial setup for Colissimo webhooks | [Pricing](https://lastscanned.com/cheapest-tracking-api/laposte) |
| **Chronopost** (`chronopost`) | Europe | Chronopost Tracking Web Service (SOAP) | French Chronopost business account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/chronopost) |
| **Correos** (`correos`) | Europe | Correos España Localizador API | Spanish business contract for commercial API access | [Pricing](https://lastscanned.com/cheapest-tracking-api/correos) |
| **InPost** (`inpost`) | Europe | InPost ShipX API | Free ShipX token for InPost merchants | [Pricing](https://lastscanned.com/cheapest-tracking-api/inpost) |
| **Swiss Post** (`swisspost`) | Europe | Swiss Post Barcode / Tracking API | Swiss Post business customer contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/swisspost) |
| **PostNord** (`postnord`) | Europe | PostNord Developer Track & Trace API | Developer key with Nordic-only scope | [Pricing](https://lastscanned.com/cheapest-tracking-api/postnord) |
| **Hermes Germany** (`hermesde`) | Europe | Hermes Germany Business API | German commercial Hermes contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/hermesde) |
| **BRT (Bartolini)** (`brt`) | Europe | BRT (Bartolini) Web Services | Italian commercial shipper contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/brt) |
| **Poste Italiane** (`posteitaliane`) | Europe | Poste Italiane Crono / Delivery API | Italian business contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/posteitaliane) |
| **bpost** (`bpost`) | Europe | bpost Shipping Manager / Track API | Belgian bpost commercial contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/bpost) |
| **Österreichische Post** (`austrianpost`) | Europe | Österreichische Post PLC API | Austrian business contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/austrianpost) |
| **Packeta** (`packeta`) | Europe | Packeta (Zásilkovna) Merchant API | Merchant-account scoped | [Pricing](https://lastscanned.com/cheapest-tracking-api/packeta) |
| **SEUR** (`seur`) | Europe | SEUR Integration API | Spanish commercial SEUR account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/seur) |
| **CTT Portugal** (`ctt`) | Europe | CTT Portugal / CTT Express API | Iberian commercial account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/ctt) |
| **Nacex** (`nacex`) | Europe | Nacex (MyNacex) Web Services | Spanish/Portuguese commercial account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/nacex) |
| **Raben** (`raben`) | Europe | myRaben EDI / API | European B2B freight account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/raben) |
| **YunExpress** (`yunexpress`) | Cross-border | YunExpress Merchant OpenAPI | Chinese commercial merchant account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/yunexpress) |
| **Yanwen** (`yanwen`) | Cross-border | Yanwen Logistics Merchant API | Direct China merchant account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/yanwen) |
| **4PX** (`4px`) | Cross-border | 4PX Open Platform API | 4PX commercial seller account + app approval | [Pricing](https://lastscanned.com/cheapest-tracking-api/4px) |
| **Cainiao** (`cainiao`) | Cross-border | Cainiao / AliExpress Open Platform | Alibaba / AliExpress developer app approval required | [Pricing](https://lastscanned.com/cheapest-tracking-api/cainiao) |
| **CNE Express** (`cne`) | Cross-border | CNE Express Merchant API | Direct CNE merchant account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/cne) |
| **SunYou** (`sunyou`) | Cross-border | SunYou Logistics Merchant API | Direct SunYou merchant account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/sunyou) |
| **SF Express** (`sfexpress`) | Cross-border | SF Express Open Platform (ODP) | SF Express business account + Chinese enterprise verification | [Pricing](https://lastscanned.com/cheapest-tracking-api/sfexpress) |
| **Wanb Express** (`wanbexpress`) | Cross-border | Wanb Express Merchant API | Direct Wanb shipper account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/wanbexpress) |
| **JS Express** (`jsexpress`) | Cross-border | JS Express Merchant Portal | Commercial shipper account only | [Pricing](https://lastscanned.com/cheapest-tracking-api/jsexpress) |
| **Asendia** (`asendia`) | Cross-border | Asendia e-PAQ API | Commercial Asendia shipper contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/asendia) |
| **Landmark Global** (`landmark`) | Cross-border | Landmark Global Mercury API | Commercial bpost / Landmark Global contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/landmark) |
| **APC Postal Logistics** (`apc`) | Cross-border | APC Postal Logistics API | Commercial shipper contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/apc) |
| **Aramex** (`aramex`) | MENA | Aramex Shipping & Tracking API | Requires Aramex commercial account, PIN, entity & credentials in every call | [Pricing](https://lastscanned.com/cheapest-tracking-api/aramex) |
| **Estafeta** (`estafeta`) | LATAM | Estafeta Mexico Tracking API | Mexican commercial Estafeta contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/estafeta) |
| **Paquetexpress** (`paquetexpress`) | LATAM | Paquetexpress Commercial Web Services | Mexican commercial shipper account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/paquetexpress) |
| **Coordinadora** (`coordinadora`) | LATAM | Coordinadora Mercantil API | Colombian business account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/coordinadora) |
| **Inter Rapidísimo** (`interrapidisimo`) | LATAM | Inter Rapidísimo Business Integration | Colombian commercial contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/interrapidisimo) |
| **SPX Express Brazil** (`spxbr`) | LATAM | SPX Express Brazil | Shopee / commercial merchant integration only | [Pricing](https://lastscanned.com/cheapest-tracking-api/spxbr) |
| **OCA** (`oca`) | LATAM | OCA Argentina e-Pak API | Argentine commercial shipper account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/oca) |
| **Andreani** (`andreani`) | LATAM | Andreani Developers API | Argentine commercial Andreani contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/andreani) |
| **Total Express** (`totalexpress`) | LATAM | Total Express Brazil EDI / API | Brazilian commercial shipper contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/totalexpress) |
| **Yamato Transport** (`yamato`) | APAC | Yamato Transport (Kuroneko) B2 API | Japanese corporate Yamato account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/yamato) |
| **Japan Post** (`japanpost`) | APAC | Japan Post Web Tracking | No open self-serve JSON REST API | [Pricing](https://lastscanned.com/cheapest-tracking-api/japanpost) |
| **Sagawa Express** (`sagawa`) | APAC | Sagawa Express Smart Club API | Japanese corporate shipper account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/sagawa) |
| **Singapore Post** (`singpost`) | APAC | SingPost Speedpost API | Singapore commercial account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/singpost) |
| **Korea Post** (`koreapost`) | APAC | Korea Post Open API (data.go.kr) | Requires Korean public data portal registration | [Pricing](https://lastscanned.com/cheapest-tracking-api/koreapost) |
| **CJ Logistics** (`cjlogistics`) | APAC | CJ Logistics Korea Business API | Korean commercial shipper contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/cjlogistics) |
| **Ninja Van** (`ninjavan`) | APAC | Ninja Van Shipper API | Southeast Asia merchant account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/ninjavan) |
| **Delhivery** (`delhivery`) | APAC | Delhivery One Shipper API | Indian commercial shipper account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/delhivery) |
| **Blue Dart** (`bluedart`) | APAC | Blue Dart TrackDart API | Indian commercial Blue Dart account + license key | [Pricing](https://lastscanned.com/cheapest-tracking-api/bluedart) |
| **India Post** (`indiapost`) | APAC | India Post Web Portal | No open self-serve JSON tracking API | [Pricing](https://lastscanned.com/cheapest-tracking-api/indiapost) |
| **KEX Express Thailand** (`kex`) | APAC | KEX Express (Kerry Express Thailand) API | Thai commercial merchant account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/kex) |
| **T-cat (Taiwan Pelican Express)** (`tcat`) | APAC | T-cat Taiwan (黑貓宅急便) Business API | Taiwanese commercial shipper contract required | [Pricing](https://lastscanned.com/cheapest-tracking-api/tcat) |
| **Hongkong Post** (`hongkongpost`) | APAC | Hongkong Post Mail Tracking | No open self-serve JSON REST API | [Pricing](https://lastscanned.com/cheapest-tracking-api/hongkongpost) |
| **China Post** (`chinapost`) | Cross-border | China Post / EMS Web Portal | No open self-serve English JSON REST API | [Pricing](https://lastscanned.com/cheapest-tracking-api/chinapost) |
| **Meest** (`meest`) | Cross-border | Meest Group Merchant API | Commercial Meest shipper account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/meest) |
| **ACS Courier** (`acscourier`) | Europe | ACS Courier Web Services | Greek/Cypriot commercial ACS account required | [Pricing](https://lastscanned.com/cheapest-tracking-api/acscourier) |
| **SPX Express Vietnam** (`spxvn`) | APAC | SPX Express Vietnam | Shopee / commercial merchant integration only | [Pricing](https://lastscanned.com/cheapest-tracking-api/spxvn) |
| **SwiftX Express** (`swiftx`) | US | SwiftX Express (Cainiao US last-mile) | No public self-serve developer API | [Pricing](https://lastscanned.com/cheapest-tracking-api/swiftx) |
