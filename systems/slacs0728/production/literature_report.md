# slacs0728 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 100
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 100
- Reviewed primary ER members: 98

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er00`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0095_sample0000`
- Final representative: `run0095_sample0000`

### Final reviewed ER-mode support

- `er00`: N=98, median θ_E=1.230 arcsec, median source circular R50=0.261 arcsec
- `er01`: N=2, median θ_E=1.244 arcsec, median source circular R50=0.272 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 98; bright: 86; faint: 12
- Post-PSF diagnostic valid: 98
- Inner-profile valid: 98
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.230 [1.154, 1.345] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.307 [11.251, 11.384]
- Tangential critical-curve area-equivalent Einstein radius: 1.240 [1.178, 1.358] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.313 [11.269, 11.391]
- Mean kappa inside selected critical curve: 0.999 [0.996, 1.002]
- Effective EPL density slope gamma': 1.868 [1.743, 1.962]
- Effective EPL axis ratio q: 0.772 [0.646, 0.820]
- Effective mass sky PA [deg E of N]: 68.7 [22.3, 75.2]
- Lens-light q at θ_E: 0.736 [0.736, 0.737]
- Mass-light |Delta PA|: 5.9 [1.6, 46.8] deg
- Mass-light Delta East: -0.052 [-0.101, -0.012] arcsec
- Mass-light Delta North: 0.046 [0.022, 0.075] arcsec
- Mass-light |Delta r|: 0.077 [0.052, 0.122] arcsec
- Lens-light circular map R50 / θ_E: 0.720 [0.653, 0.770]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.146 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.166 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.018
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.245; M=175747346764.60 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.259; mean kappa=0.998
- Effective EPL density slope γ': 1.814
- Effective EPL axis ratio q: 0.665
- Effective EPL image PA: 164.1 deg
- Effective EPL sky PA: 74.1 deg E of N
- Lens-light shape at θ_E: q=0.736, image PA=158.0 deg, sky PA=68.0 deg E of N
- Effective EPL mismatch: 0.079; robust soft-L1 cost/pixel=0.005
- Fixed→free EPL centre release: Δmismatch=0.017 (0.221 fractional); Δrobust-cost=0.002
- Einstein radius implied by free EPL normalization: 1.173 arcsec; Δθ_E/θ_E=0.024
- Effective EPL fit annulus: 0.573–1.719 arcsec
- Free-centre EPL diagnostic: q=0.662, γ'=1.811, PA=163.8 deg; |ΔC| from reference/κ peak=0.083/0.018 arcsec
- Fixed/free EPL sensitivity: Δq=-0.003, |ΔPA|=0.3 deg, Δγ'=-0.003
- Radial mass q (inner / Einstein / outer): 0.766 / 0.680 / 0.651
- Radial mass γ' (inner / Einstein / outer): 1.701 / 1.813 / 2.287
- Radial mass PA twist inner-to-outer (all annular fits): 2.6 deg
- Radial mass PA twist inner-to-outer (fit-valid): 2.6 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.685, PA=164.4 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.061, free-centre drift=0.050 arcsec, fixed-centre m1=0.042, recentered m3/m4=0.030/0.041
- Isodensity PA twist across valid contour span: 2.8 deg over 0.199–1.633 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.061, 0.055) arcsec; |Delta r|=0.083 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.061, 0.055) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.132, -0.178) arcsec; |Δr|=0.222 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.020, -0.002) arcsec; reference→reconstructed drift=0.051 arcsec
- Source circular-aperture map R50: 0.263 arcsec / 1.920 kpc
- Lens-light circular map R50: 0.888 arcsec / 3.094 kpc; R50/θ_E=0.775

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
