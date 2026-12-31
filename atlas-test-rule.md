# Does the companion dim in ATLAS? The rule, written before the data were ordered

**31 December 2026. The rule may not change after the data are seen.**

- **Question:** the dip of TIC 233744552 comes either from the star itself (0.33 %) or from its companion TIC 233744553, 8.1 arcseconds away, which would then have to lose 4.9 % of its light. ATLAS is too rough for the first, so only the second is tested.
- **Order:** ATLAS forced photometry at RA 278.30069, Dec +65.50016 (where the companion stood in 2021), **difference images**, all dates. Difference images hold only what changed, so the steady light of the brighter star next to it drops out.
- **Fixed values:** period 33.52276 days, mid-transit BJD 2459679.6810, length 3.42 hours. Exposures within 1.4 hours of a predicted middle count as "in transit". Nothing is searched.
- **Cleaning:** images with an ATLAS error flag, a sky brighter than the usual quality limit or an error more than 3 times the typical one are left out, without looking at the transit times. Filters c and o are treated separately and then combined. Each is measured against the images of the same orbit phase range outside the transit.
- **Expected loss:** 4.9 % of the companion's light, with its brightness in o and c calculated from ZTF r and i.
- **Errors:** grow until 1,000 other phases of the same period behave like noise.

| Result | Verdict |
|---|---|
| Error above 2.4 % | too weak a test, no verdict |
| At least 2 errors below 4.9 %, and less than 2 errors above zero | the companion does not dim: supports the star |
| At least 3 errors above zero and within 2 errors of 4.9 % | **the companion dims: the candidate belongs to the companion and changes completely** |
| Anything else | undecided |
