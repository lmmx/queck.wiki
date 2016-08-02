The ideal way to store notes would be:

- __selecting text nodes__ ('chunks') going through a PDF/website/etc
  - drag select or 2-finger box select, using OCR if needed)
    - if OCR, store image as metadata to text (backwards but valid)
  - also possible to add voice(-to-text) notes
    - [x] discard audio <sup>`config `</sup>

- __formatter__ for bold/italic/link (within node)
  - easy, simple, unintrusive, fast (& optional)
  - no underline/highlight as unclear semantic meaning and no markdown support
    - `Q` how to prioritise text then? <sup>`TODO:consider`</sup>
      - `A` through annotation and structure
  - link entry via Google auto search box like in Google Docs
    - hotkey `w [tab]` (desktop) or hotword `wiki` (mobile, backspace to undo the feature) to search wikipedia links
      - potential entry point for wikidata linked semantics

- __templated structures__
  - tags such as `TODO` or `PROPOSAL`: user specifies in a glossary <sup>`config`</sup>
    - can treat nodes (and subnodes) in different ways in markdown processor following rules in glossary
  - Q&A structures (node and subnode, potentially multiple A nodes
  - 'therefore' (∴), 'because' (∵), but (ϟ) semantic symbols (etc) available as visual shorthand somehow
    - user defined set of... buttons?
    - allow text to be more tightly structured, as semantically linked nodes
      - may clarify:
        - ability to rearrange grammar
        - underlying structure of argument
          - see also: [permut.co](https://github.com/lmmx/copermut/wiki) :: [[Pascal's order]] ([proposed](https://github.com/lmmx/copermut/wiki/Meta%3A-Proposed-Wiki-pages/)) <sup>`TODO:upload`</sup>

- `PROPOSAL` - ability to pull in data from other queck [markdown Wiki] notebooks <sup>`TODO:rename`</sup>
  - linked Wiki concept, pull in [textual but linked] content from a storage position/another context

- __citation assistance and structuring__
  - hotword, `see:`
    - not necessarily removed from text in markdown processor but could be <sup>`config`</sup>
  - web-connected, could voluntarily track pages visited
    - privacy concern: but personally I would use this
    - could log any case of 'DOI' on page
      - __NB__ Wiley 'trap DOIs' (!)
  - CITO ontology defines reasons for citation
    - could infer OR user interface OR _happy medium_
      - note: 'medium' pun, as in 'interpreter of inscrutable signs' in the text

- __drag and drop functionality__
  - drop the node (text/image box) onto hovering queck bubble (Android, as on Messenger/Flynx/Android N(?)
    - for voice entry, tap bubble (& hold for _The Sims_-esque entry mode select)
      - as seen in [Material design] OmniNotes new note entry button
  - one bubble (?) <sup>`TODO:verify`</sup>
    - could hold on top of bubble to change context of drop, e.g. to new/alt Wiki notebook <sup>`TODO:rename`</sup>
  - tap the bubble(s) to arrange/refine/annotate
    - first opportunity to specify non-default node type

### NB:
- node identity changeable at any point