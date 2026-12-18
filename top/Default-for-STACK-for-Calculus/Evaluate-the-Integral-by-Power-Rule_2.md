# Metadata — Default-for-STACK-for-Calculus/Evaluate-the-Integral-by-Power-Rule_2.xml

Running record of every agent (and user) action on this question that
isn't the XML itself: the reasoning, findings, improvement notes, and
reference lookups behind each change. Entries are appended in order,
newest at the bottom. The XML changes themselves are recorded by git —
this file holds the substance and meaning behind them, not the diffs.

## Entry 1 — concierge (2026-12-18T09:43:05)

**Issue:**
- #1

**Reference files fetched:**
- (none)

```text
Reserved as part of issue #1.
```

## Entry 2 — planner · started from (2026-12-18T09:47:57)

**Reference files fetched:**
- (none)

````text
Started from CR-Int-10-basic-2.g, from the open bank (Calculus-Refresher/CR_Int_10/CR-Int-10-basic-2-g.xml, CC BY-SA 4.0).

```json
{
 "id": "library:Calculus-Refresher/CR_Int_10/CR-Int-10-basic-2-g",
 "kind": "library",
 "title": "CR-Int-10-basic-2.g",
 "source": "Calculus-Refresher/CR_Int_10/CR-Int-10-basic-2-g.xml",
 "path": "Calculus-Refresher/CR_Int_10/CR-Int-10-basic-2-g",
 "where": "the open bank (Calculus-Refresher/CR_Int_10/CR-Int-10-basic-2-g.xml, CC BY-SA 4.0)",
 "plan": "GOAL: Integrate exp(ax) for a negative whole number a, keeping the factor 1/a.\nDESCRIPTION: One part. The student integrates e^(ax) with respect to x, a negative, and types an antiderivative with a constant c in one box `ans1`.\nSTRUCTURE: A single part with one input `ans1` and one tree `Result`.\nRANDOMIZATION: The multiple a (`rdm`) is drawn from -3 to -6.\nANSWER TESTS: Node 0 uses the Int test against `ta1`, e^(ax)/a + c, with respect to x; any correct antiderivative with an arbitrary constant scores 1, while a missing constant fails.\nFEEDBACK: Two nodes score 0 with a hint: an answer whose derivative is a e^(ax) (1/a missing); an answer whose derivative is e^x, held in `q` (the multiple dropped). The worked solution notes the derivative of e^(ax) and divides by a.\nKEYWORDS: indefinite integral, integral of exponential, exponential decay, e to the ax, integration by inspection, constant of integration, calculus refresher, first-year university calculus\n\n<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->",
 "community": ""
}
```

(Kept by code: the draft was taken from it.)
````

