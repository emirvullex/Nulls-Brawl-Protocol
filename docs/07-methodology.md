# Methodology & Tooling

- IDA Pro 9.5 (Hex-Rays, gooMBA), ARM64 ELF analysis
- IDAPython automation (see /ida):
  - `dump_exports_plus.py` — exports + defined symbols (non-import)
  - `bridge_report.py` — depth-2 call graph + strings + JSON literals (max 15K chars)
  - `deep_report.py` — priority-rooted deep walk, line-context strings,
    switch/case extraction, string xref fan-out, global state map (max 25K chars)
- Import/version analysis: .dynsym/.rela.dyn walk, version-node forensics
- Cross-verification protocol: every load-bearing output is read twice
  (pass 1 = discovery + hypothesis list; pass 2 = checklist delta report).
  Confirmed twice in practice (destructor misread; js_request global mismatch).
- Output hygiene: script outputs capped to avoid analysis errors.
