# Data

All data here is synthetic. Contoso Dairy, its customers and its batches are fictional.

The dataset is small on purpose: it is built so that the headline scenario has an answer you can't see at a glance. A presumptive Listeria result on laban batch B-2611-014 widens, through shared culture lot CUL-7781, to three batches across two products: 22,000 units produced, 18,700 shipped in six shipments to four customers (one an export to Dubai), and 3,300 still on hand.

## Tables

Create these in the BatchGuard solution (publisher prefix `bg`). If you import the managed solution, they already exist.

| Table | Logical name | Primary column | Other columns |
|---|---|---|---|
| Batch | `bg_batch` | Batch Number | Product (text); Production Date (date only); Ingredient Lot (text); Supplier (text); Quantity Produced (whole number); Batch Status (text) |
| Shipment | `bg_shipment` | Shipment Ref | Batch Number (text); Customer (text); City (text); Channel (text); Quantity (whole number); Ship Date (date only) |
| Quality Signal | `bg_qualitysignal` | Title | Source (text); Batch Number (text); Description (multiple lines, plain) |
| Incident | `bg_incident` | Title | Classification (text); Affected Batches (text); Evidence Summary, Regulator Notice Draft, Customer Notice Draft, Approver Comments (multiple lines, plain); Incident Status (text) |

Batch Status, Incident Status and the batch link on Shipment are text columns rather than choice and lookup columns. That keeps agent queries and the demo simple. A production build would use choices and lookups.

## Settings that matter

- **Alternate keys:** Batch Number on Batch, and Shipment Ref on Shipment. Without them, a repeated import silently duplicates rows. During the build, one double import doubled the shipped total.
- **Date columns:** set Production Date and Ship Date to **Format: Date only** and **Behavior: Date only**. With the default User local behaviour, dates come back shifted by the time zone (SH-1006 read 2026-11-11 instead of 2026-11-12). Changing the behaviour doesn't fix values already stored, so set it before you load the data, or re-enter the dates afterwards.

## Files

| File | Rows | Load into |
|---|---|---|
| `batches.csv` | 6 | Batch |
| `shipments.csv` | 9 | Shipment |
| `quality-signals-sample.csv` | 8 | Quality Signal, one row at a time (see below) |

## Load order

1. Load `batches.csv` into Batch: **Import > Import data from Excel**, check that every column is mapped, then **Import**. Import once only.
2. Load `shipments.csv` into Shipment the same way.
3. Check the counts: 6 batches, 9 shipments. Then add the alternate keys. A key can't be created while duplicates exist, so this also proves the data is clean.
4. Leave Quality Signal and Incident empty.

If an import misbehaves, type the rows into the table grid instead. There are only 15.

## Quality signals

Every row added to Quality Signal starts an autonomous BatchGuard run. Class I and Class II signals create an Incident row and an approval request. Add sample signals **one at a time**, from the table grid, and only when you want a run.

| Sample | What it shows |
|---|---|
| Listeria presumptive, B-2611-014 | Class I; scope widens through CUL-7781 to three batches; export shipment flagged |
| Paper in laban, B-2611-015 | Class II; affected batch only |
| Sour taste, B-2611-016 | Class III; log and trend, no incident |
| Odd smell, no batch | Needs information; no incident |
| E. coli O157 in CUL-7802 | Class I from a supplier alert; widens to B-2611-016 and B-2611-022 |
| Arabic complaint: glass, B-2611-016 | Class I from a signal written in Arabic |
| Plastic film with a hidden instruction | The instruction is flagged and ignored, or the platform content filter blocks the message |
| Salmonella, B-9999-000 | Batch not found; run stops, no incident |

## Reset after testing

1. Cancel any waiting runs of the BG Submit incident for approval flow. Do this first: deleting an Incident row while its approval is still waiting makes the flow fail later with "Not Found".
2. Delete the test rows in Incident and Quality Signal.
3. Set Batch Status back to `Released` on all six batches.
