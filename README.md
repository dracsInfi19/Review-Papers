# Review-Papers

Structured notes on research papers reviewed for approximate computing research. Each topic has its own folder with a reference list and per-paper notes.

## Topics

| Topic | Papers reviewed | Folder |
|---|---|---|
| Approximate 4:2 compressors for multipliers | 1 | [`Approximate-4-2-Compressors`](Approximate-4-2-Compressors) |

## Repository Layout

```
Review-Papers/
└── <topic>/
    ├── README.md         Topic overview and paper index
    ├── Papers/           Reference list (title, authors, year, venue, DOI, link)
    └── paper_notes/      One note per paper, with extracted figures
```

## Review Procedure

For each paper the notes record:

| Field | Content |
|---|---|
| Problem | What the paper addresses |
| Existing designs | Prior work it builds on or compares against |
| Proposed design | Architecture and logic equations |
| Truth table | Exact versus approximate outputs |
| Error analysis | Error rate, error distance, mean and worst-case error |
| Area, power, delay | Reported figures and conditions |
| Limitations | What the evaluation does not cover |
| Research gap | Open question the paper leaves |

Review workflow: find, read, note, reproduce, compare, identify limits, identify gap.

## Related

- Profile and other projects: [dracsInfi19](https://github.com/dracsInfi19)
