# slacs0008 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 96
- Legacy automatic accepted: 96
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 96
- Reviewed primary ER members: 9

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er00`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: 1.104–1.322 arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0070_sample0000`
- Final representative: `run0038_sample0000`

### Final reviewed ER-mode support

- `er00`: N=9, median θ_E=1.189 arcsec, median source circular R50=0.387 arcsec
- `er01`: N=87, median θ_E=1.723 arcsec, median source circular R50=0.268 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `single_phenotype`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 9; bright: 9; faint: 0
- Post-PSF diagnostic valid: 9
- Inner-profile valid: 9
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.189 [1.175, 1.258] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.583 [11.573, 11.632]
- Tangential critical-curve area-equivalent Einstein radius: 1.346 [1.210, 1.398] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.686 [11.597, 11.710]
- Mean kappa inside selected critical curve: 0.995 [0.988, 1.000]
- Effective EPL density slope gamma': 1.600 [1.417, 1.642]
- Effective EPL axis ratio q: 0.783 [0.751, 0.850]
- Effective mass sky PA [deg E of N]: 39.8 [13.3, 56.3]
- Lens-light q at θ_E: 0.845 [0.845, 0.846]
- Mass-light |Delta PA|: 19.9 [8.0, 26.7] deg
- Mass-light Delta East: -0.157 [-0.316, -0.029] arcsec
- Mass-light Delta North: -0.159 [-0.233, 0.010] arcsec
- Mass-light |Delta r|: 0.235 [0.072, 0.427] arcsec
- Lens-light circular map R50 / θ_E: 0.890 [0.813, 0.899]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.213 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.227 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.011
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.601; M=398676138186.44 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.610; mean kappa=0.999
- Effective EPL density slope γ': 1.549
- Effective EPL axis ratio q: 0.790
- Effective EPL image PA: 129.6 deg
- Effective EPL sky PA: 39.6 deg E of N
- Lens-light shape at θ_E: q=0.845, image PA=121.8 deg, sky PA=31.8 deg E of N
- Effective EPL mismatch: 0.059; robust soft-L1 cost/pixel=0.003
- Fixed→free EPL centre release: Δmismatch=0.001 (0.024 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 1.041 arcsec; Δθ_E/θ_E=-0.142
- Effective EPL fit annulus: 0.607–1.820 arcsec
- Free-centre EPL diagnostic: q=0.792, γ'=1.549, PA=129.3 deg; |ΔC| from reference/κ peak=0.039/0.120 arcsec
- Fixed/free EPL sensitivity: Δq=0.002, |ΔPA|=0.3 deg, Δγ'=0.001
- Radial mass q (inner / Einstein / outer): 0.805 / 0.775 / 0.927
- Radial mass γ' (inner / Einstein / outer): 1.528 / 1.567 / 1.868
- Radial mass PA twist inner-to-outer (all annular fits): 11.5 deg
- Radial mass PA twist inner-to-outer (fit-valid): 11.5 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.793, PA=120.6 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.094, free-centre drift=0.021 arcsec, fixed-centre m1=0.026, recentered m3/m4=0.065/0.060
- Isodensity PA twist across valid contour span: 39.8 deg over 0.202–2.176 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.028, -0.027) arcsec; |Delta r|=0.039 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.028, -0.027) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.339, -0.155) arcsec; |Δr|=0.372 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.052, 0.018) arcsec; reference→reconstructed drift=0.038 arcsec
- Source circular-aperture map R50: 0.365 arcsec / 3.103 kpc
- Lens-light circular map R50: 1.016 arcsec / 5.953 kpc; R50/θ_E=0.838

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
