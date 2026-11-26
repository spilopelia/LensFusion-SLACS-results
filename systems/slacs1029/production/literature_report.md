# slacs1029 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 72
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 72
- Reviewed primary ER members: 64

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er00`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: 0.700–1.200 arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0091_sample0000`
- Final representative: `run0009_sample0000`

### Final reviewed ER-mode support

- `er00`: N=64, median θ_E=0.928 arcsec, median source circular R50=0.235 arcsec
- `er01`: N=36, median θ_E=1.787 arcsec, median source circular R50=0.391 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `single_phenotype`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 64; bright: 64; faint: 0
- Post-PSF diagnostic valid: 64
- Inner-profile valid: 64
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 0.928 [0.900, 0.962] arcsec
- Circularized Einstein mass: log10(M/Msun)=10.727 [10.700, 10.758]
- Tangential critical-curve area-equivalent Einstein radius: 0.963 [0.929, 1.000] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=10.756 [10.725, 10.793]
- Mean kappa inside selected critical curve: 0.995 [0.987, 1.004]
- Effective EPL density slope gamma': 1.558 [1.517, 1.648]
- Effective EPL axis ratio q: 0.587 [0.540, 0.631]
- Effective mass sky PA [deg E of N]: 132.1 [130.0, 134.5]
- Lens-light q at θ_E: 0.476 [0.472, 0.480]
- Mass-light |Delta PA|: 4.4 [2.4, 6.6] deg
- Mass-light Delta East: -0.065 [-0.112, -0.035] arcsec
- Mass-light Delta North: 0.089 [0.062, 0.127] arcsec
- Mass-light |Delta r|: 0.124 [0.075, 0.172] arcsec
- Lens-light circular map R50 / θ_E: 1.075 [1.031, 1.103]

## Representative sample diagnostics

- Einstein radius from mean convergence: 0.925 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 0.956 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.033
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=10.724; M=52997580507.88 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=10.748; mean kappa=0.990
- Effective EPL density slope γ': 1.493
- Effective EPL axis ratio q: 0.631
- Effective EPL image PA: 43.8 deg
- Effective EPL sky PA: 133.8 deg E of N
- Lens-light shape at θ_E: q=0.477, image PA=37.9 deg, sky PA=127.9 deg E of N
- Effective EPL mismatch: 0.061; robust soft-L1 cost/pixel=0.003
- Fixed→free EPL centre release: Δmismatch=0.014 (0.228 fractional); Δrobust-cost=0.001
- Einstein radius implied by free EPL normalization: 0.858 arcsec; Δθ_E/θ_E=-0.072
- Effective EPL fit annulus: 0.463–1.388 arcsec
- Free-centre EPL diagnostic: q=0.635, γ'=1.493, PA=43.1 deg; |ΔC| from reference/κ peak=0.122/0.018 arcsec
- Fixed/free EPL sensitivity: Δq=0.004, |ΔPA|=0.6 deg, Δγ'=0.000
- Radial mass q (inner / Einstein / outer): 0.643 / 0.635 / 0.643
- Radial mass γ' (inner / Einstein / outer): 1.578 / 1.509 / 1.665
- Radial mass PA twist inner-to-outer (all annular fits): 1.9 deg
- Radial mass PA twist inner-to-outer (fit-valid): 1.9 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.623, PA=41.9 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.075, free-centre drift=0.036 arcsec, fixed-centre m1=0.048, recentered m3/m4=0.008/0.019
- Isodensity PA twist across valid contour span: 0.5 deg over 0.200–2.207 θ_E
- Arc azimuthal coverage near θ_E: 0.500
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.075, 0.096) arcsec; |Delta r|=0.122 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.075, 0.096) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.185, -0.271) arcsec; |Δr|=0.328 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.013, 0.018) arcsec; reference→reconstructed drift=0.026 arcsec
- Source circular-aperture map R50: 0.215 arcsec / 1.496 kpc
- Lens-light circular map R50: 0.994 arcsec / 1.960 kpc; R50/θ_E=1.075

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
