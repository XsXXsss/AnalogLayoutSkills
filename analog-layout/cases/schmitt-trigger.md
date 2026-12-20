# Schmitt triggers — cases

## Netlist match despite 36 spacing violations — recorded failure

Eight source devices expanded to eighteen physical instances. Several names suggested dummies, but their terminals reached signal nodes. They had to stay. All eight device groups and four ports matched in LVS. A separate DRC report contained 36 lower-metal spacing violations in two measured gap classes (10 and 26).

Locate the two recurring gaps. Check terminal extensions and wire ends before widening the row. Repeat both checks on the new geometry; the historical result remains a failure.

## Shorter input tree, worse branch — planning only

For the same input and eight gates, one tree reduced total skeleton length by about 43% while the worst branch's squares on one layer increased by 68%. Compare length divided by width along each path, then extract resistance and coupling. Squares are a screening measure.

[Design guide](../circuits/schmitt-trigger.md)
