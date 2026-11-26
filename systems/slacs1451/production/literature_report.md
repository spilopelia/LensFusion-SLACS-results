# slacs1451 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 100
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 100
- Reviewed primary ER members: 7

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er00`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: 0.900–1.100 arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0016_sample0000`
- Final representative: `run0072_sample0000`

### Final reviewed ER-mode support

- `er00`: N=7, median θ_E=1.009 arcsec, median source circular R50=0.052 arcsec
- `er01`: N=93, median θ_E=1.189 arcsec, median source circular R50=0.134 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_sparse`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 7; bright: 5; faint: 2
- Post-PSF diagnostic valid: 7
- Inner-profile valid: 7
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.009 [1.002, 1.019] arcsec
- Circularized Einstein mass: log10(M/Msun)=10.910 [10.904, 10.919]
- Tangential critical-curve area-equivalent Einstein radius: 1.015 [1.001, 1.026] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=10.914 [10.904, 10.925]
- Mean kappa inside selected critical curve: 1.000 [0.999, 1.000]
- Effective EPL density slope gamma': 1.719 [1.662, 1.772]
- Effective EPL axis ratio q: 0.955 [0.886, 0.971]
- Effective mass sky PA [deg E of N]: 116.7 [73.8, 142.0]
- Lens-light q at θ_E: 0.930 [0.930, 0.932]
- Mass-light |Delta PA|: 73.0 [35.7, 78.8] deg
- Mass-light Delta East: -0.018 [-0.064, 0.014] arcsec
- Mass-light Delta North: 0.058 [0.019, 0.089] arcsec
- Mass-light |Delta r|: 0.070 [0.037, 0.115] arcsec
- Lens-light circular map R50 / θ_E: 1.025 [1.012, 1.027]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.002 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.002 arcsec
- Critical-minus-mean Einstein-radius fraction: -0.000
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=10.904; M=80237266951.35 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=10.904; mean kappa=1.001
- Effective EPL density slope γ': 1.665
- Effective EPL axis ratio q: 0.966
- Effective EPL image PA: 26.7 deg
- Effective EPL sky PA: 116.7 deg E of N
- Lens-light shape at θ_E: q=0.930, image PA=128.3 deg, sky PA=38.3 deg E of N
- Effective EPL mismatch: 0.068; robust soft-L1 cost/pixel=0.004
- Fixed→free EPL centre release: Δmismatch=0.000 (0.006 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 0.858 arcsec; Δθ_E/θ_E=-0.144
- Effective EPL fit annulus: 0.501–1.503 arcsec
- Free-centre EPL diagnostic: q=0.960, γ'=1.660, PA=27.2 deg; |ΔC| from reference/κ peak=0.026/0.093 arcsec
- Fixed/free EPL sensitivity: Δq=-0.006, |ΔPA|=0.5 deg, Δγ'=-0.005
- Radial mass q (inner / Einstein / outer): 1.000 / 0.951 / 0.940
- Radial mass γ' (inner / Einstein / outer): 1.835 / 1.674 / 1.939
- Radial mass PA twist inner-to-outer (all annular fits): 54.7 deg
- Radial mass PA twist inner-to-outer (fit-valid): 54.7 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.970, PA=180.0 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.085, free-centre drift=0.057 arcsec, fixed-centre m1=0.049, recentered m3/m4=0.080/0.030
- Isodensity PA twist across valid contour span: 0.0 deg over 0.189–2.211 θ_E
- Arc azimuthal coverage near θ_E: 0.875
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.018, -0.019) arcsec; |Delta r|=0.026 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.018, -0.019) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.114, -0.111) arcsec; |Δr|=0.159 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(-0.003, 0.002) arcsec; reference→reconstructed drift=0.023 arcsec
- Source circular-aperture map R50: 0.036 arcsec / 0.228 kpc
- Lens-light circular map R50: 1.027 arcsec / 2.376 kpc; R50/θ_E=1.025

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
