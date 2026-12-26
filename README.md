# Metal Calculator

Gold and silver pricing calculator for store staff.

- `index.html` is the calculator page.
- `rates.csv` holds the Pawn, Buy and Sell rates. Every phone reads it each time the calculator opens or loads.
- Sales tax rates for out the door Sell prices are the `Tax` rows at the bottom of `rates.csv`.

## Editing rates.csv

Open `rates.csv`, click the pencil icon, change the numbers, then click **Commit changes**. Phones pick up the change within about 10 minutes.

Columns (the calculator finds each column by its header name, so the order can change; keep the header row and its names):

| Column | What goes in it |
|---|---|
| Metal | `Gold` or `Silver` |
| Transaction | `Pawn`, `Buy` or `Sell` |
| Purity | `All`, or a specific purity such as `.999` or `.900/.925`. A specific purity overrides the `All` row |
| Max or Min | Pawn and Buy: the highest percent of scrap to offer. Sell: the lowest price allowed |
| Recommended | The suggested amount |
| Basis | `% of scrap`, `$ per gram over spot` or `$ per oz over spot` |
| Start | Where the range bar starts. Pawn and Buy: the opening offer, the lowest percent of scrap. Sell: the asking price, the highest. Leave blank for the default (Pawn and Buy 30% gold, 20% silver; Sell mirrors the Min around Recommended) |
| Notes | For people only. The calculator ignores it |

Rules the calculator checks:

- Pawn and Buy always use `% of scrap`. Recommended can't be above the Max.
- Sell with `% of scrap` is the total percent: `115` means 15% over scrap. Recommended can't be below the Min.
- Sell with a dollar basis adds that amount to the spot price of pure metal. Recommended can't be below the Min.
- Start: Pawn and Buy can't be above Recommended. Sell can't be below Recommended. Set Recommended halfway between Start and Max (or Min) to keep the dot in the middle of the bar.
- Every metal, transaction and purity needs a rate: gold 10k to 24k, and silver .900, .400, .350 (coins), .925 and .999. An `All` row covers any purity without its own row.
- Never type a comma in any column except Notes: commas separate the columns. Type `1000`, not `1,000`. Commas in Notes are harmless.

If any row breaks a rule, phones ignore the whole file, keep their last good rates, and show a red warning naming the problem row. Every change is saved in the file's History, so a bad edit can be found and undone.

## Sales tax rows (bottom of rates.csv)

Each row: `Tax,City,State,Rate %`, then blanks, then Notes. For example: `Tax,Columbus,OH,8,,,,Franklin County`. City, State and Rate % must always be the 2nd, 3rd and 4th columns.

- **City** is what clerks see in the Out the door dropdown after tapping Sell.
- **State** is `OH` or `IN`. **Rate %** is the full combined rate, such as `7.25`. Copy it from what Pawn System charges.
- Rates must be above 0 and at most 10. A bad Tax row is rejected like any other bad row: phones keep their last good rates and show a red warning.
- To add a city, add a row. To retire one, delete its row.

