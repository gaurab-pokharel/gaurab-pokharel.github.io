## Overview

Eviction is a leading path into homelessness in the United States. Cities and states fund assistance that can keep households housed, but many tenants do not learn about it before a case reaches court. Door-to-door canvassing is a promising way to close that gap, but canvassers' time is scarce, so the choice of which properties they visit decides how much good it does.

Cities increasingly make that choice with tenant-unaware predictions, which use records about properties, owners and neighborhoods and none about households: tenant data are rarely available to local governments, and scoring households raises fairness and procedural concerns. Such a prediction cannot say which household is at risk, so canvassers visit every unit of a selected property.

Earlier work ranks properties by the probability of at least one filing, which favors large properties: a 40-unit property has forty chances to produce one. At six minutes per unit it also takes four staff-hours, time that could reach more filings at several smaller properties. TUPaIR (Tenant-Unaware Prediction and Informed Routing) ranks properties by expected filings per unit visited and plans routes within a fixed budget of staff-hours.

> **Key takeaway:** With predictions built from the same data, choosing properties by expected filings per unit visited instead of by risk finds about 48% more future eviction filings per staff-hour when budgets are tight. It also spreads canvassing across far more properties and neighborhoods.

## How TUPaIR works

We link eviction filings with property, ownership and neighborhood records for 31,360 rental properties with two or more units in St. Louis, Missouri. Each prediction uses a property's previous twelve months of records to forecast its filings over the next six. We fit the models on one period, calibrate on the next, and test everything unchanged on a later six months ending in March 2026.

A classifier estimates each property's chance of at least one filing. For properties with five or more units, a count model predicts the number of filings, and the priority score is that count divided by the number of units. Counts are too sparse to model for two-to-four-unit properties, so a property of that size in the top tenth of risk scores for its size gets the filing rate such properties showed in the calibration period, divided by its units. The rest are not considered.

Because every unit takes six minutes, the score ranks properties by expected filings per hour spent at doors. Priority targeting routes canvassers through the best-ranked properties that fit the budget. Route optimization treats the task as an orienteering problem, choosing which properties to visit and in what order at once. Both count six minutes per unit plus travel between properties.

## What we found

We compare TUPaIR with ranking by risk, the NEO-T-O strategy from earlier work in St. Louis, given the same 117 features so that a gain cannot come from a better predictor; those features improve prediction only slightly. The outcome is the number of eviction filings later recorded at visited properties per 100 staff-hours, travel included.

Future eviction filings found per 100 staff-hours in the test period:

| Budget (staff-hours) | Ranking by risk | TUPaIR priority targeting | TUPaIR route optimization |
| --- | --- | --- | --- |
| 500 | 100.9 | 149.8 | 149.8 |
| 1,000 | 88.3 | 130.6 | 130.6 |
| 2,500 | 78.7 | 95.8 | 95.7 |
| 5,000 | 63.4 | 70.0 | 70.0 |

- At 500 and 1,000 staff-hours, both TUPaIR policies find 47.9% to 48.5% more future filings per staff-hour than ranking by risk.
- The advantage is largest when budgets are tightest and shrinks as the budget grows.
- The two TUPaIR policies perform almost identically, so most of the gain comes from the priority score itself.

Ranking by risk fills its top 1,000 with large properties: 88.7% have ten or more units, and the median has 50. TUPaIR's top 1,000 has a median of 4 units, and 54.1% of it has two to four (Figure 1). The two lists share only 402 properties.

<figure>
  <img src="size-composition.png"
       alt="Bar chart of the share of the top 1,000 properties in four size bands, from two to four units up to fifty or more, for ranking by risk and for TUPaIR"
       width="600" loading="lazy" />
  <figcaption><strong>Figure 1.</strong> Size of the 1,000 highest-priority properties in the test period. Blue is ranking by risk (labeled NEO-TO); orange is TUPaIR priority targeting. Ranking by risk puts half of its list in properties with 50 or more units, while TUPaIR puts more than half in properties with two to four.</figcaption>
</figure>

At 5,000 staff-hours, both rules select about the same number of units, but TUPaIR spreads them over 3,516 properties in 247 census tracts, against 352 properties in 142 tracts (Figure 2). At 1,000 hours, the units TUPaIR selects sit in tracts with higher shares of renters (58.9% against 51.6%) and of Black residents (63.3% against 51.4%), the groups on whom eviction falls hardest.

<figure>
  <img src="outreach-maps.png"
       alt="Two maps of St. Louis census tracts side by side, shaded by each tract's share of the units selected for canvassing, with many more tracts shaded on the TUPaIR map"
       width="800" loading="lazy" />
  <figcaption><strong>Figure 2.</strong> Where canvassing goes in the test period under a 5,000-hour budget. Each census tract is shaded by its share of the selected units; gray tracts get no visits. TUPaIR (right) spreads about the same number of units over roughly ten times as many properties as ranking by risk (left).</figcaption>
</figure>

## What this means for canvassing programs

A risk score says whether a property is likely to see a filing. A canvassing program also needs to know what a visit is worth for the time it costs. Building that cost into the ranking made the same data go about half again as far at tight budgets, much further than the richer features did.

These results come from a retrospective simulation in one city. The outcome counts recorded filings, not tenants reached or helped, and the neighborhood comparisons describe where canvassing goes without showing that one policy is fairer. The next step is a field study that measures contact rates and assistance uptake and estimates service and travel times.
