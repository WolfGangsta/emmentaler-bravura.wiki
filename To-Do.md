# SMuFL-in-LilyPond Roadmap

## Proposed deletions

- [ ] Remove Shape-note `noteheads.s1`... glyphs
- [ ] Remove `scripts.trillelement` and `scripts.augmentum`


## High-priority tasks

- [ ] Create a glyph for `clefChangeCombining`
- [ ] Finalize mapping for Shape-note noteheads
- [ ] Reconcile arpeggio glyphs
- [ ] Figure out what to do about `scripts.pralldown`
- [ ] Get feedback on Vaticana, Mensural, Neomensural, Petrucci, Solesmes, and Kievan categories


## Next Steps

- [ ] Map Emmentaler glyphs to SMuFL codepoints (shouldn't break anything)
- [ ] Give Emmentaler a SMuFL metadata file
- [ ] Make LP recognize when a font is SMuFL and fetch its glyphs accordingly
- [ ] Populate SMuFL metadata file with proper metrics
- [ ] Give LP capability to use SMuFL metrics properly
- [ ] At this point Bravura should be a drop-in replacement for basic notation (fingers crossed); create the infrastructure and commands to do this easily.
- [ ] Create Emmentaler-text font variant
- [ ] Full Bravura/SMuFL support will require further incremental tweaking, SMuFL category by SMuFL category.


## Extra tasks

- [ ] Extra: Create small numeral set
- [ ] Extra: Retire Longa noteheads?
- [ ] Extra: Create set of combining strokes for trills & mordents
- [ ] Extra: Create an Emmentaler glyph for `keyboardPedalPed` (The "Ped" symbol with a dot at the end)
- [ ] Extra: Find out more about `accordion.oldEE`
- [ ] Extra: Improve LilyPond's chant support
- [ ] Extra: update Emmentaler docs to include short descriptors for every glyph (and maybe the SMuFL codepoints/names too!)