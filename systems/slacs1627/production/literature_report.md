# slacs1627 production report

Review status: **auto_confident**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 100
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 100
- Reviewed primary ER members: 100

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er00`
- Reviewed primary ER selection: `automatic_mode`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0043_sample0000`
- Final representative: `run0043_sample0000`

### Final reviewed ER-mode support

- `er00`: N=100, median θ_E=1.217 arcsec, median source circular R50=0.153 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 100; bright: 67; faint: 33
- Post-PSF diagnostic valid: 100
- Inner-profile valid: 100
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.217 [1.213, 1.220] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.365 [11.362, 11.367]
- Tangential critical-curve area-equivalent Einstein radius: 1.221 [1.218, 1.224] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.368 [11.366, 11.370]
- Mean kappa inside selected critical curve: 1.000 [1.000, 1.001]
- Effective EPL density slope gamma': 1.895 [1.803, 1.994]
- Effective EPL axis ratio q: 0.875 [0.860, 0.888]
- Effective mass sky PA [deg E of N]: 5.8 [3.1, 8.1]
- Lens-light q at θ_E: 0.859 [0.859, 0.860]
- Mass-light |Delta PA|: 2.4 [0.6, 5.0] deg
- Mass-light Delta East: -0.033 [-0.046, -0.020] arcsec
- Mass-light Delta North: -0.010 [-0.020, 0.003] arcsec
- Mass-light |Delta r|: 0.036 [0.025, 0.048] arcsec
- Lens-light circular map R50 / θ_E: 0.749 [0.746, 0.753]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.219 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.221 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.002
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.366; M=232457473890.06 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.368; mean kappa=1.000
- Effective EPL density slope γ': 1.907
- Effective EPL axis ratio q: 0.881
- Effective EPL image PA: 97.8 deg
- Effective EPL sky PA: 7.8 deg E of N
- Lens-light shape at θ_E: q=0.859, image PA=98.2 deg, sky PA=8.2 deg E of N
- Effective EPL mismatch: 0.062; robust soft-L1 cost/pixel=0.003
- Fixed→free EPL centre release: Δmismatch=0.005 (0.082 fractional); Δrobust-cost=0.001
- Einstein radius implied by free EPL normalization: 1.272 arcsec; Δθ_E/θ_E=0.044
- Effective EPL fit annulus: 0.609–1.828 arcsec
- Free-centre EPL diagnostic: q=0.879, γ'=1.904, PA=97.5 deg; |ΔC| from reference/κ peak=0.043/0.037 arcsec
- Fixed/free EPL sensitivity: Δq=-0.001, |ΔPA|=0.3 deg, Δγ'=-0.003
- Radial mass q (inner / Einstein / outer): 0.760 / 0.866 / 0.905
- Radial mass γ' (inner / Einstein / outer): 1.789 / 1.894 / 2.416
- Radial mass PA twist inner-to-outer (all annular fits): 17.4 deg
- Radial mass PA twist inner-to-outer (fit-valid): 17.4 deg; reliable fractions inner/Einstein/outer=1.000/1.000/0.500
- Isodensity shape near θ_E: q=0.877, PA=87.4 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.049, free-centre drift=0.023 arcsec, fixed-centre m1=0.016, recentered m3/m4=0.019/0.023
- Isodensity PA twist across valid contour span: 11.3 deg over 0.196–1.806 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.042, -0.008) arcsec; |Delta r|=0.043 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.042, -0.008) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(-0.027, -0.108) arcsec; |Δr|=0.112 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(-0.014, 0.003) arcsec; reference→reconstructed drift=0.023 arcsec
- Source circular-aperture map R50: 0.141 arcsec / 0.907 kpc
- Lens-light circular map R50: 0.916 arcsec / 3.216 kpc; R50/θ_E=0.752

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
