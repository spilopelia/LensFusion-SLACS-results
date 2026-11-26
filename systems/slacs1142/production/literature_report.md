# slacs1142 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 99
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 99
- Reviewed primary ER members: 99

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er00`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0079_sample0000`
- Final representative: `run0079_sample0000`

### Final reviewed ER-mode support

- `er00`: N=99, median θ_E=0.928 arcsec, median source circular R50=0.152 arcsec
- `er01`: N=1, median θ_E=1.180 arcsec, median source circular R50=0.267 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `single_phenotype`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 99; bright: 99; faint: 0
- Post-PSF diagnostic valid: 99
- Inner-profile valid: 99
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 0.928 [0.911, 0.947] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.186 [11.169, 11.203]
- Tangential critical-curve area-equivalent Einstein radius: 0.951 [0.933, 0.968] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.204 [11.187, 11.217]
- Mean kappa inside selected critical curve: 0.992 [0.985, 0.995]
- Effective EPL density slope gamma': 1.817 [1.741, 1.930]
- Effective EPL axis ratio q: 0.717 [0.668, 0.765]
- Effective mass sky PA [deg E of N]: 78.9 [75.1, 82.6]
- Lens-light q at θ_E: 0.925 [0.924, 0.927]
- Mass-light |Delta PA|: 22.6 [19.0, 27.5] deg
- Mass-light Delta East: -0.035 [-0.050, -0.017] arcsec
- Mass-light Delta North: -0.032 [-0.047, -0.015] arcsec
- Mass-light |Delta r|: 0.049 [0.035, 0.070] arcsec
- Lens-light circular map R50 / θ_E: 0.965 [0.942, 0.980]

## Representative sample diagnostics

- Einstein radius from mean convergence: 0.946 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 0.957 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.012
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.202; M=159290492186.45 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.210; mean kappa=0.995
- Effective EPL density slope γ': 1.802
- Effective EPL axis ratio q: 0.733
- Effective EPL image PA: 167.4 deg
- Effective EPL sky PA: 77.4 deg E of N
- Lens-light shape at θ_E: q=0.924, image PA=10.9 deg, sky PA=100.9 deg E of N
- Effective EPL mismatch: 0.064; robust soft-L1 cost/pixel=0.004
- Fixed→free EPL centre release: Δmismatch=0.006 (0.092 fractional); Δrobust-cost=0.001
- Einstein radius implied by free EPL normalization: 0.952 arcsec; Δθ_E/θ_E=0.006
- Effective EPL fit annulus: 0.473–1.419 arcsec
- Free-centre EPL diagnostic: q=0.733, γ'=1.798, PA=167.9 deg; |ΔC| from reference/κ peak=0.043/0.038 arcsec
- Fixed/free EPL sensitivity: Δq=0.000, |ΔPA|=0.4 deg, Δγ'=-0.003
- Radial mass q (inner / Einstein / outer): 0.937 / 0.779 / 0.678
- Radial mass γ' (inner / Einstein / outer): 1.833 / 1.782 / 2.166
- Radial mass PA twist inner-to-outer (all annular fits): 50.2 deg
- Radial mass PA twist inner-to-outer (fit-valid): 50.2 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.798, PA=0.0 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.065, free-centre drift=0.013 arcsec, fixed-centre m1=0.016, recentered m3/m4=0.029/0.011
- Isodensity PA twist across valid contour span: 39.6 deg over 0.190–1.828 θ_E
- Arc azimuthal coverage near θ_E: 0.875
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.025, -0.036) arcsec; |Delta r|=0.043 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.025, -0.036) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(-0.238, -0.404) arcsec; |Δr|=0.468 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.040, -0.002) arcsec; reference→reconstructed drift=0.035 arcsec
- Source circular-aperture map R50: 0.156 arcsec / 0.986 kpc
- Lens-light circular map R50: 0.892 arcsec / 3.291 kpc; R50/θ_E=0.943

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
