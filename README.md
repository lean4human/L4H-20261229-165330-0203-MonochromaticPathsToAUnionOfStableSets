# Monochromatic paths to a union of stable sets

## Original statement

For each positive integer $k$, does there exist a bound $n$ such that in every finite digraph with arcs colored from $k$ colors one can choose at most $n$ stable sets whose union can be reached from every vertex by a monochromatic directed path?

## Source or original work

The Garden credits Bill Sands, Norbert W. Sauer and Robert E. Woodrow. Nicolas Bousquet, William Lochet and Stéphan Thomassé distinguish the full conjecture from its bounded stability case. Jean-Philippe Chancelier formalized the two-color theorem in Rocq. The stable set definition and path conventions follow @Mapika in Open Math Agents. Paul Erdős posed the special case for tournaments.

## Definitions and assumptions

The digraph is finite, with at most one arc per ordered pair. Opposite arcs may coexist. A stable set has no arc between distinct members. Loops are immaterial. Empty sets and unused colors are allowed. A vertex in the union may take a path of length zero. The endpoint and color may depend on the starting vertex.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Monochromatic reachability in arc-colored digraphs

https://www.openproblemgarden.org/op/monochromatoc_reachability_in_arc_colored_digraphs

Paper 6b281c4d0f0e58b0f4064343 / 11 / root

SHA-256: ef28629def51a47fcdcd41845ee197f826366e9acf8b8e60c361e8bb5022ac79

Open Problem Garden 60028, Conjecture

Conjecture For every $ k $, there exists an integer $ f(k) $ such that if $ D $ is a digraph whose arcs are colored with $ k $ colors, then $ D $ has a $ S $ set which is the union of $ f(k) $ stables sets so that every vertex has a monochromatic path to some vertex in $ S $.
