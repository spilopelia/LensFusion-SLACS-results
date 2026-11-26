# slacs1020 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 96
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 96
- Reviewed primary ER members: 94

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er00`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0069_sample0000`
- Final representative: `run0069_sample0000`

### Final reviewed ER-mode support

- `er00`: N=94, median θ_E=1.135 arcsec, median source circular R50=0.241 arcsec
- `er01`: N=3, median θ_E=1.211 arcsec, median source circular R50=0.269 arcsec
- `er02`: N=3, median θ_E=1.448 arcsec, median source circular R50=0.376 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 94; bright: 91; faint: 3
- Post-PSF diagnostic valid: 94
- Inner-profile valid: 94
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.135 [1.089, 1.168] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.502 [11.467, 11.527]
- Tangential critical-curve area-equivalent Einstein radius: 1.132 [1.097, 1.174] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.500 [11.472, 11.531]
- Mean kappa inside selected critical curve: 1.000 [0.997, 1.000]
- Effective EPL density slope gamma': 1.719 [1.650, 1.836]
- Effective EPL axis ratio q: 0.883 [0.844, 0.941]
- Effective mass sky PA [deg E of N]: 105.5 [88.8, 132.5]
- Lens-light q at θ_E: 0.769 [0.767, 0.771]
- Mass-light |Delta PA|: 12.7 [5.9, 38.6] deg
- Mass-light Delta East: -0.027 [-0.060, 0.007] arcsec
- Mass-light Delta North: 0.023 [-0.015, 0.052] arcsec
- Mass-light |Delta r|: 0.050 [0.028, 0.089] arcsec
- Lens-light circular map R50 / θ_E: 0.782 [0.757, 0.813]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.103 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.106 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.003
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.477; M=300140677538.88 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.481; mean kappa=1.001
- Effective EPL density slope γ': 1.637
- Effective EPL axis ratio q: 0.854
- Effective EPL image PA: 179.2 deg
- Effective EPL sky PA: 89.2 deg E of N
- Lens-light shape at θ_E: q=0.768, image PA=11.7 deg, sky PA=101.7 deg E of N
- Effective EPL mismatch: 0.040; robust soft-L1 cost/pixel=0.002
- Fixed→free EPL centre release: Δmismatch=0.002 (0.048 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 0.881 arcsec; Δθ_E/θ_E=-0.201
- Effective EPL fit annulus: 0.551–1.654 arcsec
- Free-centre EPL diagnostic: q=0.853, γ'=1.637, PA=179.2 deg; |ΔC| from reference/κ peak=0.028/0.032 arcsec
- Fixed/free EPL sensitivity: Δq=-0.001, |ΔPA|=0.1 deg, Δγ'=-0.000
- Radial mass q (inner / Einstein / outer): 0.790 / 0.869 / 0.881
- Radial mass γ' (inner / Einstein / outer): 1.875 / 1.662 / 1.714
- Radial mass PA twist inner-to-outer (all annular fits): 3.3 deg
- Radial mass PA twist inner-to-outer (fit-valid): 3.3 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.874, PA=180.0 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.059, free-centre drift=0.029 arcsec, fixed-centre m1=0.030, recentered m3/m4=0.006/0.022
- Isodensity PA twist across valid contour span: 0.0 deg over 0.198–2.215 θ_E
- Arc azimuthal coverage near θ_E: 0.931
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.017, 0.022) arcsec; |Delta r|=0.028 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.017, 0.022) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.182, 0.248) arcsec; |Δr|=0.307 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.007, -0.004) arcsec; reference→reconstructed drift=0.037 arcsec
- Source circular-aperture map R50: 0.224 arcsec / 1.480 kpc
- Lens-light circular map R50: 0.885 arcsec / 3.892 kpc; R50/θ_E=0.802

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
