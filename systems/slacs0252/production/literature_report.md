# slacs0252 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 87
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 87
- Reviewed primary ER members: 84

## Physical solution mode

- Automatic primary mode: `er01`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0086_sample0000`
- Final representative: `run0086_sample0000`

### Final reviewed ER-mode support

- `er00`: N=3, median θ_E=0.872 arcsec, median source circular R50=0.165 arcsec
- `er01`: N=84, median θ_E=1.023 arcsec, median source circular R50=0.072 arcsec
- `er02`: N=13, median θ_E=1.116 arcsec, median source circular R50=0.119 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 84; bright: 8; faint: 76
- Post-PSF diagnostic valid: 84
- Inner-profile valid: 84
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.023 [1.021, 1.027] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.248 [11.246, 11.252]
- Tangential critical-curve area-equivalent Einstein radius: 1.026 [1.022, 1.029] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.251 [11.249, 11.254]
- Mean kappa inside selected critical curve: 1.001 [1.000, 1.003]
- Effective EPL density slope gamma': 1.980 [1.855, 2.059]
- Effective EPL axis ratio q: 0.911 [0.896, 0.928]
- Effective mass sky PA [deg E of N]: 106.3 [101.0, 109.8]
- Lens-light q at θ_E: 0.907 [0.907, 0.907]
- Mass-light |Delta PA|: 7.0 [4.0, 13.5] deg
- Mass-light Delta East: -0.017 [-0.041, -0.004] arcsec
- Mass-light Delta North: 0.017 [-0.002, 0.035] arcsec
- Mass-light |Delta r|: 0.029 [0.016, 0.051] arcsec
- Lens-light circular map R50 / θ_E: 0.778 [0.773, 0.782]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.023 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.025 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.002
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.248; M=177203514515.76 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.251; mean kappa=1.002
- Effective EPL density slope γ': 2.074
- Effective EPL axis ratio q: 0.903
- Effective EPL image PA: 11.4 deg
- Effective EPL sky PA: 101.4 deg E of N
- Lens-light shape at θ_E: q=0.907, image PA=10.0 deg, sky PA=100.0 deg E of N
- Effective EPL mismatch: 0.064; robust soft-L1 cost/pixel=0.004
- Fixed→free EPL centre release: Δmismatch=0.001 (0.017 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 1.154 arcsec; Δθ_E/θ_E=0.127
- Effective EPL fit annulus: 0.512–1.535 arcsec
- Free-centre EPL diagnostic: q=0.903, γ'=2.073, PA=11.6 deg; |ΔC| from reference/κ peak=0.017/0.030 arcsec
- Fixed/free EPL sensitivity: Δq=-0.000, |ΔPA|=0.1 deg, Δγ'=-0.002
- Radial mass q (inner / Einstein / outer): 0.889 / 0.906 / 0.946
- Radial mass γ' (inner / Einstein / outer): 1.794 / 2.060 / 2.577
- Radial mass PA twist inner-to-outer (all annular fits): 10.6 deg
- Radial mass PA twist inner-to-outer (fit-valid): 10.6 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.892, PA=18.3 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.046, free-centre drift=0.023 arcsec, fixed-centre m1=0.025, recentered m3/m4=0.037/0.024
- Isodensity PA twist across valid contour span: 15.0 deg over 0.200–2.201 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.014, 0.010) arcsec; |Delta r|=0.017 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.014, 0.010) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.077, 0.001) arcsec; |Δr|=0.077 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.031, 0.017) arcsec; reference→reconstructed drift=0.023 arcsec
- Source circular-aperture map R50: 0.072 arcsec / 0.591 kpc
- Lens-light circular map R50: 0.800 arcsec / 3.504 kpc; R50/θ_E=0.782

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
