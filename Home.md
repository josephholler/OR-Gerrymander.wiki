Welcome to the OR-Gerrymander wiki!

- [ ] metadata / record for states with multiple years / district configurations, e.g. the parameters from the header YAML
- [ ] use the P4 variables to breakdown by ethnicity and race
- [ ] allow for alternative district files / configurations
- [ ] `minority-vars` code block: it's a very thorny question whether minority groups should be defined by their race/ethnicity *alone* or in combination with other groups. In the middle of the two, two-or-more responses could be divided amongst the races they report. The legal answer to this question is up in the air, buried in the details of court briefs, and more crucial now that multi-race reporting is possible and more common. I can't discern whether any court case has decided how this should be calculated, and it weighs on both the block-voting and compact minority-majority district Gingles preconditions. Some expert witnesses simply calculate multiple versions and present them all as evidence. 
- [ ] Above removes the need for code block `table1` 
- [ ] Above also removes the need for rowwise |> mutate sum |> ungroup in `bg-vars`   Simultaneously, delete old block group files so that the fall back for total population is unnecessary 
- [ ] regarding minority groups: we could also add a group_label along the lines of "All Minorities" to be calculated as `P4_001N - P4_005N`  (total - not Hispanic, White alone)
- [ ] scaling voting data: redistricting hub uses reliable codes. Character 1: G for general election. Characters 4-6: office type, e.g. PRE for president. Character 7: Party. D : democrat, L : libertarian, N : no party, O : other, R: republican

## Nicely done

- [ ] bounding box for cartography!
- [ ] 