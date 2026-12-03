<img src="icon.png" alt="" width="72" height="72">

# EOPS

**Energy-Optimized Production Scheduling.** EOPS moves production orders in Business Central, Monitor ERP and Odoo to the hours with cheaper and greener electricity, while keeping every lead time and due date. The planner gets concrete suggestions such as "move this order from Tuesday 17–21 to Thursday 01–05: saves 612 DKK and 16 kg CO₂", and accepts them in the ERP.

EOPS runs on the company's own server (a Docker image, for example in the company's own Azure). No subscription, no external cloud.

**Price: €9 or 69 kr., once.** [Product page](https://johanschnor.github.io/eops/) · [Business Central](https://johanschnor.github.io/eops/business-central/) · [Monitor ERP](https://johanschnor.github.io/eops/monitor/) · [Odoo](https://johanschnor.github.io/eops/odoo/)

> This repository has no source code. EOPS is closed source. The server is delivered as the public Docker image `ghcr.io/johanschnor/eops`, which runs only with a licence (except for the Odoo module bought on the Odoo Apps Store).

## Claude connector (MCP)

With Business Central or Monitor ERP, the EOPS server can also be a remote MCP server for the company's own Claude. It is turned on with `EOPS_PUBLIC_URL` and a password, and Claude signs in through the server's own login page (OAuth). Tools:

| Tool | What it answers |
|---|---|
| `eops_status` | The server's licence and version, the latest data from the ERP, and what the meter has taught it |
| `flytteforslag` | Concrete changes to the company's own production orders (move, swap, split), each with the saving in money and CO₂ |
| `procesprofil` | Which processes are heavy or light in energy, and what one running hour is worth to move |
| `energi_naeste_dogn` | Spot price and CO₂ hour by hour as far as published, with the cheapest and greenest hours |

Prices and CO₂ for Denmark from Energinet, and for the rest of Europe from Energy-Charts or ENTSO-E.

## Requirements

- Business Central (EOPS extension), Monitor ERP, or Odoo 18 (Manufacturing)
- A server that can run a Docker container, for example Azure Container Apps
- For the Claude connector: a public HTTPS address for the server and an EOPS licence

Questions: contact.offlist@gmail.com
