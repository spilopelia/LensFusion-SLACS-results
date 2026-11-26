# slacs1213 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 100
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 100
- Reviewed primary ER members: 99

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0004_sample0000`
- Final representative: `run0004_sample0000`

### Final reviewed ER-mode support

- `er00`: N=1, median θ_E=1.157 arcsec, median source circular R50=0.302 arcsec
- `er01`: N=99, median θ_E=1.357 arcsec, median source circular R50=0.199 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 99; bright: 47; faint: 52
- Post-PSF diagnostic valid: 99
- Inner-profile valid: 99
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.357 [1.206, 1.437] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.135 [11.033, 11.185]
- Tangential critical-curve area-equivalent Einstein radius: 1.389 [1.222, 1.450] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.154 [11.043, 11.191]
- Mean kappa inside selected critical curve: 0.997 [0.994, 1.000]
- Effective EPL density slope gamma': 1.653 [1.540, 1.779]
- Effective EPL axis ratio q: 0.860 [0.790, 0.935]
- Effective mass sky PA [deg E of N]: 34.8 [9.9, 82.5]
- Lens-light q at θ_E: 0.781 [0.779, 0.787]
- Mass-light |Delta PA|: 23.5 [4.0, 69.0] deg
- Mass-light Delta East: 0.014 [-0.028, 0.052] arcsec
- Mass-light Delta North: -0.045 [-0.091, -0.004] arcsec
- Mass-light |Delta r|: 0.073 [0.033, 0.119] arcsec
- Lens-light circular map R50 / θ_E: 0.821 [0.773, 0.922]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.456 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.475 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.013
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.196; M=157144729835.00 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.205; mean kappa=0.994
- Effective EPL density slope γ': 1.722
- Effective EPL axis ratio q: 0.814
- Effective EPL image PA: 114.7 deg
- Effective EPL sky PA: 24.7 deg E of N
- Lens-light shape at θ_E: q=0.779, image PA=108.8 deg, sky PA=18.8 deg E of N
- Effective EPL mismatch: 0.060; robust soft-L1 cost/pixel=0.003
- Fixed→free EPL centre release: Δmismatch=0.003 (0.058 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 1.395 arcsec; Δθ_E/θ_E=-0.042
- Effective EPL fit annulus: 0.728–2.184 arcsec
- Free-centre EPL diagnostic: q=0.814, γ'=1.723, PA=115.0 deg; |ΔC| from reference/κ peak=0.059/0.050 arcsec
- Fixed/free EPL sensitivity: Δq=-0.000, |ΔPA|=0.3 deg, Δγ'=0.001
- Radial mass q (inner / Einstein / outer): 0.916 / 0.862 / 0.791
- Radial mass γ' (inner / Einstein / outer): 1.668 / 1.710 / 2.385
- Radial mass PA twist inner-to-outer (all annular fits): 6.0 deg
- Radial mass PA twist inner-to-outer (fit-valid): 6.0 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.841, PA=115.6 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.062, free-centre drift=0.015 arcsec, fixed-centre m1=0.014, recentered m3/m4=0.010/0.011
- Isodensity PA twist across valid contour span: 18.4 deg over 0.198–1.614 θ_E
- Arc azimuthal coverage near θ_E: 0.861
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(-0.003, -0.059) arcsec; |Delta r|=0.059 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(0.003, -0.059) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(-0.229, 0.266) arcsec; |Δr|=0.351 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(-0.008, -0.000) arcsec; reference→reconstructed drift=0.006 arcsec
- Source circular-aperture map R50: 0.164 arcsec / 1.159 kpc
- Lens-light circular map R50: 1.110 arcsec / 2.533 kpc; R50/θ_E=0.762

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
