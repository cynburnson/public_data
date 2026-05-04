# Pennsylvania County Engagement Selector

An interactive tool for selecting Pennsylvania counties across a variety of structural and performance characteristics. Tracks coverage across OCYF regions, BH HealthChoices zones, BH-MCOs, CCAP county classes, population tiers, and child welfare indicators to help build a balanced, representative sample of counties.

Built with the assistance of Claude (Anthropic).

## How to Use

Open `index.html` in any modern browser. No installation or build step required.

- **Map:** Click a county on the map to select or deselect it. Hover for a tooltip with county data. Selected counties fill blue.
- **Table:** Click a row to select or deselect. Columns are sortable. Use the search bar and filter pills (region, zone, size, class) to narrow the view.
- **Coverage tracker (sidebar):** Monitors progress toward full representation across OCYF regions (4), BH zones (5), BH-MCOs (6), and CCAP classes (8). Shows which categories still need coverage.
- **Mix targets (sidebar):** Tracks selection against recommended minimums for population centers, rural counties, high foster care rate counties, and high congregate care counties.

## Data Sources

All data in this tool is publicly available. The five primary sources are listed below.

### 1. KIDS COUNT Data Center / AFCARS

**Publisher:** Pennsylvania Partnerships for Children (PPC), Pennsylvania's KIDS COUNT partner. Underlying data drawn from AFCARS (Adoption and Foster Care Analysis and Reporting System), the federal data collection on children in foster care.

**URL:** https://datacenter.aecf.org (filter: Pennsylvania, county level, foster care)

**Time period:** October 2021 through September 2022 (federal fiscal year 2022).

**Data used:**
- Children served during reporting period, by county ("FC #" column)
- Child population under 18 (used in rate calculation)
- Rate per 1,000 child population ("Rate/1K" column)
- Placement setting breakdown by county, used to calculate congregate care percentage ("Cong%" column): (Group Home + Institution) / Total * 100. "Group Home" and "Institution" are standard AFCARS placement categories. This definition does not include shelters, supervised independent living, or other non-family placements.

**Notes:** Four counties (Forest, Fulton, Potter, Union) have foster care counts suppressed in the source due to small cell sizes and display as "--" in the tool. Snyder and Sullivan report zero children served; these are true zeros, not suppressions.

### 2. Pennsylvania DHS, Office of Children, Youth, and Families (OCYF)

**Publisher:** PA Department of Human Services.

**URL:** https://www.dhs.pa.gov/Services/Assistance/Pages/Regional-OCYF-Offices.aspx

**Data used:** OCYF regional office structure, which assigns each of the 67 counties to one of four regions: Central (24 counties), Northeast (14), Southeast (6), Western (23).

### 3. Pennsylvania DHS, HealthChoices Behavioral Health Program

**Publisher:** PA Department of Human Services.

**URLs:**
- BH-MCO by county: https://www.dhs.pa.gov/HealthChoices/HC-Services/Pages/BehavioralHealth-MCOs.aspx
- Statewide managed care map (zones): https://www.dhs.pa.gov/Services/Assistance/Pages/Statewide-MCO-Map.aspx

**Data used:** BH HealthChoices zone assignments and BH-MCO (managed care organization) assignments for each county. Five zones: Lehigh/Capital (13 counties), Northeast (22), Northwest (17), Southeast (5), Southwest (10). Six MCOs operate across these zones: Beacon Health, Carelon Health (listed as "Carelon Health of PA" in some DHS sources), Community Behavioral Health (Philadelphia only), Community Care Behavioral Health, Magellan Behavioral Health (Bucks only), and PerformCare.

### 4. County Commissioners Association of Pennsylvania (CCAP)

**Publisher:** CCAP.

**URL:** https://www.pacounties.org/about/pennsylvania-county-by-class

**Data used:** County class assignments. Nine classes based on population: 1st (Philadelphia, 1 county), 2nd (Allegheny, 1), 2A (4), 3rd (11), 4th (9), 5th (7), 6th (24), 7th (4), 8th (6). Validated against the CCAP website as of April 2026.

The "Large / Mid / Rural" filter in the tool is a convenience grouping derived from CCAP class, not an official designation: Large = 1st through 3rd class; Mid = 4th and 5th; Rural = 6th through 8th.

### 5. U.S. Census Bureau (Map Geometry)

**Publisher:** U.S. Census Bureau, distributed via the `us-atlas` npm package.

**URL:** https://cdn.jsdelivr.net/npm/us-atlas@3/counties-albers-10m.json

**Data used:** County boundary shapes for Pennsylvania's 67 counties (FIPS 42001-42133), pre-projected to Albers USA. The PA-only topology (~16KB) is embedded directly in the HTML file so the map renders without any external data fetch at runtime. FIPS codes are the standard Census Bureau county identifiers.

## Validation Summary

All data fields were programmatically cross-checked against their public sources in April 2026:

| Field | Source | Result |
|---|---|---|
| Foster care count (67 counties) | KIDS COUNT / AFCARS | 63 exact match, 4 correctly suppressed |
| Rate per 1,000 | KIDS COUNT / AFCARS | 0 mismatches |
| Child population | KIDS COUNT / AFCARS | 0 mismatches |
| Congregate care % | KIDS COUNT / AFCARS | 0 mismatches (within rounding) |
| Internal consistency (fc/pop*1000 = rate) | Calculated | 0 discrepancies |
| OCYF regions | PA DHS / OCYF | 0 mismatches |
| BH zones | PA DHS / HealthChoices | 0 mismatches |
| BH-MCO assignments | PA DHS / HealthChoices | 0 mismatches (name abbreviation only) |
| CCAP classes | pacounties.org | 0 mismatches |
| FIPS codes | U.S. Census Bureau | 0 mismatches |
| Map geometry (67 counties) | us-atlas / Census Bureau | 67/67 match |

## Known Limitations

- **Data vintage:** Foster care data is from FFY 2022 (Oct 2021 - Sep 2022). County-level counts can shift significantly year to year. This is the most recent publicly available county-level AFCARS data from KIDS COUNT as of the tool's creation.
- **Congregate care scope:** Includes AFCARS "Group Home" and "Institution" categories only. Does not include shelters or other non-family placements.
- **Suppressed data:** Four counties (Forest, Fulton, Potter, Union) have suppressed foster care counts. Their rate per 1,000 is also unavailable. These counties still appear in the tool for selection but show "--" for count and rate.
- **MCO name variations:** "Carelon Health" in the tool corresponds to "Carelon Health of PA" in some DHS documents. These refer to the same organization.
- **Static data:** The tool does not update automatically. Updated data would need to be manually incorporated into the embedded JavaScript data array.

## Technical Notes

The tool is a single self-contained HTML file (~41KB). External CDN scripts are loaded for React 18, ReactDOM, and topojson-client. The PA county topology is embedded directly, so the map renders without any additional data fetch.

Runs in any modern browser. No server, build step, or installation required.

## License

Internal working tool. Data sources are publicly available.
