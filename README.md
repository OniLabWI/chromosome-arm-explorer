# Chromosome arm explorer

An interactive browser for the 20,085 human protein-coding genes on all 44 chromosome arms
(GRCh38), placed on their cytobands with their subcellular localisation. Pick an arm on the
karyotype, click a band, filter by compartment, and open a gene to reach its UniProt,
Affinage, Harmonizome, Ensembl, Human Protein Atlas and GeneCards pages.

It is a static site: two files, no server, no build step, no account.

## Run it

**On your own computer.** Download this folder and double-click `index.html`. Keep `data.js`
beside it.

**As a website (GitHub Pages).** Put these files at the top level of a GitHub repository, then
in the repository go to Settings → Pages, choose "Deploy from a branch", pick `main` and
`/ (root)`, and save. After a minute the site is live at
`https://<your-user-name>.github.io/<repository-name>/`. A Pages site is public: anyone with
the address can open it.

**As an app with its own window and icon.** Open the website once, then install it:

- Chrome or Edge: click the install icon at the right of the address bar, or the three-dot menu
  → Cast, save and share → Install page as app.
- Safari on a Mac (macOS Sonoma or later): File → Add to Dock.
- iPhone or iPad: Share → Add to Home Screen.

The installed app keeps a copy of itself, so it opens without a connection, and it picks up
changes from the website the next time it is online.

A link can point at an arm or a gene: add `#8q` or `#gene-ENSG00000136997` to the address.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: layout, styles and code. |
| `data.js` | The gene table and cytobands, about 2.3 MB. |
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | Let browsers install the site as an app and open it offline. |
| `build_data.py` | Rebuilds `data.js` from the atlas tables. Only needed when the data changes. |

## What needs the internet

The app itself and all its data work offline. Three things need a connection:

- the links out to UniProt, Affinage, Harmonizome and the other sites;
- the Affinage mechanism summary in the gene card, which is fetched from Affinage's public API
  (`https://affinage.wi.mit.edu/api`) when a gene is opened. If the browser cannot reach it,
  the card says so and the Affinage button still opens the gene page;
- the IBM Plex fonts, loaded from Google Fonts. Without them the page uses system fonts.

## Data

- **Genes**: Ensembl release 116 protein-coding genes on GRCh38, one canonical model per gene.
  A gene belongs to the cytoband that contains its start coordinate.
- **Cytobands**: UCSC hg38 `cytoBand`, stored 1-based inclusive.
- **Localisation**: UniProt reviewed entries (primary channel) and GO Cellular Component
  (secondary), both mapped to 12 compartments. "Agreement" compares the two per gene.
- **UniProt links**: 19,214 genes link straight to a reviewed entry; the rest open a UniProt
  search.
- 13p, 14p, 15p and 22p carry no protein-coding genes; 21p carries one (TPTE). Eighteen
  pseudoautosomal genes appear on both X and Y.

UniProt and Gene Ontology data are distributed under CC BY 4.0, so keep this attribution if
you publish the site. Affinage text is not stored here; it is requested from Affinage when
you open a gene.

## Rebuilding the data

```
python3 build_data.py TABLES_DIR data_uniprot_human_reviewed.tsv cytoBand.txt.gz -o data.js
```

`TABLES_DIR` holds the per-arm `<arm>_localization_table.tsv` files from the Chromosome
Localization Atlas (chromosome 8 is read from the `_v2` tables).
