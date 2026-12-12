---
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
---

# Ballot Count Reports

Ballot count reports contain ballot and ballot sheet counts, not contest results.

If there are multi-sheet ballots in the election, the sheet counts (e.g., "Sheet 1", "Sheet 2") can be added to the report by grouping it by sheet. The total ballot count is always defined as the first sheet count.

If there are manual results, the manual ballot count is always displayed separately from the scanned ballot count, and the total of the two is also displayed.

When grouping is applied in a ballot count report, each group corresponds to a row in the table. In the following example, the ballot counts are grouped by both precinct and voting method:

<figure><img src="../../.gitbook/assets/vxadmin-ballot-count-report-by-precinct-and-voting-method.review.png" alt="Printed ballot count report with one row per precinct and voting method and a sum total" width="375"><figcaption><p>Ballot count report</p></figcaption></figure>

The following metadata columns may appear in a ballot count report table in order to specify groupings:

<table><thead><tr><th width="177">Header</th><th>Values</th></tr></thead><tbody><tr><td>Precinct</td><td>The name of the precinct</td></tr><tr><td>Ballot Style</td><td>The internal identifier of the ballot style</td></tr><tr><td>Party</td><td>The short name of the party, e.g., "Democrat". Included by default if the ballot style is included, in a primary</td></tr><tr><td>Voting Method</td><td>"Precinct", "Absentee", or "Provisional"</td></tr><tr><td>Polling Place</td><td>The name of the polling place, or "Manual Tallies" for manually entered data</td></tr><tr><td>Scanner ID</td><td>The serial number of the scanner. Included by default if the batch is included</td></tr><tr><td>Batch</td><td>The label for the batch, or "Manual Tallies" for manually entered data</td></tr><tr><td>Reporting Status</td><td>"Counted" or "Not Counted". Only available if <code>countCentralScanBallotsOnlyAfterAdjudication</code> is enabled</td></tr></tbody></table>

Filters apply to the entire report. Simple filters are shown in the title, while complex filters are listed in a box below the title.

<figure><img src="../../.gitbook/assets/vxadmin-ballot-count-report-custom-filter.review.png" alt="Printed custom filter ballot count report with the absentee and West Lincoln filter listed in a box below the title" width="375"><figcaption><p>Ballot count report with a complex filter</p></figcaption></figure>
