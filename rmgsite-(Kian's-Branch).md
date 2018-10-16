## Plan
- [x] Merge kineticmodelssite schema
- [ ] Rewrite molecule search and kinetics search views using models
  - [ ] Query names, Species InChi, then SMILES; NCI resolver after
  - [ ] Convert model data to rmg_object so MIT code can render
  - [ ] Display data in tables
- [ ] Rewrite importing tools with Django database tools
- [ ] Set up admin page
- [ ] Add user functionality from MIT site

## Questions
* Why does an Isomer have many Species?
* Why does a Species have an InChi key?