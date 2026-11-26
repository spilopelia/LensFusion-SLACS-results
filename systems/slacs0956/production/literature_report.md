# slacs0956 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 96
- Legacy automatic accepted: 84
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 84
- Reviewed primary ER members: 81

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: 1.250–1.450 arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0035_sample0000`
- Final representative: `run0053_sample0000`

### Final reviewed ER-mode support

- `er00`: N=15, median θ_E=1.304 arcsec, median source circular R50=0.582 arcsec
- `er01`: N=81, median θ_E=1.323 arcsec, median source circular R50=0.550 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `single_phenotype`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 81; bright: 81; faint: 0
- Post-PSF diagnostic valid: 81
- Inner-profile valid: 81
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.323 [1.311, 1.331] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.579 [11.571, 11.584]
- Tangential critical-curve area-equivalent Einstein radius: 1.377 [1.358, 1.396] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.609 [11.598, 11.621]
- Mean kappa inside selected critical curve: 0.989 [0.984, 0.997]
- Effective EPL density slope gamma': 1.487 [1.446, 1.546]
- Effective EPL axis ratio q: 0.644 [0.597, 0.693]
- Effective mass sky PA [deg E of N]: 140.7 [137.5, 144.5]
- Lens-light q at θ_E: 0.809 [0.808, 0.809]
- Mass-light |Delta PA|: 12.1 [8.4, 15.3] deg
- Mass-light Delta East: -0.072 [-0.115, -0.031] arcsec
- Mass-light Delta North: 0.097 [0.050, 0.157] arcsec
- Mass-light |Delta r|: 0.134 [0.077, 0.191] arcsec
- Lens-light circular map R50 / θ_E: 0.954 [0.947, 0.967]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.322 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.387 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.049
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.579; M=379037077009.76 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.614; mean kappa=0.985
- Effective EPL density slope γ': 1.409
- Effective EPL axis ratio q: 0.616
- Effective EPL image PA: 51.7 deg
- Effective EPL sky PA: 141.7 deg E of N
- Lens-light shape at θ_E: q=0.809, image PA=62.8 deg, sky PA=152.8 deg E of N
- Effective EPL mismatch: 0.192; robust soft-L1 cost/pixel=0.015
- Fixed→free EPL centre release: Δmismatch=0.002 (0.010 fractional); Δrobust-cost=0.001
- Einstein radius implied by free EPL normalization: 0.925 arcsec; Δθ_E/θ_E=-0.300
- Effective EPL fit annulus: 0.661–1.983 arcsec
- Free-centre EPL diagnostic: q=0.608, γ'=1.418, PA=53.5 deg; |ΔC| from reference/κ peak=0.149/0.072 arcsec
- Fixed/free EPL sensitivity: Δq=-0.008, |ΔPA|=1.8 deg, Δγ'=0.009
- Radial mass q (inner / Einstein / outer): 0.275 / 0.689 / 0.649
- Radial mass γ' (inner / Einstein / outer): 1.355 / 1.563 / 1.549
- Radial mass PA twist inner-to-outer (all annular fits): 36.9 deg
- Radial mass PA twist inner-to-outer (fit-valid): 36.9 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.733, PA=54.4 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.308, free-centre drift=0.117 arcsec, fixed-centre m1=0.054, recentered m3/m4=0.206/0.101
- Isodensity PA twist across valid contour span: 21.5 deg over 0.212–2.269 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.095, 0.116) arcsec; |Delta r|=0.149 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.095, 0.116) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(-0.576, -0.145) arcsec; |Δr|=0.594 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(-0.025, -0.057) arcsec; reference→reconstructed drift=0.039 arcsec
- Source circular-aperture map R50: 0.491 arcsec / 2.988 kpc
- Lens-light circular map R50: 1.266 arcsec / 4.954 kpc; R50/θ_E=0.957

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
