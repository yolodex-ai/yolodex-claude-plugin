# Composing a finding

## Two measures across two dimensions

The missing cell has no observation. The zero is a measured value.

```ui
<UI fallback="Illustrative orders and revenue. Online: Monday 8 orders, £240; Tuesday 5, £175. In store: Monday no data; Tuesday 0, £0.">
  <Figure title="Orders by channel" meta={["Illustrative data"]}>
    <Text>Monday accounted for eight of the thirteen online orders.</Text>
    <Heatmap rowLabel="Channel" columnLabel="Weekday" rows={["Online","In store"]} columns={["Monday","Tuesday"]} measures={["Orders","Revenue"]} cells={[
      {row:0,column:0,values:[8,{value:240,label:"£240"}],button:{label:"Explore orders",action:{type:"followUp",text:"Explain Monday's online orders in this example."}}},
      {row:0,column:1,values:[5,{value:175,label:"£175"}]},
      {row:1,column:1,values:[0,{value:0,label:"£0"}]}
    ]} />
  </Figure>
</UI>
```

## Qualitative evidence and the decision it supports

Each observation names its source beside the direction or decision it informs. The two groups overlap.

```ui
<UI version={1} fallback="Illustrative research, not product facts. Setup: four of nine interviewees found setup confusing; test a hands-on first-use demonstration. Delivery: three of the same nine asked about delivery; hold delivery copy until the team confirms timing. Groups overlap; these counts are not audience sizes. Source: fictional interview notes and team feedback.">
  <Figure title="What the evidence changes" meta={["Illustrative research", "9 interviews · groups overlap"]}>
    <Grid columns="2">
      <Card title="Setup feels difficult">
        <Badge>Test a demonstration</Badge>
        <Text>Four interviewees described getting stuck at setup.</Text>
        <Caption>Source: interview notes. A research observation, not a performance result.</Caption>
        <Heading level="4">Creative direction</Heading>
        <Text>Show the first use in sequence, with the confusing step in view.</Text>
      </Card>
      <Card title="Delivery is uncertain">
        <Badge tone="warning">Hold delivery copy</Badge>
        <Text>Three of the same interviewees asked when it would arrive.</Text>
        <Caption>Source: interview notes; the team has not confirmed delivery timing.</Caption>
        <Heading level="4">What is needed</Heading>
        <Text>Confirmed timing before writing a delivery promise.</Text>
      </Card>
    </Grid>
    <Caption>These overlapping counts describe the interviews, not the size of either audience.</Caption>
  </Figure>
</UI>
```
