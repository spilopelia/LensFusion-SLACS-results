# slacs2303 production report

Review status: **auto_confident**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 98
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 98
- Reviewed primary ER members: 100

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er00`
- Reviewed primary ER selection: `automatic_mode`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0005_sample0000`
- Final representative: `run0005_sample0000`

### Final reviewed ER-mode support

- `er00`: N=100, median θ_E=1.582 arcsec, median source circular R50=0.125 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 100; bright: 89; faint: 11
- Post-PSF diagnostic valid: 100
- Inner-profile valid: 100
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.582 [1.574, 1.595] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.419 [11.414, 11.426]
- Tangential critical-curve area-equivalent Einstein radius: 1.635 [1.620, 1.646] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.443 [11.435, 11.448]
- Mean kappa inside selected critical curve: 0.988 [0.985, 0.992]
- Effective EPL density slope gamma': 1.717 [1.649, 1.808]
- Effective EPL axis ratio q: 0.637 [0.612, 0.660]
- Effective mass sky PA [deg E of N]: 35.5 [34.3, 36.7]
- Lens-light q at θ_E: 0.636 [0.636, 0.636]
- Mass-light |Delta PA|: 2.2 [1.1, 3.3] deg
- Mass-light Delta East: 0.010 [-0.012, 0.040] arcsec
- Mass-light Delta North: -0.023 [-0.053, 0.018] arcsec
- Mass-light |Delta r|: 0.041 [0.023, 0.073] arcsec
- Lens-light circular map R50 / θ_E: 0.807 [0.800, 0.812]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.575 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.640 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.041
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.415; M=260085613519.65 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.444; mean kappa=0.986
- Effective EPL density slope γ': 1.676
- Effective EPL axis ratio q: 0.611
- Effective EPL image PA: 126.9 deg
- Effective EPL sky PA: 36.9 deg E of N
- Lens-light shape at θ_E: q=0.636, image PA=127.6 deg, sky PA=37.6 deg E of N
- Effective EPL mismatch: 0.069; robust soft-L1 cost/pixel=0.004
- Fixed→free EPL centre release: Δmismatch=0.000 (0.005 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 1.560 arcsec; Δθ_E/θ_E=-0.010
- Effective EPL fit annulus: 0.788–2.363 arcsec
- Free-centre EPL diagnostic: q=0.611, γ'=1.675, PA=126.8 deg; |ΔC| from reference/κ peak=0.016/0.061 arcsec
- Fixed/free EPL sensitivity: Δq=-0.000, |ΔPA|=0.1 deg, Δγ'=-0.000
- Radial mass q (inner / Einstein / outer): 0.695 / 0.632 / 0.577
- Radial mass γ' (inner / Einstein / outer): 1.725 / 1.617 / 1.963
- Radial mass PA twist inner-to-outer (all annular fits): 3.7 deg
- Radial mass PA twist inner-to-outer (fit-valid): 3.7 deg; reliable fractions inner/Einstein/outer=1.000/1.000/0.500
- Isodensity shape near θ_E: q=0.608, PA=127.4 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.073, free-centre drift=0.040 arcsec, fixed-centre m1=0.036, recentered m3/m4=0.033/0.009
- Isodensity PA twist across valid contour span: 1.7 deg over 0.208–1.469 θ_E
- Arc azimuthal coverage near θ_E: 0.847
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(-0.014, -0.007) arcsec; |Delta r|=0.016 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(0.014, -0.007) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(-0.245, -0.250) arcsec; |Δr|=0.349 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(-0.011, 0.002) arcsec; reference→reconstructed drift=0.027 arcsec
- Source circular-aperture map R50: 0.119 arcsec / 0.764 kpc
- Lens-light circular map R50: 1.277 arcsec / 3.542 kpc; R50/θ_E=0.811

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
