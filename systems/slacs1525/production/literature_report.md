# slacs1525 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 92
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 92
- Reviewed primary ER members: 77

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er00`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: 1.000–1.650 arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0070_sample0000`
- Final representative: `run0070_sample0000`

### Final reviewed ER-mode support

- `er00`: N=77, median θ_E=1.336 arcsec, median source circular R50=0.259 arcsec
- `er01`: N=23, median θ_E=1.596 arcsec, median source circular R50=0.238 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 77; bright: 59; faint: 18
- Post-PSF diagnostic valid: 77
- Inner-profile valid: 77
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.336 [1.290, 1.438] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.716 [11.685, 11.780]
- Tangential critical-curve area-equivalent Einstein radius: 1.373 [1.328, 1.455] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.738 [11.709, 11.787]
- Mean kappa inside selected critical curve: 0.994 [0.990, 0.998]
- Effective EPL density slope gamma': 1.569 [1.500, 1.734]
- Effective EPL axis ratio q: 0.648 [0.610, 0.711]
- Effective mass sky PA [deg E of N]: 132.4 [122.2, 137.1]
- Lens-light q at θ_E: 0.641 [0.637, 0.648]
- Mass-light |Delta PA|: 4.1 [1.8, 13.9] deg
- Mass-light Delta East: -0.033 [-0.112, 0.026] arcsec
- Mass-light Delta North: 0.052 [0.021, 0.100] arcsec
- Mass-light |Delta r|: 0.085 [0.043, 0.156] arcsec
- Lens-light circular map R50 / θ_E: 0.922 [0.856, 0.956]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.330 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.379 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.036
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.712; M=515526304228.95 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.739; mean kappa=0.990
- Effective EPL density slope γ': 1.539
- Effective EPL axis ratio q: 0.640
- Effective EPL image PA: 40.6 deg
- Effective EPL sky PA: 130.6 deg E of N
- Lens-light shape at θ_E: q=0.641, image PA=46.0 deg, sky PA=136.0 deg E of N
- Effective EPL mismatch: 0.060; robust soft-L1 cost/pixel=0.003
- Fixed→free EPL centre release: Δmismatch=0.002 (0.025 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 1.150 arcsec; Δθ_E/θ_E=-0.136
- Effective EPL fit annulus: 0.665–1.996 arcsec
- Free-centre EPL diagnostic: q=0.642, γ'=1.540, PA=40.5 deg; |ΔC| from reference/κ peak=0.049/0.072 arcsec
- Fixed/free EPL sensitivity: Δq=0.002, |ΔPA|=0.1 deg, Δγ'=0.001
- Radial mass q (inner / Einstein / outer): 0.651 / 0.639 / 0.721
- Radial mass γ' (inner / Einstein / outer): 1.553 / 1.515 / 2.236
- Radial mass PA twist inner-to-outer (all annular fits): 7.7 deg
- Radial mass PA twist inner-to-outer (fit-valid): 7.7 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.646, PA=39.8 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.081, free-centre drift=0.047 arcsec, fixed-centre m1=0.039, recentered m3/m4=0.030/0.018
- Isodensity PA twist across valid contour span: 0.5 deg over 0.197–2.049 θ_E
- Arc azimuthal coverage near θ_E: 0.847
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.012, 0.047) arcsec; |Delta r|=0.049 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.012, 0.047) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(-0.383, -0.150) arcsec; |Δr|=0.411 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(-0.000, 0.017) arcsec; reference→reconstructed drift=0.024 arcsec
- Source circular-aperture map R50: 0.257 arcsec / 1.906 kpc
- Lens-light circular map R50: 1.228 arcsec / 6.349 kpc; R50/θ_E=0.923

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
