# Starting a sprint

Read the previous sprint’s rule to identify stable filters such as product and changing ones such as batch. Check this brand’s field names and exact values with list_parsed_name_fields and list_parsed_name_values, including displayOnly fields. If a plausible tag differs in case or formatting, show the actual choices. When requested, verify the cohort’s total with run_sql over the exact selection. A truncated search result is not a total.

Confirm the exact rule with the user before calling start_sprint. Offer date-only when the brand has no parsed fields or the user prefers launch dates. Set a comparison override only when the user asks to compare against another cohort. Otherwise the delta uses the preceding sprint’s own rule.
