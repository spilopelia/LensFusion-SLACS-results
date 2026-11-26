# slacs1205 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 98
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 98
- Reviewed primary ER members: 99

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0076_sample0000`
- Final representative: `run0076_sample0000`

### Final reviewed ER-mode support

- `er00`: N=1, median θ_E=1.101 arcsec, median source circular R50=0.181 arcsec
- `er01`: N=99, median θ_E=1.190 arcsec, median source circular R50=0.051 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 99; bright: 66; faint: 33
- Post-PSF diagnostic valid: 99
- Inner-profile valid: 99
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.190 [1.184, 1.202] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.395 [11.390, 11.404]
- Tangential critical-curve area-equivalent Einstein radius: 1.217 [1.210, 1.227] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.411 [11.407, 11.418]
- Mean kappa inside selected critical curve: 0.992 [0.990, 0.995]
- Effective EPL density slope gamma': 1.874 [1.802, 1.930]
- Effective EPL axis ratio q: 0.691 [0.657, 0.718]
- Effective mass sky PA [deg E of N]: 156.9 [155.0, 161.8]
- Lens-light q at θ_E: 0.711 [0.710, 0.711]
- Mass-light |Delta PA|: 2.3 [1.0, 4.8] deg
- Mass-light Delta East: -0.031 [-0.051, -0.011] arcsec
- Mass-light Delta North: -0.005 [-0.037, 0.019] arcsec
- Mass-light |Delta r|: 0.042 [0.029, 0.063] arcsec
- Lens-light circular map R50 / θ_E: 0.801 [0.794, 0.805]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.192 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.218 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.022
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.396; M=249096692711.25 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.412; mean kappa=0.992
- Effective EPL density slope γ': 1.871
- Effective EPL axis ratio q: 0.691
- Effective EPL image PA: 65.4 deg
- Effective EPL sky PA: 155.4 deg E of N
- Lens-light shape at θ_E: q=0.711, image PA=68.3 deg, sky PA=158.3 deg E of N
- Effective EPL mismatch: 0.074; robust soft-L1 cost/pixel=0.005
- Fixed→free EPL centre release: Δmismatch=0.002 (0.032 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 1.273 arcsec; Δθ_E/θ_E=0.068
- Effective EPL fit annulus: 0.596–1.788 arcsec
- Free-centre EPL diagnostic: q=0.690, γ'=1.869, PA=65.5 deg; |ΔC| from reference/κ peak=0.029/0.014 arcsec
- Fixed/free EPL sensitivity: Δq=-0.001, |ΔPA|=0.0 deg, Δγ'=-0.001
- Radial mass q (inner / Einstein / outer): 0.825 / 0.715 / 0.634
- Radial mass γ' (inner / Einstein / outer): 1.717 / 1.798 / 2.523
- Radial mass PA twist inner-to-outer (all annular fits): 4.3 deg
- Radial mass PA twist inner-to-outer (fit-valid): 4.3 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.757, PA=66.0 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.066, free-centre drift=0.026 arcsec, fixed-centre m1=0.032, recentered m3/m4=0.033/0.035
- Isodensity PA twist across valid contour span: 7.3 deg over 0.200–1.455 θ_E
- Arc azimuthal coverage near θ_E: 0.958
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.026, -0.013) arcsec; |Delta r|=0.029 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.026, -0.013) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.162, -0.038) arcsec; |Δr|=0.166 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(-0.023, 0.015) arcsec; reference→reconstructed drift=0.033 arcsec
- Source circular-aperture map R50: 0.047 arcsec / 0.291 kpc
- Lens-light circular map R50: 0.952 arcsec / 3.430 kpc; R50/θ_E=0.799

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
