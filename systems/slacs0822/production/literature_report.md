# slacs0822 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 100
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 100
- Reviewed primary ER members: 48

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: 1.000–1.350 arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0072_sample0000`
- Final representative: `run0009_sample0000`

### Final reviewed ER-mode support

- `er00`: N=6, median θ_E=1.114 arcsec, median source circular R50=0.213 arcsec
- `er01`: N=48, median θ_E=1.193 arcsec, median source circular R50=0.253 arcsec
- `er02`: N=46, median θ_E=1.455 arcsec, median source circular R50=0.132 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_sparse`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 48; bright: 46; faint: 2
- Post-PSF diagnostic valid: 48
- Inner-profile valid: 48
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.193 [1.100, 1.268] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.407 [11.337, 11.460]
- Tangential critical-curve area-equivalent Einstein radius: 1.213 [1.111, 1.294] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.421 [11.345, 11.476]
- Mean kappa inside selected critical curve: 0.998 [0.995, 1.001]
- Effective EPL density slope gamma': 1.770 [1.697, 1.902]
- Effective EPL axis ratio q: 0.711 [0.628, 0.828]
- Effective mass sky PA [deg E of N]: 94.0 [72.2, 104.4]
- Lens-light q at θ_E: 0.797 [0.793, 0.801]
- Mass-light |Delta PA|: 17.1 [3.9, 27.1] deg
- Mass-light Delta East: -0.064 [-0.097, -0.024] arcsec
- Mass-light Delta North: 0.014 [-0.020, 0.049] arcsec
- Mass-light |Delta r|: 0.070 [0.048, 0.110] arcsec
- Lens-light circular map R50 / θ_E: 0.773 [0.730, 0.833]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.203 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.212 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.008
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.414; M=259711734467.94 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.421; mean kappa=0.999
- Effective EPL density slope γ': 1.888
- Effective EPL axis ratio q: 0.808
- Effective EPL image PA: 13.3 deg
- Effective EPL sky PA: 103.3 deg E of N
- Lens-light shape at θ_E: q=0.798, image PA=172.8 deg, sky PA=82.8 deg E of N
- Effective EPL mismatch: 0.081; robust soft-L1 cost/pixel=0.005
- Fixed→free EPL centre release: Δmismatch=0.008 (0.095 fractional); Δrobust-cost=0.001
- Einstein radius implied by free EPL normalization: 1.327 arcsec; Δθ_E/θ_E=0.103
- Effective EPL fit annulus: 0.601–1.804 arcsec
- Free-centre EPL diagnostic: q=0.811, γ'=1.888, PA=12.7 deg; |ΔC| from reference/κ peak=0.063/0.033 arcsec
- Fixed/free EPL sensitivity: Δq=0.003, |ΔPA|=0.6 deg, Δγ'=-0.000
- Radial mass q (inner / Einstein / outer): 0.796 / 0.841 / 0.818
- Radial mass γ' (inner / Einstein / outer): 1.651 / 1.858 / 2.637
- Radial mass PA twist inner-to-outer (all annular fits): 12.6 deg
- Radial mass PA twist inner-to-outer (fit-valid): 12.6 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.850, PA=17.0 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.063, free-centre drift=0.033 arcsec, fixed-centre m1=0.031, recentered m3/m4=0.023/0.042
- Isodensity PA twist across valid contour span: 11.8 deg over 0.197–1.813 θ_E
- Arc azimuthal coverage near θ_E: 0.694
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.063, -0.001) arcsec; |Delta r|=0.063 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.063, -0.001) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.273, 0.017) arcsec; |Δr|=0.273 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.025, 0.008) arcsec; reference→reconstructed drift=0.038 arcsec
- Source circular-aperture map R50: 0.223 arcsec / 1.530 kpc
- Lens-light circular map R50: 0.923 arcsec / 3.622 kpc; R50/θ_E=0.767

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
