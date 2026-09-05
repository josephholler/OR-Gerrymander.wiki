Welcome to the OR-Gerrymander wiki!

## Input options & metadata

- [x] Include statement "This map was created using data from the Redistricting Data Hub, redistrictingdatahub.org."
  - Pyung added the RDH attribution line to the data-sources section (3.2.1).
- [x] metadata / record for states with multiple years / district configurations, e.g. the parameters from the header YAML
  - Pyung: the result_set folder and the HTML file name now encode state, group, office, focal_party, resolution, and district_year, plus vote_year when it differs and the plan when named; run_params.txt is saved in each result folder. Running or comparing multiple years together is a separate item.
- [x] may need to use `blocks`, which would need to be stored in the `private` folder
  - Joe switched the census download to geography = "block".
  - Pyung added a `resolution` param (block.gpkg / block_groups.gpkg). All inputs now live under private, since RDH data cannot be redistributed and block data is too large to commit.
- [x] redistricting data hub may also provide data disaggregated/interpolated to blocks (they do calculate this later,
  - Joe confirmed RDH provides block-disaggregated election results (e.g. "2024 General Election Results Disaggregated to the 2020 Block"), available later.
- [x] Allow older election data to be used; ... step back from `G24PRER` and a grep function to just looking for the `R` and `D` codes in the seventh character, or even to switch between "presidential" PRE and "congressional" CON elections.
  - Pyung replaced the G24PRER grep with position-based detection (year = chars 2-3, office = 4-6, party = 7th character), driven by the `vote_year` and `office` params.
- [x] Allow users to define the minority political party (DEM or REP), and output text after determining the minority party saying what the minority was.
  - Pyung added a `focal_party` param (auto / DEM / REP) and a document line stating the chosen party ("auto" picks the statewide underdog). The display now uses "focal party" throughout.
- [x] replace race_vars with one minority_vars list using exclusively the P4 variables ... Include an all-encompassing coalition "minority" variable as well (total - non-hispanic white)
  - Pyung: minority-vars now builds one P4-based list; coalition is total minus non-Hispanic White alone (P4_001N - P4_005N). A parallel P2-based list (minority_vars_tot) gives the same groups on the total population.
- [x] allow for alternative district files / configurations
  - Pyung added a `plan` param to select a specific district file in the state folder; the plan also feeds result_set so plans do not overwrite each other.
- [x] because we will want to be able to have 2+ analyses for the same state/year combination ... the `result_set` variable needs more information ... save a text file within the result set ...
  - Pyung: result_set encodes the settings so 2+ runs do not overwrite, and run_params.txt records the header params in each result folder.
- [x] add Emily as an author of the `Rmd` file
  - Pyung added Emily Zhou as an author.
- [ ] keep several district-plan files in the input folder (private, alongside the RDH data).
- [x] make the district plan selectable (e.g. SB4). When a plan is named, carry the plan name into the saved HTML output (filename or title); if none is named, default to that year's plan
  - Pyung: `plan` names a file in the state folder; the knit output filename appends the plan name, and result_set carries it. With no plan named it falls back to districts.gpkg or that year's TIGER map.


## Defining minority groups

- [x] it's a very thorny question whether minority groups should be defined by their race/ethnicity *alone* or in combination with other groups. In the middle of the two, two-or-more responses could be divided amongst the races they report. The legal answer to this question is up in the air, buried in the details of court briefs, and more crucial now that multi-race reporting is possible and more common. I can't discern whether any court case has decided how this should be calculated, and it weighs on both the block-voting and compact minority-majority district Gingles preconditions. Some expert witnesses simply calculate multiple versions and present them all as evidence.
- [x] Default is "alone" (count a race by itself). Of the two other ways to count multiracial people, "alone or in combination" is now supported (from the 2020 DHC file, on the total population); splitting two-or-more responses among races is still deferred.
- [x] regarding minority groups: we could also add a group_label along the lines of "All Minorities" or "coalition" to be calculated as `P4_001N - P4_005N`  (total - not Hispanic, White alone) for the `coalition` minority-majority idea.
- [x] Include a coalition row (total - non-Hispanic White alone) in the merged table
  - Pyung: the statewide table has a "Coalition (all but White NH)" row just above Total; the per-district tables also carry a Coalition column.
- [x] I think desc-race and desc-hispanic should be one table, relying exclusively on `P4` variables that differentiate race and ethnicity
- [x] Rows are the mutually exclusive P4 categories (non-Hispanic White alone, Black alone, AIAN alone, Asian alone, NHPI alone, Some Other Race alone, Two or More, Hispanic any race), a coalition row above Total, highlight the group of interest, columns show count and percent on both total-population and VAP bases
  - Pyung: the statewide composition table matches this exactly, with VAP count and percent beside total-population count and percent, a Coalition row above Total, and the analysis group's row highlighted.
- [x] Simultaneously, our `minority` variable is an inclusive one at present. Should we just make an `inclusive` version and an `exclusive` version of each minority variable? People will ultimately want to know the results of both versions of the analysis.
- [x] Make both versions of each minority variable, selectable
  - Pyung: `counting` = "alone" (exclusive) or "combination" (inclusive). "combination" pulls the group's alone-or-in-combination count from the 2020 DHC file (table P7) and reports that group on the total-population basis, since the DHC publishes that count only for the total population. Applies to a single race; ignored for Hispanic and coalition, and falls back to "alone" if the DHC count is unavailable.
- [x] also show a total-population basis, not only voting-age population
- [x] Folded into the merged table above (total-population and VAP columns side by side)
  - Pyung: the statewide table shows both bases side by side, and there is a per-district total-population composition table beside the voting-age one.


## Dot density mapping

- [x] store dot density point layer as a geopackage (data/derived/public/State/... for possible use in other software
  - Pyung: the group dot layer is written to data/derived/public/<state>/dot_density_<group>.gpkg (census-derived, shareable); the focal-party vote dot layer stays in the private result folder because it is built from non-redistributable RDH data.
- [x] render district boundaries above dot density layer
  - Pyung: district boundaries are drawn over the dots (grey20, linewidth 0.45).
- [x] You can re-use the 'minority' and 'Total' variables already calculated rather than re-calculating them.
  - Pyung: the dot map reuses minority and pop_basis from blockgroups_calc.
- [x] sometimes a larger dot with more transparency may be more visible
  - Pyung: dots are semi-transparent, and the colored group/party dots are drawn larger than the grey "other" dots.
- [x] change the racial highlight color; blue and grey are too similar to read
  - Pyung: the group color is now a deep orange (#B34700), clearly distinct from the grey "other" dots.


## Visualizing voting data

- [x] summarize voting by district, just as race has been summarized
  - Pyung: the voting summary table has a statewide row on top, plus total, focal-party, and other-party votes and the focal-party share by district.
- [x] dot density of voting, just as dot density of minority groups
  - Pyung: a focal-party-vote dot map runs whenever precinct data is present.


## Area-weighted estimates of many variables

- [x] presently, code applies AWR to racial data from census units into districts twice
  - Pyung: the duplicate census-to-district area-weighting is gone. 
- [x] presently, Joe's code kept renaming variables (e.g. Total, awTotal, bgTotal...) throughout the areal reaggegation process, but Pyung's code had maintained the same name throughout (census units -> fragments -> districts). Pyung's approach is probably better.
- [x] refactor AWR into two reusable functions and remove the duplicate race AWR
  - Pyung: rewrote the area-weighting as two reusable functions, disaggregate_to_fragments() (F1: cuts a coarse unit into area-weighted fragments) and aggregate_to_target() (F2: sums those fragments up into each district or reference shape). The data now flows one way, from block groups to fragments to target, with no step recomputing and one variable name kept throughout. Both the descriptive table and the analysis use them, the duplicate census-to-district intersection is gone, and the results are identical to before.
- [x] state which population every quantity uses. total population vs voting-age population (VAP), and the source unit where relevant (e.g. precinct). apply it to variable names (pop_total vs pop_vap), table headers, axis labels, and legends. no bare "population" or "minority share" without the basis named
  - Pyung: pop_basis is the run's analysis denominator (VAP for "alone", total pop for "combination"), pop_total is the all-ages total, and the descriptive tables use pop_vap and pop_total. Captions, legends, and axis labels already name the basis.


## CRSs

- [x] The minimum bounding circle (MBC) is built in EPSG 3395 (World Mercator).
  - Pyung: d_mbc is projected with st_transform(3395), built with st_minimum_bounding_circle(), then transformed back to 4269 for storage.
- [x] Polsby-Popper is computed geodesically on EPSG 4269 (NAD83 geographic).
  - Pyung: with s2 off, lwgeom measures geodesic area and perimeter on EPSG 4269, and compact_shp uses those. No separate projection.
- [x] The CPC growth distance is a geodesic distance between fragment and district centroids.
  - Pyung: uses geosphere::distGeo on lon/lat instead of the old projected Euclidean distance. Geodesic, vectorized.


## Language

- [x] packing could be called "concentration" in all cases, even when it's minor/insignificant
- [x] cracking could be called "dispersion"
- [x] the more judgmental 'packing' and 'cracking' terms could be used when there's clear evidence of gerrymandering
- [x] use neutral terms first, Concentration and Dilution, not packing/cracking
  - Pyung: all figure legends, map labels, and CPC dot fills read Concentration / Dilution. packing and cracking are reserved for the interpretation text where there is clear gerrymandering evidence.
- [x] Cdiff or Delta-C?
  - Pyung: all display text (headings, captions, prose) reads Delta-C (ΔC).


## Graphs / Results
- [x] multiple overlapping symbols, at least in my software versions
  - Pyung: the composition figure uses open, distinct shapes plus a color per reference 
- [x] replace the single 50% threshold with a 47.5% and 52.5% pair of lines, showing a margin band instead of a hard cut
  - Pyung: the figure marks a tight band at 47.5 and 52.5 and a wider band at 45 and 55 with dashed lines, and the caption explains them.


### CPC decomposition figure (redesign of Joe's figure)
Purpose. This figure shows what the single ΔC diff score cannot, which regions the district captured and excluded and how their composition differs. Keep it easy to interpret and non-redundant. CPC only, since captured is always empty for convex hull and MBC.

- [ ] order districts by the length of the identity region, currently ordered by ΔC (flagged important)
- [ ] keep the identity bar centered, origin in the middle, centered on identity not on the total
- [ ] pair the figure with a statewide map, match districts by color or by name
- [ ] put the legend inside the plot
- [ ] basis differs by analysis. minority version on total population, partisan version on total votes
- [ ] be careful with a numeric axis. axis numbers can be misinterpreted, so label what one unit of length means and what the stacked bar total represents, or avoid raw numbers

Open (needs a decision)
- [ ] size encoding. region size (population) via bar thickness or weight, or leave marks uniform. trade off against color contrast
- [ ] whether to use a total-population axis and a VAP axis at all, given the axis-number caution
- [ ] bivariate color (two variables on two color axes) or single-variable color
- [ ] the middle version between minority and partisan (the "???" in the memo), what it is if anything

Pyung's Memo (not a team item yet)
- dumbbell / paired-dot alternative. one row per district, an excluded-region dot and a captured-region dot on a minority-share axis, direction reads from dot position. prototype available


## Outputs
- Will be helpful to have geopackages of districts, constructed reference shapes with data, and the fragments with area-weighted data
- Map population-weighted center of each district, perhaps as a white dot for each? Some will be too close to label clearly
- Rather than filled circles on figure 6, perhaps double-code with shapes and color without a fill, so that they can be visible when they overlap
- [x] add the geometric centroid on Fig 5 to show how far the weighted centroid sits
  - Pyung: the CPC map draws the population-weighted center as a white dot and the geometric centroid as a cross.
- [x] Fig 6: overlay a 'packing'/'cracking' label on the district graphics; decide whether to apply it to Figs 7-10
  - Pyung: each district shows its signed ΔC under its number, across all three panels, instead of "packing"/"cracking" words.
- [x] create an output folder for saved maps and figures (not just the gpkg layers), written to disk per result_set
  - Pyung: figures and tables are written to disk as "Figure N <title>.png" and "Table N <title>.csv". They go to a shared data/output folder (Pyung's chosen convention) rather than per result_set; only the gpkg data layers are per result_set.


## Odds and ends

- [x] can remove the `CheckPct` calculation now.
  - Pyung: CheckPct is gone from the code.
- [x] remove fallback to P3_001N & remove older cached file
  - Pyung: the P3_001N fallback is gone. The older-cache reconciliation (needed_p4 / needed_p2) has been removed from load-data.
- [ ] clean up unused data input files
- [x] re-useable area-weigthing functions? F1: up until the fragments, output polygon geometries & area-weighted values; F2: aggregate fragments & join to target geometries
  - Pyung: disaggregate_to_fragments() (F1) and aggregate_to_target() (F2).
- [x] scaling voting data: redistricting hub uses reliable codes. Character 1: G for general election. Characters 4-6: office type, e.g. PRE for president. Character 7: Party. D : democrat, L : libertarian, N : no party, O : other, R: republican
  - Pyung: same work as the "older election / 7th character" item above.


## Edge effects
Make edge effects measurable and visible rather than hidden, to support the claim that ΔC localizes and handles edge effects rather than being immune to them. Empty space (ocean, unpopulated land) is already handled by population weighting. The real exposure is boundary districts where population exists across the line but is not in our data. Only the districts touching the study-area boundary are exposed, unlike neighbor-based measures where every boundary voter is affected.

- [ ] estimate the population center by random sampling of population points
  - block group level first for speed, refine to block later
  - iterate the sampling and average for a stable centroid
- [ ] quantify how much edge each district has (edge exposure), and the total size of the region the reference circle loses across the study-area boundary
- [ ] measure how much the equal-population circle deviates from the actual district, and how much of that deviation is edge-induced for boundary districts
- [ ] map it as a choropleth so edge-affected districts are obvious on the map
- [ ] keep the edge-effect sensitivity test in a separate file, not in the main document



## Nicely done

- bounding box for cartography!
- smart implementation of `have_votes` variable

