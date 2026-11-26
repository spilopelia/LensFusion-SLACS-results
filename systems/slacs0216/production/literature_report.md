# slacs0216 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 91
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 91
- Reviewed primary ER members: 87

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er00`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0097_sample0000`
- Final representative: `run0097_sample0000`

### Final reviewed ER-mode support

- `er00`: N=87, median θ_E=1.158 arcsec, median source circular R50=0.296 arcsec
- `er01`: N=13, median θ_E=1.429 arcsec, median source circular R50=0.331 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 87; bright: 79; faint: 8
- Post-PSF diagnostic valid: 87
- Inner-profile valid: 87
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.158 [1.135, 1.184] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.701 [11.684, 11.720]
- Tangential critical-curve area-equivalent Einstein radius: 1.169 [1.147, 1.204] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.708 [11.692, 11.733]
- Mean kappa inside selected critical curve: 0.997 [0.995, 0.998]
- Effective EPL density slope gamma': 1.402 [1.340, 1.454]
- Effective EPL axis ratio q: 0.758 [0.629, 0.800]
- Effective mass sky PA [deg E of N]: 73.8 [67.6, 86.4]
- Lens-light q at θ_E: 0.806 [0.806, 0.806]
- Mass-light |Delta PA|: 8.4 [3.2, 14.3] deg
- Mass-light Delta East: 0.004 [-0.046, 0.084] arcsec
- Mass-light Delta North: 0.015 [-0.059, 0.047] arcsec
- Mass-light |Delta r|: 0.062 [0.035, 0.130] arcsec
- Lens-light circular map R50 / θ_E: 1.112 [1.084, 1.138]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.147 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.159 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.010
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.693; M=492877413240.54 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.701; mean kappa=0.998
- Effective EPL density slope γ': 1.390
- Effective EPL axis ratio q: 0.744
- Effective EPL image PA: 157.3 deg
- Effective EPL sky PA: 67.3 deg E of N
- Lens-light shape at θ_E: q=0.806, image PA=171.9 deg, sky PA=81.9 deg E of N
- Effective EPL mismatch: 0.041; robust soft-L1 cost/pixel=0.002
- Fixed→free EPL centre release: Δmismatch=0.000 (0.000 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 0.821 arcsec; Δθ_E/θ_E=-0.284
- Effective EPL fit annulus: 0.574–1.721 arcsec
- Free-centre EPL diagnostic: q=0.744, γ'=1.390, PA=157.3 deg; |ΔC| from reference/κ peak=0.004/0.052 arcsec
- Fixed/free EPL sensitivity: Δq=0.000, |ΔPA|=0.0 deg, Δγ'=0.000
- Radial mass q (inner / Einstein / outer): 0.784 / 0.755 / 0.736
- Radial mass γ' (inner / Einstein / outer): 1.795 / 1.420 / 1.444
- Radial mass PA twist inner-to-outer (all annular fits): 0.1 deg
- Radial mass PA twist inner-to-outer (fit-valid): 0.1 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.742, PA=151.9 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.082, free-centre drift=0.019 arcsec, fixed-centre m1=0.015, recentered m3/m4=0.036/0.012
- Isodensity PA twist across valid contour span: 9.2 deg over 0.186–2.213 θ_E
- Arc azimuthal coverage near θ_E: 0.833
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.004, 0.001) arcsec; |Delta r|=0.004 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.004, 0.001) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.554, -0.432) arcsec; |Δr|=0.703 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(-0.013, 0.014) arcsec; reference→reconstructed drift=0.031 arcsec
- Source circular-aperture map R50: 0.284 arcsec / 1.831 kpc
- Lens-light circular map R50: 1.283 arcsec / 6.314 kpc; R50/θ_E=1.119

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
