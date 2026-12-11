---
name: present-evidence
description: Use when writing a shareable analysis or report, showing examples of a creative format, hook or angle, or composing a visual comparison in a Yolodex reply, brief or document. Covers galleries of retrieved ads and posts, pictured tables with figures beside each creative, charts, evidence cards and interactive figures.
---

# Present visual evidence

In a Yolodex reply, report, brief or document, choose a display for the question. A single figure can stay in its sentence. Put the finding, its source, period, units and any qualification together.

## Component library

| What the reader needs | Components |
| --- | --- |
| See the creative | `Ad` shows one ad. `AdGallery` shows ads of one family. `AdCollection` groups related ads with notes and can mix own and library ads. `Thumbnails` mixes ads, TikTok posts and Instagram posts. `AdCitation` links one ad inside a layout. |
| Compare numbers | `BarChart` compares items, `LineChart` shows a trend and `PieChart` shows shares of a whole. `Heatmap` crosses two dimensions. Omit unobserved cells and include measured zeros. |
| Read figures beside pictures | `Table` accepts data and columns. For pictured rows, nest `TableRow` and `TableCell` and put the ad or post in its row. |
| Browse images or records | `Image` and `ImageGallery` take supplied or retrieved images. `EntityCard` and `ProductCard` show one record. `ResultList` repeats a card per row. |
| Group evidence | `UI` wraps each block. `Figure` groups a finding with its scope and evidence. Use `Stack`, `Row` or `Grid` to arrange components, `Card` to group an option and `Separator` to divide groups. |
| Label and cite | `Heading`, `Text`, `Caption` and `Badge` label the evidence. `Link` opens a public page. |
| Explore a scenario | `Slider` supplies a numeric input to `Calculation`. `Checkbox`, `Select` and `TextInput` hold temporary values. `Button` opens a URL, copies text or sends a specified follow-up. Follow-ups are disabled on read-only shares. |

Read [component props](references/component-props.md) for exact props, allowed values, actions and limits. For worked examples, read [pictured tables, cards and calculators](references/tables-cards-controls.md) or [heatmaps and qualitative comparisons](references/compositions.md).

## Write a component block

Write a complete `ui` fence among the Markdown paragraphs. Its `fallback` carries the finding, figures, sources and initial control values a reader needs in an export. This example uses illustrative figures.

```ui
<UI version={1} fallback="Illustrative purchases by persona. New parents 42, runners 27, shift workers 11." data={[{id:"personas",rows:[{persona:"New parents",purchases:42},{persona:"Runners",purchases:27},{persona:"Shift workers",purchases:11}]}]}>
  <BarChart data="personas" labelKey="persona" valueKey="purchases" title="Purchases by persona (illustrative)" />
</UI>
```

Use the listed tags and literal props. The renderer accepts nested components and text children. It has no JavaScript execution or custom styling. Name data collections on the root and reference them by name inside it. Charts need a label and a numeric value in every row. Copy figures exactly. Use a string child for literal angle brackets or braces, as in `<Text>{"A < B"}</Text>`. Supply a public HTTPS URL and alt text for an image, omitting an unknown src.

## Show retrieved evidence

- Retrieve examples of the requested format, hook or angle from the workspace, its competitors or the wider ad library. Say what each example illustrates. Generate images only when asked to make new creative.
- On its own line, ![The openings](own-ad:<id>,<id>) shows a gallery. Use each read’s actual ids and family, including library ads, TikTok posts, Instagram posts and YouTube ads. Put the gallery above a Markdown list or table of those creatives. Cite a single observation with [The opening shot](own-ad:<id>). In a production brief, put the retrieved reference beside the shot or copy direction.
- For a requested performance table, paste the returned `perfTableHint` verbatim on its own lines. Keep SQL chart and ads-table fences intact. For a pictured comparison without a returned block, put an `Ad` or compact `Thumbnails` beside its figures in each row. Keep review, attachment and brief citations in the surrounding Markdown.
- When someone asks to see evidence in an external conversation, open the matching view where available. `show_own_ads` and `show_competitor_ads` retrieve and show creatives. `show_query_results` displays a table or chart. Use ordinary reads for research. Include figures and returned source links in the external reply. Saved Yolodex content supports the component library even when written through a connector.

## Save the work

Use the artefact’s editor to save the complete Markdown, galleries and component blocks. Keep template headings, required instructions and holds visible in text and fallbacks. Use decisions the team made for statuses. A follow-up continues the conversation about the artefact. Changes persist when the edit succeeds. Preserve existing blocks and fallbacks when editing another passage.

Use `create_document` for an authored checklist or plan. Import supplied material with `upload_document` where available, or through Documents in Yolodex. Offer to save substantial inline analysis when the team will use it again.

## Write a report

When the Reports page has already started the report, open the supplied report ID with get_report. If it supplies a template ID, read its writing instructions with fetch_documents (fullContent: true). Continue in that report.

For a new report, use the template the team picked. When choosing one, use list_report_templates and match its “when to use it” guidance to the request. Read the selected document and its writing instructions with fetch_documents (fullContent: true). In Yolodex chat, give create_report the template ID and omit sectionIds. If the workspace has templates and the request calls for a different format, give templateOverride the reason. The current request and applicable workspace memories take precedence. In a connector that cannot start a report, direct the person to Reports in Yolodex.

Use list_reports to find relevant earlier analysis and get_report to read it. Cite the prior report where you build on it. Gather the evidence, then fill the report’s sections in order with the returned version. Keep fixed template text and remove sections the request doesn’t need. Finish the summary and link the saved report beside the finding in the reply.
