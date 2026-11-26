# slacs1432 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 89
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 89
- Reviewed primary ER members: 63

## Physical solution mode

- Automatic primary mode: `er01`
- Final reviewed primary mode: `er00`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: 1.080–1.300 arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0069_sample0000`
- Final representative: `run0087_sample0000`

### Final reviewed ER-mode support

- `er00`: N=63, median θ_E=1.223 arcsec, median source circular R50=0.168 arcsec
- `er01`: N=37, median θ_E=1.252 arcsec, median source circular R50=0.262 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 63; bright: 58; faint: 5
- Post-PSF diagnostic valid: 63
- Inner-profile valid: 63
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.223 [1.195, 1.255] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.041 [11.021, 11.063]
- Tangential critical-curve area-equivalent Einstein radius: 1.233 [1.205, 1.265] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.046 [11.027, 11.068]
- Mean kappa inside selected critical curve: 0.997 [0.994, 0.999]
- Effective EPL density slope gamma': 1.714 [1.586, 1.800]
- Effective EPL axis ratio q: 0.915 [0.891, 0.956]
- Effective mass sky PA [deg E of N]: 138.5 [113.4, 156.3]
- Lens-light q at θ_E: 0.960 [0.958, 0.962]
- Mass-light |Delta PA|: 57.1 [31.3, 75.1] deg
- Mass-light Delta East: -0.004 [-0.078, 0.097] arcsec
- Mass-light Delta North: 0.025 [-0.023, 0.063] arcsec
- Mass-light |Delta r|: 0.080 [0.050, 0.125] arcsec
- Lens-light circular map R50 / θ_E: 1.061 [1.033, 1.085]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.215 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.223 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.006
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.036; M=108587602628.72 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.040; mean kappa=0.998
- Effective EPL density slope γ': 1.590
- Effective EPL axis ratio q: 0.887
- Effective EPL image PA: 59.0 deg
- Effective EPL sky PA: 149.0 deg E of N
- Lens-light shape at θ_E: q=0.960, image PA=171.2 deg, sky PA=81.2 deg E of N
- Effective EPL mismatch: 0.095; robust soft-L1 cost/pixel=0.007
- Fixed→free EPL centre release: Δmismatch=0.008 (0.080 fractional); Δrobust-cost=0.001
- Einstein radius implied by free EPL normalization: 0.915 arcsec; Δθ_E/θ_E=-0.247
- Effective EPL fit annulus: 0.608–1.823 arcsec
- Free-centre EPL diagnostic: q=0.897, γ'=1.590, PA=62.7 deg; |ΔC| from reference/κ peak=0.107/0.149 arcsec
- Fixed/free EPL sensitivity: Δq=0.010, |ΔPA|=3.7 deg, Δγ'=-0.000
- Radial mass q (inner / Einstein / outer): 0.850 / 0.861 / 0.887
- Radial mass γ' (inner / Einstein / outer): 2.056 / 1.550 / 1.724
- Radial mass PA twist inner-to-outer (all annular fits): 55.4 deg
- Radial mass PA twist inner-to-outer (fit-valid): 55.4 deg; reliable fractions inner/Einstein/outer=1.000/1.000/0.500
- Isodensity shape near θ_E: q=0.852, PA=54.1 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.084, free-centre drift=0.077 arcsec, fixed-centre m1=0.069, recentered m3/m4=0.041/0.039
- Isodensity PA twist across valid contour span: 20.6 deg over 0.143–1.437 θ_E
- Arc azimuthal coverage near θ_E: 0.722
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(-0.082, -0.068) arcsec; |Delta r|=0.107 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(0.082, -0.068) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.337, -0.027) arcsec; |Δr|=0.338 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(-0.018, -0.004) arcsec; reference→reconstructed drift=0.031 arcsec
- Source circular-aperture map R50: 0.164 arcsec / 1.178 kpc
- Lens-light circular map R50: 1.295 arcsec / 2.954 kpc; R50/θ_E=1.065

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
