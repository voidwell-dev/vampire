# Blood process reader

The four files in `procs/` and `fmt.blood` are unmodified copies from [Anomaly's bpm at v0.0.19](https://github.com/anomalyco/blood/tree/v0.0.19/apps/bpm) (commit `2d107f137191b2c89b36998034017627a48fbf34`). They are covered by the accompanying MIT license.

Blood ships these modules inside an executable package. Depending on that package directly makes `blood check` reject its separate entry point. This local manifest exposes just the process reader and formatters. It lists the same native symbols as upstream.
