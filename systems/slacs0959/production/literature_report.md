# slacs0959 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 99
- Legacy automatic accepted: 97
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 97
- Reviewed primary ER members: 87

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0061_sample0000`
- Final representative: `run0071_sample0000`

### Final reviewed ER-mode support

- `er00`: N=12, median θ_E=0.932 arcsec, median source circular R50=0.418 arcsec
- `er01`: N=87, median θ_E=0.967 arcsec, median source circular R50=0.376 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `single_phenotype`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 87; bright: 87; faint: 0
- Post-PSF diagnostic valid: 87
- Inner-profile valid: 87
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 0.967 [0.954, 0.988] arcsec
- Circularized Einstein mass: log10(M/Msun)=10.874 [10.862, 10.893]
- Tangential critical-curve area-equivalent Einstein radius: 0.996 [0.976, 1.023] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=10.900 [10.881, 10.926]
- Mean kappa inside selected critical curve: 1.002 [0.992, 1.010]
- Effective EPL density slope gamma': 1.526 [1.452, 1.620]
- Effective EPL axis ratio q: 0.667 [0.602, 0.756]
- Effective mass sky PA [deg E of N]: 62.2 [54.8, 74.3]
- Lens-light q at θ_E: 0.559 [0.550, 0.564]
- Mass-light |Delta PA|: 5.6 [1.5, 15.4] deg
- Mass-light Delta East: 0.010 [-0.056, 0.069] arcsec
- Mass-light Delta North: -0.227 [-0.330, -0.170] arcsec
- Mass-light |Delta r|: 0.249 [0.179, 0.334] arcsec
- Lens-light circular map R50 / θ_E: 0.953 [0.937, 0.976]

## Representative sample diagnostics

- Einstein radius from mean convergence: 0.964 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 0.986 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.022
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=10.872; M=74398349285.95 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=10.895; mean kappa=1.009
- Effective EPL density slope γ': 1.645
- Effective EPL axis ratio q: 0.686
- Effective EPL image PA: 150.0 deg
- Effective EPL sky PA: 60.0 deg E of N
- Lens-light shape at θ_E: q=0.560, image PA=149.2 deg, sky PA=59.2 deg E of N
- Effective EPL mismatch: 0.176; robust soft-L1 cost/pixel=0.021
- Fixed→free EPL centre release: Δmismatch=0.075 (0.425 fractional); Δrobust-cost=0.013
- Einstein radius implied by free EPL normalization: 0.634 arcsec; Δθ_E/θ_E=-0.343
- Effective EPL fit annulus: 0.482–1.447 arcsec
- Free-centre EPL diagnostic: q=0.579, γ'=1.655, PA=149.9 deg; |ΔC| from reference/κ peak=0.221/0.225 arcsec
- Fixed/free EPL sensitivity: Δq=-0.107, |ΔPA|=0.1 deg, Δγ'=0.009
- Radial mass q (inner / Einstein / outer): 0.705 / 0.627 / 0.633
- Radial mass γ' (inner / Einstein / outer): 2.353 / 1.704 / 1.795
- Radial mass PA twist inner-to-outer (all annular fits): 41.5 deg
- Radial mass PA twist inner-to-outer (fit-valid): 41.5 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.616, PA=153.3 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.147, free-centre drift=0.062 arcsec, fixed-centre m1=0.046, recentered m3/m4=0.164/0.053
- Isodensity PA twist across valid contour span: 6.8 deg over 0.329–2.191 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(-0.045, -0.216) arcsec; |Delta r|=0.221 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(0.045, -0.216) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.395, 0.429) arcsec; |Δr|=0.583 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.031, -0.021) arcsec; reference→reconstructed drift=0.018 arcsec
- Source circular-aperture map R50: 0.401 arcsec / 2.609 kpc
- Lens-light circular map R50: 0.927 arcsec / 2.160 kpc; R50/θ_E=0.961

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
