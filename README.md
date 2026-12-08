# Home energy rebate programs that changed in Canada and the US (2026-12)

12 home energy rebate programs changed their amount or status between 2026-10-01 and 2026-12-07 (amount changed 11, status changed 1).
Each row names the program, what it was, what it is now, the official page the new value was read from and the date we read it.

Published by HomePowerRebate (https://homepowerrebate.com/), an independent site, not a government or utility. Snapshot date: 2026-12-07.

## File

- `rebate-changes.csv`: 12 rows. Regions: British Columbia, California, New York, Nova Scotia, Vermont.

## Columns

- `change`: added, status_changed or amount_changed, compared with the baseline.
- `id`: Stable id of the fact, e.g. federal-0-national-heat-pump-rebate. A program keeps its id when its amount or status changes in our files.
- `region`: Province, state or other area the rule applies to (federal facts are 'Canada (federal)').
- `program`: Program name as the administrator calls it.
- `status_now`: Status today.
- `status_was`: Status at the baseline (status_changed rows).
- `amount_now`: Amount today.
- `amount_was`: Amount at the baseline (amount_changed rows).
- `source_url`: Official page the rule was read from (utility, government or program administrator).
- `verified_on`: ISO date we last read that page.

## How it was collected

Each row compares our hand-checked rebate facts at 2026-10-01 with today. Hand-picked: only rows where the program's own page changed. Rows that were us filling in an unverified value, rewording, or correcting an earlier mistake are left out. New York amounts come from the NYS Clean Heat program manual v3, effective Sept 1, 2026; our files picked them up on Oct 3, 2026.
A value is only changed after we read the program administrator's own page (utility, provincial or state agency, federal department); `source_url` names that page. Programs that we started covering during this period are left out: those reflect our coverage growing, not a program changing. This list is a hand-picked selection of the clearest changes, not every row that differs between the two dates.
Rebate rules change often. Treat `verified_on` as the freshness date and confirm with the administrator before relying on a row to apply.

## Limits

- Amounts are text as published (ranges, per-ton rates, conditions), not normalised numbers.
- Only changes to programs we already tracked at 2026-10-01 appear. A program missing here may still have changed.
- Currency is CAD for Canadian programs and USD for US programs.
- This is information, not advice, and not an offer or a guarantee of any rebate.

## License and citation

Creative Commons Attribution 4.0 International (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/ . Use it freely, including commercially, with credit.

Suggested citation: HomePowerRebate (2026). Home energy rebate programs that changed in Canada and the US (2026-12). https://homepowerrebate.com/data-release/

Questions or corrections: hello@homepowerrebate.com
