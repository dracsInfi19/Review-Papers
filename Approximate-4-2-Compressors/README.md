# Approximate 4:2 Compressors

Reviews of approximate 4:2 compressor designs used in the partial-product reduction tree of multipliers. An approximate design simplifies the exact compressor logic to reduce power, area and delay, at the cost of incorrect outputs for some input combinations.

## Exact 4:2 Compressor (baseline)

```
inputs  : X1 X2 X3 X4 CIN        outputs : SUM, CARRY, COUT

X1 + X2 + X3 + X4 + CIN = SUM + 2 * (CARRY + COUT)

SUM   = X1 ^ X2 ^ X3 ^ X4 ^ CIN
COUT  = (X1 ^ X2) ? X3 : X1
CARRY = (X1 ^ X2 ^ X3 ^ X4) ? CIN : X4
```

## Papers Reviewed

| # | Title | Authors | Year | Venue | DOI | Notes |
|---|---|---|---|---|---|---|
| 1 | Design and Analysis of Approximate Compressors for Multiplication | A. Momeni, J. Han, P. Montuschi, F. Lombardi | 2015 | IEEE | [10.1109/TC.2014.2308214](https://doi.org/10.1109/TC.2014.2308214) | [paper_notes/paper1.md](paper_notes/paper1.md) |

Full reference list: [Papers/papers_list.md](Papers/papers_list.md).

## Evaluation Metrics Used

| Metric | Meaning |
|---|---|
| Error rate | Fraction of the 32 input combinations with a wrong output |
| Error distance | Difference between exact and approximate output value |
| Mean / worst-case error | Average and maximum error distance |
| Power, area, delay | Cost saved by the approximation |

## Contents

- `Papers/`: reference list
- `paper_notes/`: notes and figures extracted from the reviewed papers
