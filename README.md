# Purchase Order & Supplier Management Tracker

![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoft-excel&logoColor=white)
![Sourcing](https://img.shields.io/badge/sourcing-China%20%26%20India-005EA5)
![Procurement](https://img.shields.io/badge/Procurement-6E4B9E)

If a buyer handed me a new product range and said "source it," this is how I would run it. One Excel workbook that goes end to end, from the first quotes to a delivered, inspected, paid-for order, with every number working itself out.

**[Download the workbook →](Purchase-Order-and-Supplier-Management-Tracker.xlsx)**

![Supplier scorecard: committed spend, on-time delivery, defect rate and spend by supplier](preview.png)

## What is in the workbook

| Metric | Value |
| :-- | :-- |
| Products sourced | 5 |
| Supplier quotes compared | 15 |
| Suppliers selected | 5 |
| Purchase orders raised | 14 |
| Sourced from | China & India |

Everything in black is a live formula off the data in blue, so if I change an order quantity or a delivery date, the costs, timelines, defect rates and scorecards all move with it. No made-up totals.

## How I work through it

**1. Sourcing.** I take each product and get quotes from several suppliers, some in China and some in India, for the exact same item. I score each one on price, lead time and quality (40 / 30 / 30) so I am comparing like with like, and the sheet flags the supplier I would pick. The cheapest quote does not always win. For the charging cable I chose a slightly dearer Chinese supplier because the quality and certifications were stronger, and for the storage box I went with the cheaper, faster option.

**2. Purchase orders.** I raise a PO against each chosen supplier. I only type the supplier and the quantity. The product, the unit price and the expected delivery date come straight from the sourcing sheet, and the order value calculates itself.

**3. Tracking.** I follow each order through deposit, production, QC, shipping and delivery. The sheet compares the actual delivery date against the expected one and marks every order on time or late on its own, so nothing slips quietly.

**4. Goods-in and quality.** When a shipment lands I inspect a sample and record the defects. The sheet works out the defect rate against our AQL limit and tells me to accept the batch or hold it. Where something failed I noted what I did about it, like raising a debit note or holding stock for re-test.

**5. Compliance.** I keep every product legal for the UK market (UKCA, CE, REACH, LFGB, OEKO-TEX) and the sheet counts down to each certificate's expiry, warning me before anything lapses.

**6. Supplier scorecard.** At any point I can see spend, on-time delivery, defect rate and compliance gaps by supplier in one view, which is what I would actually take into a supplier review.

And on the last tab there is a proper purchase order document. Put any PO number in and it fills itself in, ready to send to the supplier.

## What is in here

- `README.md`: this file
- `Purchase-Order-and-Supplier-Management-Tracker.xlsx`: the workbook, eight tabs, all live
- `preview.png`: the supplier scorecard view

## A note on the data

The suppliers, products and figures are a realistic worked example I put together, not a real company's records. The point is the method and the way it all connects, which is exactly how I would run it with real data.

## Built by

Supradeep Reddy Mudooru. Built in Excel, with the sheets linked so everything recalculates as the inputs change. No macros, no add-ins.
