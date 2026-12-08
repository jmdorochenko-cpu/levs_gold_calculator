# Metal Calculator

Gold and silver pricing calculator for store staff.

- `index.html` is the calculator page.
- `rates.csv` holds the Pawn, Buy and Sell rates. Every phone reads it each time the calculator opens or loads.
- Sales tax rates for out the door Sell prices are the `Tax` rows at the bottom of `rates.csv`.

## Editing rates.csv

Open `rates.csv`, click the pencil icon, change the numbers, then click **Commit changes**. Phones pick up the change within about 10 minutes.

Columns, in this order:

| Column | What goes in it |
|---|---|
| Metal | `Gold` or `Silver` |
| Transaction | `Pawn`, `Buy` or `Sell` |
| Purity | `All`, or a specific purity such as `.999` or `.900/.925`. A specific purity overrides the `All` row |
| Max or Min | Pawn and Buy: the highest percent of scrap to offer. Sell: the lowest price allowed |
| Recommended | The suggested amount |
| Basis | `% of scrap`, `$ per gram over spot` or `$ per oz over spot` |
| Notes | For people only. The calculator ignores it |

Rules the calculator checks:

- Pawn and Buy always use `% of scrap`. Recommended can't be above the Max.
- Sell with `% of scrap` is the total percent: `115` means 15% over scrap. Recommended can't be below the Min.
- Sell with a dollar basis adds that amount to the spot price of pure metal. Recommended can't be below the Min.
- Every metal, transaction and purity needs a rate: gold 10k to 24k, and silver .900, .925 and .999.
- Never type a comma in the first six columns: commas separate the columns. Type `1000`, not `1,000`. Commas in Notes are harmless.

If any row breaks a rule, phones ignore the whole file, keep their last good rates, and show a red warning naming the problem row. Every change is saved in the file's History, so a bad edit can be found and undone.

## Sales tax rows (bottom of rates.csv)

Each row: `Tax,City,State,Rate %,,,Notes`. For example: `Tax,Columbus,OH,8,,,Franklin County`.

- **City** is what clerks see in the Out the door dropdown after tapping Sell.
- **State** is `OH` or `IN`. **Rate %** is the full combined rate, such as `7.25`. Copy it from what Pawn System charges.
- Rates must be above 0 and at most 10. A bad Tax row is rejected like any other bad row: phones keep their last good rates and show a red warning.
- To add a city, add a row. To retire one, delete its row.

