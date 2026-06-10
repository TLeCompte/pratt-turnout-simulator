# Pratt turnout simulator

In an effort to [resolve a twitter debate](https://x.com/ASDem/status/2064065143609405797?s=20), I asked Claude Fable to build this.

Interactive what-if model for the June 2026 Los Angeles mayoral primary: adjust
turnout by race and gender among the city's 1.39M November-2024 voters and see
the effect on Spencer Pratt's vote share.

Built from LA County precinct-level Statements of Votes Cast (June 2026 primary,
November 2024 general), ACS citizen voting-age population allocated to precincts,
and simplex-constrained ecological regression. Estimates are ecological, not
individual-level; see caveats in the page footer.
