# eBird Taxonomy v2026

Clements, J. F., P. C. Rasmussen, T. S. Schulenberg, M. J. Iliff, J. A.
Gerbracht, D. Lepage, A. Spencer, S. M. Billerman, B. L. Sullivan, M.
Smith, and C. L. Wood. 2026. The eBird/Clements checklist of Birds of
the World: v2026.

## Usage

``` r
tax
```

## Format

\## \`tax\` A data frame with 18,631 rows and 15 columns:

- sciName:

  Scientific name

- comName:

  Common name

- speciesCode:

  Species code

- category:

  Taxon category

- taxonOrder:

  Taxonomic order

- bandingCodes:

  Banding lookup codes

- comNameCodes:

  Common name lookup codes

- sciNameCodes:

  Scientific name lookup codes

- order:

  Order scientific name

- familyCode:

  Family code

- familyComName:

  Family common name

- familySciName:

  Family scientific name

- reportAs:

  Report as taxon

- extinct:

  Extinct

- extinctYear:

  Extinction year

The taxonomy version is stored in the `"version"` attribute (e.g.
`attr(tax, "version")`), and can be compared with the latest version
available from
[`ebirdtaxonomyversion`](https://docs.ropensci.org/rebird/reference/ebirdtaxonomyversion.md).

## Source

<https://www.birds.cornell.edu/clementschecklist/download/>
