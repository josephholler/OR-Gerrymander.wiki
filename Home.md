Welcome to the OR-Gerrymander wiki!

## Input options & metadata

- [ ] Include statement "“This map was created using data from the Redistricting Data Hub, redistrictingdatahub.org.”
- [ ] metadata / record for states with multiple years / district configurations, e.g. the parameters from the header YAML
- [x] may need to use `blocks`, which would need to be stored in the `private` folder
- [x] redistricting data hub may also provide data disaggregated/interpolated to blocks (they do calculate this later, 
- [ ] Allow older election data to be used; Because redistricting hub is so consistent with variable names and you've implemented a row-wise sum of votes by a list of properties, let's step back from using `G24PRER` and a grep function to just looking for the `R` and `D` codes in the seventh character, or even to switch between "presidential" PRE and "congressional" CON elections. 
- [ ] Allow users to define the minority political party (DEM or REP), and output text after determining the minority party saying what the minority was.
- [ ] replace race_vars with one minority_vars list using exclusively the P4 variables to breakdown by ethnicity and race, such that, e.g. Black Hispanic voting-age people are counted only has Hispanic. Include the `minority` variable calculated earlier, which is the **inclusive** version of a minority definition from the perspective of a single minority group. Include an all-encompassing coalition "minority" variable as well (total - non-hispanic white)
- [ ] allow for alternative district files / configurations
- [ ] because we will want to be able to have 2+ analyses for the same state/year combination, we will need additional information embedded in codes / and folder or subfolder names. I.e. the `result_set` variable needs more information. It is also helpful to save a text file within the result set specifying the data used for the analysis (i.e. a copy of the header data)
- [ ] add Emily as an author of the `Rmd` file

## Defining minority groups

- [ ] it's a very thorny question whether minority groups should be defined by their race/ethnicity *alone* or in combination with other groups. In the middle of the two, two-or-more responses could be divided amongst the races they report. The legal answer to this question is up in the air, buried in the details of court briefs, and more crucial now that multi-race reporting is possible and more common. I can't discern whether any court case has decided how this should be calculated, and it weighs on both the block-voting and compact minority-majority district Gingles preconditions. Some expert witnesses simply calculate multiple versions and present them all as evidence. 
- [ ] regarding minority groups: we could also add a group_label along the lines of "All Minorities" or "coalition" to be calculated as `P4_001N - P4_005N`  (total - not Hispanic, White alone) for the `coalition` minority-majority idea.
- [ ] I think desc-race and desc-hispanic should be one table, relying exclusively on `P4` variables that differentiate race and ethnicity
- [ ] Simultaneously, our `minority` variable is an inclusive one at present. Should we just make an `inclusive` version and an `exclusive` version of each minority variable? People will ultimately want to know the results of both versions of the analysis.
- [ ] also show a total-population basis, not only voting-age population

## Dot density mapping

- [ ] store dot density point layer as a geopackage (data/derived/public/State/... for possible use in other software
- [ ] render district boundaries above dot density layer
- [ ] You can re-use the 'minority' and 'Total' variables already calculated rather than re-calculating them.
- [ ] sometimes a larger dot with more transparency may be more visible 
- [ ] change the racial highlight color; blue and grey are too similar to read

## Visualizing voting data

- [ ] summarize voting by district, just as race has been summarized
- [ ] dot density of voting, just as dot density of minority groups

## Area-weighted estimates of many variables

- [ ] presently, code applies AWR to racial data from census units into districts twice
- [ ] presently, Joe's code kept renaming variables (e.g. Total, awTotal, bgTotal...) throughout the areal reaggegation process, but Pyung's code had maintained the same name throughout (census units -> fragments -> districts). Pyung's approach is probably better.

## CRSs

- [ ] because some states straddle UTM zones or span too many of them, I would simply use CRS `3395` (World Mercator) for constructing minimum bounding circles
- [ ] for Polsby-Popper, geodesic length can be calculated accurately using epsg 4269, either with the cast to mutilinestring as it is, or maybe with st_perimeter_lwgeom()
- [ ] still stuck on selecting ideal projection for `cpc-build`.  after cross-tabulating all the fragments, fragment centroids (c,y) and district centroids (cx, cy) could be converted to a line with something like this in a `mutate` function: 
```
    linegeom = st_sfc(
      st_linestring(matrix(c(x, y, cx, cy), ncol = 2, byrow = TRUE)), 
      crs = 4269
    )
```  
and then geodesic length could be calculated on the *sf* line. I think that'd do the trick.

## Language

- packing could be called "concentration" in all cases, even when it's minor/insignificant
- cracking could be called "dispersion"
- the more judgmental 'packing' and 'cracking' terms could be used when there's clear evidence of gerrymandering
- Cdiff or Delta-C?

## Graphs / Results

- multiple overlapping symbols, at least in my software versions

## Outputs

- Will be helpful to have geopackages of districts, constructed reference shapes with data, and the fragments with area-weighted data
- Map population-weighted center of each district, perhaps as a white dot for each? Some will be too close to label clearly
- Rather than filled circles on figure 6, perhaps double-code with shapes and color without a fill, so that they can be visible when they overlap
- [ ] add the geometric centroid on Fig 5 to show how far the weighted centroid sits
- [ ] Fig 6: overlay a 'packing'/'cracking' label on the district graphics; decide whether to apply it to Figs 7-10

## Odds and ends

- [ ] can remove the `CheckPct` calculation now. 
- [ ] remove fallback to P3_001N & remove older cached file
- [ ] clean up unused data input files
- [ ] re-useable area-weigthing functions? F1: up until the fragments, output polygon geometries & area-weighted values; F2: aggregate fragments & join to target geometries




- [ ] scaling voting data: redistricting hub uses reliable codes. Character 1: G for general election. Characters 4-6: office type, e.g. PRE for president. Character 7: Party. D : democrat, L : libertarian, N : no party, O : other, R: republican

## Nicely done

- [ ] bounding box for cartography!
- [ ] smart implementation of `have_votes` variable