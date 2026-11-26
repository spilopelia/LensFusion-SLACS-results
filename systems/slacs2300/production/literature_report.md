# slacs2300 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 83
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 83
- Reviewed primary ER members: 75

## Physical solution mode

- Automatic primary mode: `er01`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `explicit_window`
- Reviewed primary ER window: 1.150–1.300 arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0069_sample0000`
- Final representative: `run0069_sample0000`

### Final reviewed ER-mode support

- `er00`: N=25, median θ_E=0.908 arcsec, median source circular R50=0.346 arcsec
- `er01`: N=75, median θ_E=1.231 arcsec, median source circular R50=0.238 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `single_phenotype`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 75; bright: 75; faint: 0
- Post-PSF diagnostic valid: 75
- Inner-profile valid: 75
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.231 [1.193, 1.243] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.481 [11.454, 11.490]
- Tangential critical-curve area-equivalent Einstein radius: 1.237 [1.198, 1.248] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.486 [11.458, 11.494]
- Mean kappa inside selected critical curve: 1.000 [0.999, 1.001]
- Effective EPL density slope gamma': 1.964 [1.854, 2.074]
- Effective EPL axis ratio q: 0.779 [0.752, 0.832]
- Effective mass sky PA [deg E of N]: 90.0 [85.8, 93.9]
- Lens-light q at θ_E: 0.809 [0.807, 0.810]
- Mass-light |Delta PA|: 4.6 [1.5, 8.8] deg
- Mass-light Delta East: -0.020 [-0.052, 0.002] arcsec
- Mass-light Delta North: 0.008 [-0.010, 0.028] arcsec
- Mass-light |Delta r|: 0.037 [0.017, 0.061] arcsec
- Lens-light circular map R50 / θ_E: 0.678 [0.671, 0.704]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.218 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.226 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.006
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.473; M=296870415291.05 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.478; mean kappa=1.000
- Effective EPL density slope γ': 1.885
- Effective EPL axis ratio q: 0.740
- Effective EPL image PA: 178.4 deg
- Effective EPL sky PA: 88.4 deg E of N
- Lens-light shape at θ_E: q=0.809, image PA=175.5 deg, sky PA=85.5 deg E of N
- Effective EPL mismatch: 0.062; robust soft-L1 cost/pixel=0.003
- Fixed→free EPL centre release: Δmismatch=0.001 (0.022 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 1.187 arcsec; Δθ_E/θ_E=-0.026
- Effective EPL fit annulus: 0.609–1.827 arcsec
- Free-centre EPL diagnostic: q=0.738, γ'=1.884, PA=178.3 deg; |ΔC| from reference/κ peak=0.024/0.013 arcsec
- Fixed/free EPL sensitivity: Δq=-0.002, |ΔPA|=0.1 deg, Δγ'=-0.001
- Radial mass q (inner / Einstein / outer): 0.813 / 0.769 / 0.686
- Radial mass γ' (inner / Einstein / outer): 1.986 / 1.925 / 2.009
- Radial mass PA twist inner-to-outer (all annular fits): 6.8 deg
- Radial mass PA twist inner-to-outer (fit-valid): 6.8 deg; reliable fractions inner/Einstein/outer=1.000/1.000/0.500
- Isodensity shape near θ_E: q=0.803, PA=178.8 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.048, free-centre drift=0.041 arcsec, fixed-centre m1=0.040, recentered m3/m4=0.022/0.025
- Isodensity PA twist across valid contour span: 1.0 deg over 0.200–1.406 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(-0.004, 0.024) arcsec; |Delta r|=0.024 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(0.004, 0.024) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.006, 0.160) arcsec; |Δr|=0.161 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(-0.008, 0.011) arcsec; reference→reconstructed drift=0.029 arcsec
- Source circular-aperture map R50: 0.239 arcsec / 1.442 kpc
- Lens-light circular map R50: 0.843 arcsec / 3.176 kpc; R50/θ_E=0.692

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
