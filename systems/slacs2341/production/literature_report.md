# slacs2341 production report

Review status: **auto_confident**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 100
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 100
- Reviewed primary ER members: 100

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er00`
- Reviewed primary ER selection: `automatic_mode`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0004_sample0000`
- Final representative: `run0004_sample0000`

### Final reviewed ER-mode support

- `er00`: N=100, median θ_E=1.363 arcsec, median source circular R50=0.236 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 100; bright: 51; faint: 49
- Post-PSF diagnostic valid: 100
- Inner-profile valid: 100
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.363 [1.357, 1.366] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.318 [11.314, 11.320]
- Tangential critical-curve area-equivalent Einstein radius: 1.371 [1.365, 1.376] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.323 [11.320, 11.327]
- Mean kappa inside selected critical curve: 1.002 [1.000, 1.003]
- Effective EPL density slope gamma': 1.638 [1.577, 1.734]
- Effective EPL axis ratio q: 0.737 [0.703, 0.751]
- Effective mass sky PA [deg E of N]: 82.1 [80.1, 83.7]
- Lens-light q at θ_E: 0.540 [0.540, 0.540]
- Mass-light |Delta PA|: 2.7 [0.8, 4.3] deg
- Mass-light Delta East: -0.061 [-0.082, -0.040] arcsec
- Mass-light Delta North: 0.051 [0.036, 0.069] arcsec
- Mass-light |Delta r|: 0.083 [0.069, 0.099] arcsec
- Lens-light circular map R50 / θ_E: 0.919 [0.916, 0.925]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.361 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.370 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.007
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.317; M=207273073880.80 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.323; mean kappa=1.001
- Effective EPL density slope γ': 1.666
- Effective EPL axis ratio q: 0.743
- Effective EPL image PA: 172.3 deg
- Effective EPL sky PA: 82.3 deg E of N
- Lens-light shape at θ_E: q=0.540, image PA=169.5 deg, sky PA=79.5 deg E of N
- Effective EPL mismatch: 0.074; robust soft-L1 cost/pixel=0.005
- Fixed→free EPL centre release: Δmismatch=0.007 (0.098 fractional); Δrobust-cost=0.001
- Einstein radius implied by free EPL normalization: 1.224 arcsec; Δθ_E/θ_E=-0.100
- Effective EPL fit annulus: 0.680–2.041 arcsec
- Free-centre EPL diagnostic: q=0.742, γ'=1.658, PA=171.7 deg; |ΔC| from reference/κ peak=0.085/0.078 arcsec
- Fixed/free EPL sensitivity: Δq=-0.001, |ΔPA|=0.6 deg, Δγ'=-0.007
- Radial mass q (inner / Einstein / outer): 0.703 / 0.785 / 0.720
- Radial mass γ' (inner / Einstein / outer): 1.750 / 1.680 / 1.932
- Radial mass PA twist inner-to-outer (all annular fits): 10.8 deg
- Radial mass PA twist inner-to-outer (fit-valid): 10.8 deg; reliable fractions inner/Einstein/outer=1.000/1.000/0.500
- Isodensity shape near θ_E: q=0.797, PA=167.4 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.099, free-centre drift=0.054 arcsec, fixed-centre m1=0.045, recentered m3/m4=0.010/0.093
- Isodensity PA twist across valid contour span: 6.1 deg over 0.188–1.608 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.070, 0.048) arcsec; |Delta r|=0.085 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.070, 0.048) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.062, 0.146) arcsec; |Δr|=0.159 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.029, 0.003) arcsec; reference→reconstructed drift=0.049 arcsec
- Source circular-aperture map R50: 0.230 arcsec / 1.779 kpc
- Lens-light circular map R50: 1.252 arcsec / 4.027 kpc; R50/θ_E=0.920

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
