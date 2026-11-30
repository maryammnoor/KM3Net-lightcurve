# KM3NeT Event Research project: The KM3-230213A event multi-wavelength archival search

This repository contains Python scripts and Jupyter notebooks for the multiwavelength analysis of astronomical sources located within the region of the KM3NeT high-energy neutrino event.

The project aims to investigate the temporal variability of potential astrophysical counterparts using archival observations across different wavelengths, including radio, optical, and X-ray data.

Light curves are generated and analyzed to identify brightness variations, examine possible flaring activity, and investigate the behavior of sources around the neutrino event.

## Data and Surveys

The analysis incorporates observations from several astronomical surveys and facilities:

| Survey | Wavelength | Description |
|---|---|---|
| ZTF | Optical | Optical light curve analysis and variability measurements |
| CRTS | Optical | Historical optical light curves and variability analysis |
| TESS | Optical | Space-based photometric observations |
| OVRO | Radio | Radio light curve analysis |
| MOJAVE | Radio | Radio observations of compact astrophysical sources |
| VLBA / VLBI | Radio | Radio interferometric observations |
| Swift-XRT | X-ray | X-ray source observations |
| ROSAT | X-ray | Archival X-ray source data |
| Fermi-LAT | Gamma-ray | High-energy gamma-ray observations |
| TUORLA | Optical | Optical monitoring observations |
| KAIT | Optical | Optical survey observations |

## Analysis Methods

The notebooks perform several analysis tasks, depending on the available data:

1. **Data collection:** Retrieve and organize archival observations from astronomical surveys.
2. **Light curve generation:** Plot source brightness or flux as a function of time.
3. **Variability analysis:** Calculate fractional variability (\(F_{\mathrm{var}}\)) to quantify brightness fluctuations.
4. **Outlier filtering:** Apply sigma clipping to identify and exclude extreme measurements for comparison.
5. **Temporal comparison:** Examine source activity relative to the KM3NeT neutrino event.
6. **Multiwavelength investigation:** Compare observational behavior across different wavelength bands.

## Scientific Objective

The primary objective is to investigate whether astronomical sources within the KM3NeT event region exhibit significant variability or flaring activity that could be relevant to identifying potential neutrino counterparts.

This multiwavelength approach helps characterize candidate sources and provides observational information for further studies of possible associations between high-energy neutrinos and astrophysical activity.

**Note:** Temporal or positional coincidence alone does not establish a physical association with the neutrino event.
