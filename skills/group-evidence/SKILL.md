---
name: group-evidence
description: Use when the team asks to cluster reviews, ads or other source material, find recurring themes, or check how many records share a problem, motivation or audience.
---

# Grouping evidence

Start with the question the grouping will answer. Identify the sources, brands, products and dates in scope and what one count represents. Keep counts of reviews, survey responses and ads separate.

## Use the published labels

Yolodex groups recurring signals from analysed reviews and ads by brand and dimension. For a saved strategy with an own brand, read its product scope and ranked labels with `get_evidence_map`. For a competitor-only study or a different population, inspect the available relations with `get_sql_schema`. Keep each label's brand, dimension and exact value together. Compare labels across brands by reading what their members describe.

Use `get_label_evidence` for the records behind selected strategy labels. Its named groups can overlap. If the tool returns a receipt, follow its instructions for reading the full result. To count a different population or find co-occurrences, use `profile_records` with a query for the full population, a distinct record identity, and the dimensions to count. Partition brand-local labels by brand. Include records with missing values in the denominator and give their count. Use record IDs to check the original text or creatives. If labels are sparse or the analysis is still running, say which material is available.

## Make a grouping for the team's question

If the published labels miss the distinction the team needs, read the original records, including unlabelled examples. For example, a team investigating setup friction may need to distinguish missing instructions from a failed sign-in. State the inclusion rule for each group and whether a record can belong to several. Keep one assignment per distinct record and group, with its source ID and the words or creative detail that justify it. Keep ambiguous and unmatched records visible.

Check examples near the boundary of each group. Split or combine groups when their members point to different or shared actions, then reapply the revised rules across the records examined. Report each group's count against that examined population, its meaning, and a traceable example. For a sample, explain how you chose it and limit frequency claims to that sample. Identify these as groupings for this analysis. Published labels update through source analysis.
