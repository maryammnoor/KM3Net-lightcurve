# KM3NeT Event Research project: The KM3-230213A event multi-wavelength archival search

This repository contains Python scripts and Jupyter notebooks for the multiwavelength analysis of astronomical sources located within the region of the KM3NeT high-energy neutrino event.

The project aims to investigate the temporal variability of potential astrophysical counterparts using archival observations across different wavelengths, including radio, optical, and X-ray data.

Light curves are generated and analyzed to identify brightness variations, examine possible flaring activity, and investigate the behavior of sources around the neutrino event.

##

**KM3NeT event coordinates:** RA=94.3° Dec=-7.8° (J2000)

**Event detection time:**  MJD = 59988.0533299

**Containment radius used in this analysis:** 3 Degrees (99%)

Nature article: https://www.nature.com/articles/s41586-024-08543-1.pdf

##

## Data and Surveys

Observations from several astronomical surveys and facilities incorporated in this analysis:

| Survey | Wavelength |
|---|---|
| ZTF | Optical |
| CRTS | Optical |
| TESS | Optical |
| TUORLA | Optical |
| KAIT | Optical |
| AZT8 | Optical |
| OVRO | Radio |
| MOJAVE | Radio |
| VLBA / VLBI | Radio |
| Swift-XRT | X-ray |
| ROSAT | X-ray |
| Fermi-LAT | Gamma-ray |

## Main Analysis Methods

The notebooks perform several analysis tasks, depending on the available data:

1. **Data collection:** Retrieve and organize archival observations from astronomical surveys/catalogues.
2. **Light curve generation:** Plot source brightness or flux as a function of time.
3. **Variability analysis:** Calculate fractional variability (\(F_{\mathrm{var}}\)) to quantify brightness fluctuations.
4. **Outlier filtering:** Apply sigma clipping to identify and exclude extreme measurements for comparison.
5. **Temporal comparison:** Examine source activity relative to the KM3NeT neutrino event.
6. **Multiwavelength investigation:** Compare observational behavior across different wavelength bands.

## Scientific Objective

The primary objective is to investigate whether astronomical sources within the KM3NeT event region exhibit significant variability or flaring activity that could be relevant to identifying potential neutrino counterparts.

This multiwavelength approach helps characterize candidate sources and provides observational information for further studies of possible associations between high-energy neutrinos and astrophysical activity.
