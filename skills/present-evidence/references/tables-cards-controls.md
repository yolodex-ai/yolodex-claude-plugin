# Pictured tables, cards and calculators

The records and figures below are illustrative. Use retrieved ids and figures when applying these examples.

## Pictured table

For a table containing pictures, omit data and columns. Give every TableRow the same 1–12 TableCells. Every cell of the first row uses header="column". A later first cell may use header="row". Cells can contain plain text or nested components.

```ui
<UI version={1} fallback="Illustrative ad and post comparison. Kitchen demo had 1,200 impressions, morning routine had 850.">
  <Table caption="Illustrative ad and post comparison">
    <TableRow><TableCell header="column">Creative</TableCell><TableCell header="column">Impressions</TableCell></TableRow>
    <TableRow><TableCell><Ad family="own" adId="aabbcc112233" size="compact" /></TableCell><TableCell>1,200</TableCell></TableRow>
    <TableRow><TableCell><Thumbnails size="compact" items={[{entity:"tiktok-post",id:"bbaacc112233",title:"Morning routine"}]} /></TableCell><TableCell>850</TableCell></TableRow>
  </Table>
</UI>
```

## Cards from rows

ResultList repeats a card for each row. EntityCard and ProductCard can read title, description, image, alt, releaseDate, status, price and url from the row.

```ui
<UI version={1} fallback="Creator demo: moderate effort, shows the product in use. Product still: low effort, makes the offer easy to scan." data={[{id:"options",rows:[{title:"Creator demo",description:"Shows the product in use.",status:"Moderate effort"},{title:"Product still",description:"Makes the offer easy to scan.",status:"Low effort"}]}]}>
  <ResultList data="options" />
</UI>
```

## Budget calculator

Controls are for temporary exploration. A Slider needs a unique id and an initial value between min and max, on a whole step from min. Calculation names the sliders in inputs. Choose sum, product, difference or quotient with the operands in order. Select, Checkbox and TextInput hold local values only. A Button opens a public URL, copies text or sends a literal follow-up when clicked. All control references resolve in the same UI root. A heatmap cell may have detail and an explicit button. Selecting a cell just inspects it.

```ui
<UI version={1} fallback="An illustrative budget of £50 per day for 30 days totals £1,500.">
  <Stack gap="small">
    <Slider id="daily" label="Daily budget (£)" min={0} max={500} step={10} initial={50} />
    <Slider id="days" label="Days" min={1} max={90} step={1} initial={30} />
    <Calculation label="Total (£)" operation="product" inputs={["daily","days"]} />
    <Button label="Explain" action={{type:"followUp",text:"Explain this budget calculation."}} />
  </Stack>
</UI>
```
