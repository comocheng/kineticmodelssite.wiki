## Plan
- [x] Merge kineticmodelssite schema
- [ ] Rewrite molecule search and kinetics search views using models
  - [ ] Query names, Species InChi, then SMILES; NCI resolver after
  - [ ] Convert model data to rmg_object so MIT code can render
  - [ ] Display data in tables
- [ ] Rewrite importing tools with Django database tools
- [ ] Set up admin page
- [ ] Add user functionality from MIT site

## KAQ (Kian's Asked Questions)
* Why does an Isomer have many Species?
  * Ex. butanol, 1-butanol, 2-butanol:
        butanol could be 1-butanol or 2-butanol, so it shares isomers with more specifically labeled species
* Why does a Species have an InChi key?
  * Can be blank