# slacs0912 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 88
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 88
- Reviewed primary ER members: 80

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er00`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0057_sample0000`
- Final representative: `run0043_sample0000`

### Final reviewed ER-mode support

- `er00`: N=80, median θ_E=1.525 arcsec, median source circular R50=0.502 arcsec
- `er01`: N=17, median θ_E=1.628 arcsec, median source circular R50=0.551 arcsec
- `er02`: N=3, median θ_E=2.484 arcsec, median source circular R50=0.308 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 80; bright: 74; faint: 6
- Post-PSF diagnostic valid: 80
- Inner-profile valid: 80
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.525 [1.493, 1.571] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.559 [11.541, 11.585]
- Tangential critical-curve area-equivalent Einstein radius: 1.570 [1.505, 1.625] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.582 [11.548, 11.610]
- Mean kappa inside selected critical curve: 0.997 [0.993, 1.000]
- Effective EPL density slope gamma': 1.318 [1.259, 1.370]
- Effective EPL axis ratio q: 0.542 [0.492, 0.608]
- Effective mass sky PA [deg E of N]: 11.9 [7.5, 18.2]
- Lens-light q at θ_E: 0.653 [0.652, 0.654]
- Mass-light |Delta PA|: 4.0 [1.1, 7.0] deg
- Mass-light Delta East: -0.063 [-0.146, 0.009] arcsec
- Mass-light Delta North: -0.099 [-0.219, -0.001] arcsec
- Mass-light |Delta r|: 0.126 [0.069, 0.257] arcsec
- Lens-light circular map R50 / θ_E: 1.266 [1.232, 1.288]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.563 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.603 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.026
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.580; M=380353436263.12 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.601; mean kappa=0.996
- Effective EPL density slope γ': 1.312
- Effective EPL axis ratio q: 0.507
- Effective EPL image PA: 106.1 deg
- Effective EPL sky PA: 16.1 deg E of N
- Lens-light shape at θ_E: q=0.654, image PA=102.1 deg, sky PA=12.1 deg E of N
- Effective EPL mismatch: 0.054; robust soft-L1 cost/pixel=0.003
- Fixed→free EPL centre release: Δmismatch=0.005 (0.091 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 0.633 arcsec; Δθ_E/θ_E=-0.595
- Effective EPL fit annulus: 0.781–2.344 arcsec
- Free-centre EPL diagnostic: q=0.516, γ'=1.313, PA=106.0 deg; |ΔC| from reference/κ peak=0.199/0.263 arcsec
- Fixed/free EPL sensitivity: Δq=0.010, |ΔPA|=0.1 deg, Δγ'=0.001
- Radial mass q (inner / Einstein / outer): 0.629 / 0.545 / 0.538
- Radial mass γ' (inner / Einstein / outer): 1.940 / 1.355 / 1.289
- Radial mass PA twist inner-to-outer (all annular fits): 9.2 deg
- Radial mass PA twist inner-to-outer (fit-valid): 9.2 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.565, PA=105.0 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.099, free-centre drift=0.179 arcsec, fixed-centre m1=0.091, recentered m3/m4=0.058/0.044
- Isodensity PA twist across valid contour span: 11.5 deg over 0.230–2.239 θ_E
- Arc azimuthal coverage near θ_E: 0.722
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.093, -0.176) arcsec; |Delta r|=0.199 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.093, -0.176) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.257, 0.492) arcsec; |Δr|=0.555 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(-0.009, 0.022) arcsec; reference→reconstructed drift=0.032 arcsec
- Source circular-aperture map R50: 0.484 arcsec / 2.342 kpc
- Lens-light circular map R50: 1.928 arcsec / 5.601 kpc; R50/θ_E=1.234

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
