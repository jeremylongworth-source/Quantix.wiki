# Common use cases

Use Quantix when a colleague needs to see the inputs, method, and exact result behind an operations calculation.

## Standardize a quantity before comparing records

An analyst has one worksheet in kilograms and another in grams. Choose **Unit conversion**, enter the quantity and units, and save the record if another person needs to check the conversion. Try the included 2 kg request. It returns **2000 g**, expressed exactly as **2000/1**. [Calculate and replay](Calculate-and-Replay)

## Review a proposed reorder point

An inventory planner needs to explain how lead-time demand and safety stock affect a reorder point for one item. Select **Inventory reorder point** and enter demand, lead time, safety stock, and rounding policy. You can also import an accepted row exported by Flux. The bundled Flux example uses 5 items per day, 3 days of lead time, and 2 items of safety stock to produce **17 items**. Save the record with the assumptions you used. [Import from Flux](Calculate-and-Replay#import-a-flux-request)

## Compare material yield between batches

A production analyst needs to review the proportion of material recovered in two batches. Choose **Material yield** and use the same measurement basis for each batch. For a trial run, enter 20 kg of input and 18 kg of output with a basis such as `dry-mass`. The yield is **0.9**, or exactly **9/10**. Save one record per batch so a reviewer can replay each calculation. [Methods and records](Methods-and-Records)

[Back to the wiki home](Home)
