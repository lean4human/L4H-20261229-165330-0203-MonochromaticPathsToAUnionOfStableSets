# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Monochromatic paths to a union of stable sets

## Original statement

    For each positive integer $k$, does there exist a bound $n$ such that in every finite digraph with arcs colored from $k$ colors one can choose at most $n$ stable sets whose union can be reached from every vertex by a monochromatic directed path?

## Source or original work

    The Garden credits Bill Sands, Norbert W. Sauer and Robert E. Woodrow. Nicolas Bousquet, William Lochet and Stéphan Thomassé distinguish the full conjecture from its bounded stability case. Jean-Philippe Chancelier formalized the two-color theorem in Rocq. The stable set definition and path conventions follow @Mapika in Open Math Agents. Paul Erdős posed the special case for tournaments.

## Definitions and assumptions

    The digraph is finite, with at most one arc per ordered pair. Opposite arcs may coexist. A stable set has no arc between distinct members. Loops are immaterial. Empty sets and unused colors are allowed. A vertex in the union may take a path of length zero. The endpoint and color may depend on the starting vertex.
