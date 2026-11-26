# slacs1250 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 77
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 77
- Reviewed primary ER members: 98

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0031_sample0000`
- Final representative: `run0017_sample0000`

### Final reviewed ER-mode support

- `er00`: N=2, median θ_E=1.188 arcsec, median source circular R50=0.329 arcsec
- `er01`: N=98, median θ_E=1.254 arcsec, median source circular R50=0.334 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 98; bright: 77; faint: 21
- Post-PSF diagnostic valid: 98
- Inner-profile valid: 98
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.254 [1.227, 1.350] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.362 [11.343, 11.426]
- Tangential critical-curve area-equivalent Einstein radius: 1.273 [1.244, 1.423] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.375 [11.354, 11.469]
- Mean kappa inside selected critical curve: 0.997 [0.989, 1.002]
- Effective EPL density slope gamma': 1.521 [1.445, 1.616]
- Effective EPL axis ratio q: 0.812 [0.674, 0.884]
- Effective mass sky PA [deg E of N]: 82.8 [65.2, 96.6]
- Lens-light q at θ_E: 0.916 [0.916, 0.916]
- Mass-light |Delta PA|: 16.1 [5.0, 34.4] deg
- Mass-light Delta East: -0.103 [-0.144, -0.052] arcsec
- Mass-light Delta North: 0.019 [-0.056, 0.093] arcsec
- Mass-light |Delta r|: 0.121 [0.076, 0.179] arcsec
- Lens-light circular map R50 / θ_E: 0.854 [0.790, 0.874]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.236 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.247 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.009
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.349; M=223490058072.11 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.356; mean kappa=0.997
- Effective EPL density slope γ': 1.453
- Effective EPL axis ratio q: 0.893
- Effective EPL image PA: 152.2 deg
- Effective EPL sky PA: 62.2 deg E of N
- Lens-light shape at θ_E: q=0.916, image PA=5.5 deg, sky PA=95.5 deg E of N
- Effective EPL mismatch: 0.081; robust soft-L1 cost/pixel=0.005
- Fixed→free EPL centre release: Δmismatch=0.005 (0.058 fractional); Δrobust-cost=0.001
- Einstein radius implied by free EPL normalization: 0.899 arcsec; Δθ_E/θ_E=-0.272
- Effective EPL fit annulus: 0.618–1.853 arcsec
- Free-centre EPL diagnostic: q=0.890, γ'=1.452, PA=149.3 deg; |ΔC| from reference/κ peak=0.095/0.094 arcsec
- Fixed/free EPL sensitivity: Δq=-0.003, |ΔPA|=2.8 deg, Δγ'=-0.001
- Radial mass q (inner / Einstein / outer): 0.847 / 0.896 / 0.824
- Radial mass γ' (inner / Einstein / outer): 1.667 / 1.478 / 1.855
- Radial mass PA twist inner-to-outer (all annular fits): 27.2 deg
- Radial mass PA twist inner-to-outer (fit-valid): 27.2 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.885, PA=142.8 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.128, free-centre drift=0.058 arcsec, fixed-centre m1=0.054, recentered m3/m4=0.050/0.014
- Isodensity PA twist across valid contour span: 2.1 deg over 0.184–2.019 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.095, 0.011) arcsec; |Delta r|=0.095 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.095, 0.011) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.024, -0.165) arcsec; |Δr|=0.167 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.043, -0.009) arcsec; reference→reconstructed drift=0.043 arcsec
- Source circular-aperture map R50: 0.264 arcsec / 2.032 kpc
- Lens-light circular map R50: 1.077 arcsec / 4.111 kpc; R50/θ_E=0.872

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
