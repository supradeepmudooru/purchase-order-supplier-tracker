# 📦 Purchase Order & Supplier Management Tracker

![Microsoft Excel](https://img.shields.io/badge/Built_in_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Live formulas](https://img.shields.io/badge/277_live_formulas-1f2937?style=for-the-badge)
![Zero errors](https://img.shields.io/badge/0_formula_errors-2ea44f?style=for-the-badge)
![Procurement](https://img.shields.io/badge/Procurement-0a66c2?style=for-the-badge)

> If a buyer handed me a new product range and said "source it," this is how I would run it.

I built this workbook to show that end to end, from the first quotes to a delivered, inspected, paid-for order, with every number working itself out.

I did not want it to be a spreadsheet of made-up totals. Everything in black is a live formula off the data in blue, so if I change an order quantity or a delivery date, the costs, timelines, defect rates and scorecards all move with it.

---

## 🗂️ What is inside

| Tab | What it does |
|:--|:--|
| 📊 **Overview** | How the workbook fits together and how to read it |
| 🌍 **Sourcing** | Same product quoted by several suppliers in China and India, scored and compared |
| 🧾 **Purchase Orders** | One line per order, price and dates pulled in automatically |
| 🚚 **Tracking** | Each order followed through to delivery, on time or late |
| 🔍 **Goods-in & Quality** | Sample inspection, defect rate against AQL, accept or hold |
| ✅ **Compliance** | UK market certificates with a countdown to expiry |
| 📈 **Supplier Scorecard** | Spend, on-time rate, defect rate and gaps by supplier |
| 📄 **PO Document** | A real purchase order that fills itself in from any PO number |

---

## 🛠️ How I work through it

**1. Sourcing.** I take each product and get quotes from several suppliers, some in China and some in India, for the exact same item. I score each one on price, lead time and quality (40 / 30 / 30) so I am comparing like with like, and the sheet flags the supplier I would pick. The cheapest quote does not always win. For the charging cable I chose a slightly dearer Chinese supplier because the quality and certifications were stronger, and for the storage box I went with the cheaper, faster option.

**2. Purchase orders.** I raise a PO against each chosen supplier. I only type the supplier and the quantity. The product, the unit price and the expected delivery date come straight from the sourcing sheet, and the order value calculates itself.

**3. Tracking.** I follow each order through deposit, production, QC, shipping and delivery. The sheet compares the actual delivery date against the expected one and marks every order on time or late on its own, so nothing slips quietly.

**4. Goods-in and quality.** When a shipment lands I inspect a sample and record the defects. The sheet works out the defect rate against our AQL limit and tells me to accept the batch or hold it. Where something failed I noted what I did about it, like raising a debit note or holding stock for re-test.

**5. Compliance.** I keep every product legal for the UK market (UKCA, CE, REACH, LFGB, OEKO-TEX) and the sheet counts down to each certificate's expiry, warning me before anything lapses.

**6. Supplier scorecard.** At any point I can see spend, on-time delivery, defect rate and compliance gaps by supplier in one view, which is what I would actually take into a supplier review.

And on the last tab there is a proper **purchase order document**. Put any PO number in and it fills itself in, ready to send to the supplier.

---

## 📝 A note on the data

The suppliers, products and figures are a realistic worked example I put together, not a real company's records. The point is the method and the way it all connects, which is exactly how I would run it with real data.

---

## ⚙️ Built with

Excel, with live formulas throughout: INDEX/MATCH lookups, SUMIFS and COUNTIFS for the scorecard, and a weighted sourcing score. No macros, no add-ins.
