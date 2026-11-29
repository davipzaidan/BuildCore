# BuildCore

BuildCore is a full-stack web application for configuring custom PCs and shopping for components. I built it as the final project for my vocational IT program, where it received a grade of **20/20**.

The configurator checks hardware compatibility as users select parts, recommends CPU and GPU pairings, and estimates the power supply wattage a build needs. Users can save their builds or add a completed build to the cart.

**[Watch the configurator demo (Portuguese)](https://www.youtube.com/watch?v=DpiP8tTAuio&t=620s)** · Starts at **10:20**, with the compatibility walkthrough. CPU and GPU recommendations are shown at **11:55**.

I’m working on a short demo in English and will add it here soon.

## Hardware compatibility

Users can start with any component. The configurator updates the available choices as the build changes, and the backend validates the combination before saving it.

| Check | What BuildCore compares |
| --- | --- |
| CPU and motherboard | The socket identifiers of both parts |
| RAM and motherboard | The RAM module’s DDR type and the type supported by the motherboard |
| GPU and cooler clearance | The GPU’s length and the cooler’s height against the case limits |
| Power supply | The PSU’s rated wattage against the recommended minimum for the build |

The power supply calculation starts with estimated consumption from the selected parts. It adds headroom and rounds the recommended wattage up to the next 50 W increment.

## CPU and GPU recommendations

Raw CPU and GPU benchmark scores from TechPowerUp use different scales. I scaled GPU scores linearly and calibrated a nonlinear curve for CPUs up to a reference score, with linear scaling above it.

Once the user selects a CPU or GPU, the configurator ranks candidates for the other part by the absolute difference between their normalized scores. The smallest gap ranks first. The same method works in either direction.

I calibrated the scoring using five reference pairings. For example, the **Ryzen 5 7500F** scored **61.58** and the **Radeon RX 7700 XT** scored **58.25**, a gap of **3.33** points. This score helps rank combinations in the catalog. Actual performance also depends on the workload and, in games, on resolution and settings.

## Database design

I separated technical hardware data from store listings. A `Component` stores shared fields, such as name and brand, while specialized tables hold fields for CPUs, GPUs, RAM, and other part types. An `Article` stores the listing’s price, stock, and visibility. Multiple listings can share the same technical specifications. A build item records the selected component and can also reference a specific listing.

CPUs and motherboards reference a shared `Socket` table, so the compatibility rule can compare IDs consistently. A cooler can support multiple sockets, which the `CoolerSocket` join table represents.

```mermaid
erDiagram
    SOCKET ||--o{ CPU : "is referenced by"
    SOCKET ||--o{ MOTHERBOARD : "is referenced by"
    SOCKET ||--o{ COOLER_SOCKET : "is referenced by"
    COOLER ||--o{ COOLER_SOCKET : "has"
```

## Catalog, checkout, and order history

- **Faceted search.** The catalog combines values with OR within a filter group and AND across groups. When calculating the counts for a group, it keeps the other filters active and ignores the selection in that group. For example, the brand counts can still show alternatives that match the selected socket after the user selects a brand.
- **Stock validation.** Checkout checks the total quantity of each listing across individual items and complete builds. If a listing appears once in a build and twice as an individual item, the backend checks stock for all three units together.
- **Order history.** The simulated checkout stores a snapshot of the customer and delivery details. Order lines also record quantities and prices at checkout, preserving the original purchase details when an address or listing changes.

The application also includes account management and an administration panel for the catalog, stock, and orders.

## Tech stack

- **Frontend** — React, TypeScript, and Vite
- **Backend** — Python and FastAPI, with a REST API
- **Data** — SQLAlchemy, SQLite for local development, and Alembic for schema migrations

## Project report
[Full project report (PDF, in Portuguese)](docs/buildcore-project-report.pdf)

