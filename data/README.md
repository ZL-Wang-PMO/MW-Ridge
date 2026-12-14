# Input data

The third-party catalogues used in this analysis are not distributed with the repository. The original data sources are listed below.

Place the prepared input files in this directory.

## Stellar catalogues

| File | Data source |
| --- | --- |
| `RGB.csv` | [Ou et al. (2024), MNRAS, 528, 693–710](https://academic.oup.com/mnras/article/528/1/693/7513209) |
| `MG.fits` | [Li et al. (2023), ApJS, 266, 4](https://cdsarc.cds.unistra.fr/viz-bin/cat/J/ApJS/266/4); [Qiu et al. (2023), RAA, 23, 055008](https://nadc.china-vo.org/res/r101196/) |
| `GASS_TriAnd_MonN_Stellar_Samples.csv` | Anticentre stellar samples compiled from the references below |
| `AC2neg_main_group.csv` | AC2 track from [Bernet et al. (2024), A&A, 686, A92](https://github.com/marcelbernet/datadriven_dynamics) |
| `gaia.png` | Optional Gaia all-sky image in Galactic coordinates for Fig. 2 |

## Anticentre samples

**Northern Monoceros Ring**

- [Ramos et al. (2021)](https://cdsarc.cds.unistra.fr/viz-bin/cat/J/A+A/646/A99)

**Galactic Anticentre Stellar Structure (GASS)**

- [Ding et al. (2025)](https://arxiv.org/abs/2509.07744)

**Triangulum–Andromeda (TriAnd)**

- [Sheffield et al. (2014)](https://cdsarc.cds.unistra.fr/viz-bin/cat/J/ApJ/793/62)
- [Bergemann et al. (2018)](https://www.nature.com/articles/nature25490)
- [Abuchaim et al. (2023)](https://cdsarc.cds.unistra.fr/viz-bin/cat/J/ApJ/949/48)

## Ancillary data

- [Gaia DR3](https://gea.esac.esa.int/archive/)
- [APOGEE DR17](https://www.sdss.org/dr17/)
- [LAMOST DR12](https://www.lamost.org/dr12/v1.0/)
- [DESI DR1](https://data.desi.lbl.gov/public/dr1/)
- [StarHorse](https://cdsarc.cds.unistra.fr/viz-bin/cat/I/354)
- [Bailer-Jones distances](https://cdsarc.cds.unistra.fr/viz-bin/cat/I/352)

## Rotation curve and enclosed-mass measurements

Literature measurements used in the halo analysis are included in `03_rotation_curve_and_halo.ipynb`, with references to Ou et al. (2024), Jiao et al. (2023) and [Hunt & Vasiliev (2025)](https://github.com/JASHunt/NARev_Gaia_Dynamics_Review).

## Input catalogue preparation

The filenames above refer to the prepared analysis inputs. Exact reproduction requires the catalogue versions, cross-matches and coordinate transformations used in the manuscript. The catalogue preparation scripts are not included in this repository.

The GMM notebooks update the sample flags in `RGB.csv` and `MG.fits`. Use writable copies and preserve the original catalogue row order.

## Gaia DR3 source IDs

Both `RGB.csv` and HDU 1 of `MG.fits` must contain Gaia DR3 source IDs. The preferred column name is `gaia_dr3_source_id`. The following aliases are also accepted (case-insensitive):

- `gaia_source_id`
- `source_id`
- `GaiaDR3`
- `GaiaDR3_source_id`
- `gaia_dr3_id`
- `gaia_id`

Source IDs must be stored as integers or decimal strings. Floating-point identifiers are not accepted. Gaia DR2 identifiers must be cross-matched to DR3 before use.

All third-party data remain subject to their original licensing and attribution terms.
