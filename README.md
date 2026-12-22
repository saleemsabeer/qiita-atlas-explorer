# Qiita Atlas explorer

[![The Qiita Atlas explorer colored by body site: thousands of microbiome papers on a tilted map, with gut, oral, respiratory and skin papers in separate regions](og-image.png)](https://qiita-atlas-explorer-three.vercel.app)

An interactive 3D presentation of the Qiita Atlas: 7,236 full-text human microbiome papers published from 2010 to 2026, arranged by the similarity of their language and labeled by body site and MONDO disease (release 2026-09-01).

**[Open the live atlas](https://qiita-atlas-explorer-three.vercel.app)** · [Original 2D atlas](https://github.com/saleemsabeer/qiita-atlas)

## What you can do

- Stain the map by body site, MONDO disease (at any depth), disease class or topic, and click a legend entry to isolate it.
- Watch the 90-second flyover, or step through the guided tour.
- Narrow the publication years, switch between a flat map and a globe, and turn on relief, where height shows local paper density.
- Hover any point for its title, and click it to open the paper on PubMed.
- Share a link to the exact view you're looking at.
- Open the pilot microbe-disease layer to see which taxa are enriched or depleted in which diseases, each traced to the papers that support it.

## Keeping the data honest

- **The layout is the published one.** It's the atlas's 2D map, filmed by a moving camera. The third dimension, the relief and the globe are presentation only, and the page says so.
- **The data is checked.** The embedded records were verified byte for byte against the published atlas when the page was built. See [DATA_PROVENANCE.md](DATA_PROVENANCE.md).
- **LLM output is treated as untrusted.** The association layer comes from two independent extraction passes over 150 abstracts, and only claims that both passes found were kept: 101 of 149, a 32% disagreement rate that is published as the layer's error statement. After 10 out-of-scope claims were set aside, 91 associations remain, covering 21 diseases and 70 taxa. See [EXTRACTION.md](EXTRACTION.md) and [SCHEMA.md](SCHEMA.md).

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: markup, styles and the Three.js scene |
| `atlas-data.js` | The atlas data as plain JSON: 7,236 papers and 1,104 MONDO nodes |
| `associations.js` | The pilot microbe-disease layer, written by the validator |
| `pilot/associations.csv` | The 91 agreed associations as a table |
| `tools/validate_associations.py` | Checks an association table against the atlas data and writes `associations.js` |
| `SCHEMA.md` | The format for association data |
| `EXTRACTION.md` | The double-pass extraction protocol |
| `DATA_PROVENANCE.md` | What was reused from the published atlas and what was added |
| `EMBED.md` | How to put the atlas on another site |
| `og-image.png` | The image above, also used for link previews |

## Run it

Static files, no build step. Open `index.html` in a browser; fonts and Three.js load from CDNs.

- **Vercel:** import this repo with no build step and output directory `.`.
- **GitHub Pages:** Settings, Pages, deploy from branch `main`, root.
- **Another site:** see [EMBED.md](EMBED.md).

## Credits

Built by Saleem Sabeer with Claude during a research internship with UC San Diego's Knight Lab (MMC2 project). Data from the Qiita Atlas project (S. DeGregori and S. Sabeer). MIT License.
