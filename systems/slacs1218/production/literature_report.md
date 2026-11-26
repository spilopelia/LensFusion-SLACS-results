# slacs1218 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 98
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 98
- Reviewed primary ER members: 96

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er00`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0044_sample0000`
- Final representative: `run0044_sample0000`

### Final reviewed ER-mode support

- `er00`: N=96, median θ_E=1.393 arcsec, median source circular R50=0.282 arcsec
- `er01`: N=4, median θ_E=1.522 arcsec, median source circular R50=0.328 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 96; bright: 84; faint: 12
- Post-PSF diagnostic valid: 96
- Inner-profile valid: 96
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.393 [1.370, 1.413] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.192 [11.178, 11.205]
- Tangential critical-curve area-equivalent Einstein radius: 1.431 [1.417, 1.444] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.213 [11.205, 11.223]
- Mean kappa inside selected critical curve: 0.995 [0.991, 0.999]
- Effective EPL density slope gamma': 1.743 [1.659, 1.847]
- Effective EPL axis ratio q: 0.612 [0.558, 0.666]
- Effective mass sky PA [deg E of N]: 48.9 [46.8, 50.8]
- Lens-light q at θ_E: 0.712 [0.711, 0.713]
- Mass-light |Delta PA|: 2.4 [0.8, 4.4] deg
- Mass-light Delta East: 0.018 [-0.010, 0.057] arcsec
- Mass-light Delta North: -0.043 [-0.077, -0.013] arcsec
- Mass-light |Delta r|: 0.056 [0.030, 0.099] arcsec
- Lens-light circular map R50 / θ_E: 0.797 [0.784, 0.812]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.388 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.432 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.032
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.189; M=154539877178.95 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.213; mean kappa=0.992
- Effective EPL density slope γ': 1.796
- Effective EPL axis ratio q: 0.604
- Effective EPL image PA: 139.6 deg
- Effective EPL sky PA: 49.6 deg E of N
- Lens-light shape at θ_E: q=0.712, image PA=141.2 deg, sky PA=51.2 deg E of N
- Effective EPL mismatch: 0.082; robust soft-L1 cost/pixel=0.006
- Fixed→free EPL centre release: Δmismatch=0.010 (0.125 fractional); Δrobust-cost=0.001
- Einstein radius implied by free EPL normalization: 1.375 arcsec; Δθ_E/θ_E=-0.009
- Effective EPL fit annulus: 0.694–2.082 arcsec
- Free-centre EPL diagnostic: q=0.608, γ'=1.808, PA=139.5 deg; |ΔC| from reference/κ peak=0.072/0.105 arcsec
- Fixed/free EPL sensitivity: Δq=0.004, |ΔPA|=0.1 deg, Δγ'=0.012
- Radial mass q (inner / Einstein / outer): 0.737 / 0.612 / 0.565
- Radial mass γ' (inner / Einstein / outer): 1.879 / 1.767 / 2.358
- Radial mass PA twist inner-to-outer (all annular fits): 1.7 deg
- Radial mass PA twist inner-to-outer (fit-valid): 1.7 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.633, PA=140.1 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.060, free-centre drift=0.021 arcsec, fixed-centre m1=0.017, recentered m3/m4=0.055/0.032
- Isodensity PA twist across valid contour span: 4.8 deg over 0.184–1.571 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(-0.057, -0.044) arcsec; |Delta r|=0.072 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(0.057, -0.044) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(-0.351, -0.382) arcsec; |Δr|=0.518 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(-0.007, 0.001) arcsec; reference→reconstructed drift=0.031 arcsec
- Source circular-aperture map R50: 0.279 arcsec / 2.070 kpc
- Lens-light circular map R50: 1.112 arcsec / 2.746 kpc; R50/θ_E=0.801

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
