# slacs0029 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 83
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 83
- Reviewed primary ER members: 83

## Physical solution mode

- Automatic primary mode: `er01`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0085_sample0000`
- Final representative: `run0085_sample0000`

### Final reviewed ER-mode support

- `er00`: N=3, median θ_E=0.670 arcsec, median source circular R50=0.206 arcsec
- `er01`: N=83, median θ_E=0.934 arcsec, median source circular R50=0.106 arcsec
- `er02`: N=14, median θ_E=1.070 arcsec, median source circular R50=0.251 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 83; bright: 80; faint: 3
- Post-PSF diagnostic valid: 83
- Inner-profile valid: 83
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 0.934 [0.927, 0.939] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.071 [11.064, 11.075]
- Tangential critical-curve area-equivalent Einstein radius: 0.938 [0.934, 0.942] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.074 [11.070, 11.079]
- Mean kappa inside selected critical curve: 1.001 [0.999, 1.003]
- Effective EPL density slope gamma': 1.863 [1.750, 1.951]
- Effective EPL axis ratio q: 0.885 [0.862, 0.903]
- Effective mass sky PA [deg E of N]: 11.6 [7.1, 17.1]
- Lens-light q at θ_E: 0.845 [0.845, 0.845]
- Mass-light |Delta PA|: 14.6 [9.9, 19.3] deg
- Mass-light Delta East: -0.017 [-0.034, 0.003] arcsec
- Mass-light Delta North: 0.013 [-0.008, 0.026] arcsec
- Mass-light |Delta r|: 0.030 [0.014, 0.046] arcsec
- Lens-light circular map R50 / θ_E: 0.984 [0.976, 0.993]

## Representative sample diagnostics

- Einstein radius from mean convergence: 0.927 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 0.938 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.011
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.064; M=115972874673.76 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.072; mean kappa=0.996
- Effective EPL density slope γ': 1.826
- Effective EPL axis ratio q: 0.872
- Effective EPL image PA: 102.5 deg
- Effective EPL sky PA: 12.5 deg E of N
- Lens-light shape at θ_E: q=0.845, image PA=116.1 deg, sky PA=26.1 deg E of N
- Effective EPL mismatch: 0.089; robust soft-L1 cost/pixel=0.006
- Fixed→free EPL centre release: Δmismatch=0.002 (0.018 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 0.852 arcsec; Δθ_E/θ_E=-0.081
- Effective EPL fit annulus: 0.464–1.391 arcsec
- Free-centre EPL diagnostic: q=0.872, γ'=1.828, PA=103.4 deg; |ΔC| from reference/κ peak=0.022/0.024 arcsec
- Fixed/free EPL sensitivity: Δq=0.000, |ΔPA|=0.9 deg, Δγ'=0.002
- Radial mass q (inner / Einstein / outer): 0.877 / 0.864 / 0.917
- Radial mass γ' (inner / Einstein / outer): 1.876 / 1.775 / 2.261
- Radial mass PA twist inner-to-outer (all annular fits): 13.0 deg
- Radial mass PA twist inner-to-outer (fit-valid): 13.0 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.918, PA=102.5 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.118, free-centre drift=0.048 arcsec, fixed-centre m1=0.068, recentered m3/m4=0.052/0.068
- Isodensity PA twist across valid contour span: 22.8 deg over 0.197–2.203 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.013, 0.018) arcsec; |Delta r|=0.022 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.013, 0.018) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.056, -0.105) arcsec; |Δr|=0.119 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.010, 0.021) arcsec; reference→reconstructed drift=0.031 arcsec
- Source circular-aperture map R50: 0.105 arcsec / 0.849 kpc
- Lens-light circular map R50: 0.923 arcsec / 3.464 kpc; R50/θ_E=0.995

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
