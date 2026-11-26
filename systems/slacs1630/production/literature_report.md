# slacs1630 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 98
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 98
- Reviewed primary ER members: 98

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0065_sample0000`
- Final representative: `run0065_sample0000`

### Final reviewed ER-mode support

- `er00`: N=2, median θ_E=1.643 arcsec, median source circular R50=0.304 arcsec
- `er01`: N=98, median θ_E=1.779 arcsec, median source circular R50=0.236 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 98; bright: 7; faint: 91
- Post-PSF diagnostic valid: 98
- Inner-profile valid: 98
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.779 [1.773, 1.789] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.703 [11.700, 11.708]
- Tangential critical-curve area-equivalent Einstein radius: 1.793 [1.787, 1.806] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.709 [11.706, 11.715]
- Mean kappa inside selected critical curve: 0.999 [0.998, 1.001]
- Effective EPL density slope gamma': 1.679 [1.582, 1.745]
- Effective EPL axis ratio q: 0.813 [0.790, 0.836]
- Effective mass sky PA [deg E of N]: 76.3 [74.1, 79.1]
- Lens-light q at θ_E: 0.862 [0.861, 0.862]
- Mass-light |Delta PA|: 3.8 [1.6, 6.9] deg
- Mass-light Delta East: -0.063 [-0.093, -0.029] arcsec
- Mass-light Delta North: 0.022 [-0.020, 0.057] arcsec
- Mass-light |Delta r|: 0.073 [0.046, 0.107] arcsec
- Lens-light circular map R50 / θ_E: 0.620 [0.615, 0.625]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.776 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.790 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.008
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.701; M=502312392550.68 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.706; mean kappa=0.996
- Effective EPL density slope γ': 1.573
- Effective EPL axis ratio q: 0.828
- Effective EPL image PA: 165.6 deg
- Effective EPL sky PA: 75.6 deg E of N
- Lens-light shape at θ_E: q=0.861, image PA=162.9 deg, sky PA=72.9 deg E of N
- Effective EPL mismatch: 0.058; robust soft-L1 cost/pixel=0.003
- Fixed→free EPL centre release: Δmismatch=0.002 (0.030 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 1.414 arcsec; Δθ_E/θ_E=-0.203
- Effective EPL fit annulus: 0.888–2.664 arcsec
- Free-centre EPL diagnostic: q=0.826, γ'=1.572, PA=165.5 deg; |ΔC| from reference/κ peak=0.061/0.005 arcsec
- Fixed/free EPL sensitivity: Δq=-0.002, |ΔPA|=0.0 deg, Δγ'=-0.001
- Radial mass q (inner / Einstein / outer): 0.841 / 0.857 / 0.845
- Radial mass γ' (inner / Einstein / outer): 1.621 / 1.535 / 2.056
- Radial mass PA twist inner-to-outer (all annular fits): 7.3 deg
- Radial mass PA twist inner-to-outer (fit-valid): 7.3 deg; reliable fractions inner/Einstein/outer=1.000/1.000/0.500
- Isodensity shape near θ_E: q=0.844, PA=178.4 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.099, free-centre drift=0.067 arcsec, fixed-centre m1=0.044, recentered m3/m4=0.045/0.042
- Isodensity PA twist across valid contour span: 2.9 deg over 0.200–1.599 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.047, 0.039) arcsec; |Delta r|=0.061 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.047, 0.039) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(-0.295, 0.040) arcsec; |Δr|=0.298 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(-0.011, 0.015) arcsec; reference→reconstructed drift=0.030 arcsec
- Source circular-aperture map R50: 0.236 arcsec / 1.816 kpc
- Lens-light circular map R50: 1.108 arcsec / 4.443 kpc; R50/θ_E=0.624

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
