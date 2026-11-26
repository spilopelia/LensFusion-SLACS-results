# slacs0946 production report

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
- Automatic representative: `run0073_sample0000`
- Final representative: `run0073_sample0000`

### Final reviewed ER-mode support

- `er00`: N=100, median θ_E=1.406 arcsec, median source circular R50=0.105 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 100; bright: 44; faint: 56
- Post-PSF diagnostic valid: 100
- Inner-profile valid: 100
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.406 [1.401, 1.409] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.491 [11.488, 11.494]
- Tangential critical-curve area-equivalent Einstein radius: 1.427 [1.421, 1.432] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.501 [11.497, 11.504]
- Mean kappa inside selected critical curve: 0.992 [0.990, 0.995]
- Effective EPL density slope gamma': 2.059 [1.973, 2.158]
- Effective EPL axis ratio q: 0.756 [0.733, 0.778]
- Effective mass sky PA [deg E of N]: 161.4 [159.2, 163.7]
- Lens-light q at θ_E: 0.923 [0.923, 0.923]
- Mass-light |Delta PA|: 68.8 [66.7, 71.2] deg
- Mass-light Delta East: -0.006 [-0.027, 0.005] arcsec
- Mass-light Delta North: 0.013 [-0.015, 0.047] arcsec
- Mass-light |Delta r|: 0.031 [0.016, 0.054] arcsec
- Lens-light circular map R50 / θ_E: 0.645 [0.641, 0.649]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.404 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.428 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.017
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.491; M=309426641036.72 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.502; mean kappa=0.992
- Effective EPL density slope γ': 2.097
- Effective EPL axis ratio q: 0.744
- Effective EPL image PA: 70.2 deg
- Effective EPL sky PA: 160.2 deg E of N
- Lens-light shape at θ_E: q=0.923, image PA=140.4 deg, sky PA=50.4 deg E of N
- Effective EPL mismatch: 0.122; robust soft-L1 cost/pixel=0.012
- Fixed→free EPL centre release: Δmismatch=0.000 (0.004 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 1.572 arcsec; Δθ_E/θ_E=0.120
- Effective EPL fit annulus: 0.702–2.106 arcsec
- Free-centre EPL diagnostic: q=0.744, γ'=2.097, PA=70.3 deg; |ΔC| from reference/κ peak=0.019/0.017 arcsec
- Fixed/free EPL sensitivity: Δq=-0.000, |ΔPA|=0.1 deg, Δγ'=0.001
- Radial mass q (inner / Einstein / outer): 0.879 / 0.801 / unavailable
- Radial mass γ' (inner / Einstein / outer): 1.964 / 1.994 / unavailable
- Radial mass PA twist inner-to-outer (all annular fits): unavailable deg
- Radial mass PA twist inner-to-outer (fit-valid): unavailable deg; reliable fractions inner/Einstein/outer=1.000/1.000/0.000
- Isodensity shape near θ_E: q=0.754, PA=67.6 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.087, free-centre drift=0.020 arcsec, fixed-centre m1=0.020, recentered m3/m4=0.029/0.081
- Isodensity PA twist across valid contour span: 49.0 deg over 0.201–1.227 θ_E
- Arc azimuthal coverage near θ_E: 0.944
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.014, 0.013) arcsec; |Delta r|=0.019 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.014, 0.013) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(-0.026, -0.142) arcsec; |Δr|=0.144 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.004, 0.007) arcsec; reference→reconstructed drift=0.016 arcsec
- Source circular-aperture map R50: 0.100 arcsec / 0.690 kpc
- Lens-light circular map R50: 0.911 arcsec / 3.361 kpc; R50/θ_E=0.649

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
