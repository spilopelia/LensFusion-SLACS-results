# slacs1143 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 94
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 94
- Reviewed primary ER members: 93

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0087_sample0000`
- Final representative: `run0087_sample0000`

### Final reviewed ER-mode support

- `er00`: N=4, median θ_E=1.600 arcsec, median source circular R50=0.418 arcsec
- `er01`: N=93, median θ_E=1.647 arcsec, median source circular R50=0.442 arcsec
- `er02`: N=3, median θ_E=2.393 arcsec, median source circular R50=0.435 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_sparse`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 93; bright: 92; faint: 1
- Post-PSF diagnostic valid: 93
- Inner-profile valid: 93
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.647 [1.632, 1.675] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.285 [11.277, 11.299]
- Tangential critical-curve area-equivalent Einstein radius: 1.675 [1.649, 1.699] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.298 [11.284, 11.312]
- Mean kappa inside selected critical curve: 0.998 [0.995, 1.001]
- Effective EPL density slope gamma': 1.608 [1.570, 1.652]
- Effective EPL axis ratio q: 0.760 [0.721, 0.799]
- Effective mass sky PA [deg E of N]: 115.2 [110.2, 118.3]
- Lens-light q at θ_E: 0.792 [0.790, 0.794]
- Mass-light |Delta PA|: 9.8 [7.0, 15.2] deg
- Mass-light Delta East: -0.121 [-0.179, -0.068] arcsec
- Mass-light Delta North: 0.059 [0.026, 0.104] arcsec
- Mass-light |Delta r|: 0.147 [0.085, 0.202] arcsec
- Lens-light circular map R50 / θ_E: 0.958 [0.944, 0.969]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.646 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.667 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.013
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.284; M=192292022535.20 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.295; mean kappa=1.000
- Effective EPL density slope γ': 1.574
- Effective EPL axis ratio q: 0.715
- Effective EPL image PA: 26.1 deg
- Effective EPL sky PA: 116.1 deg E of N
- Lens-light shape at θ_E: q=0.792, image PA=35.3 deg, sky PA=125.3 deg E of N
- Effective EPL mismatch: 0.088; robust soft-L1 cost/pixel=0.006
- Fixed→free EPL centre release: Δmismatch=0.009 (0.098 fractional); Δrobust-cost=0.001
- Einstein radius implied by free EPL normalization: 1.387 arcsec; Δθ_E/θ_E=-0.157
- Effective EPL fit annulus: 0.823–2.469 arcsec
- Free-centre EPL diagnostic: q=0.730, γ'=1.582, PA=25.8 deg; |ΔC| from reference/κ peak=0.154/0.100 arcsec
- Fixed/free EPL sensitivity: Δq=0.014, |ΔPA|=0.4 deg, Δγ'=0.007
- Radial mass q (inner / Einstein / outer): 0.695 / 0.686 / 0.855
- Radial mass γ' (inner / Einstein / outer): 1.862 / 1.576 / 1.361
- Radial mass PA twist inner-to-outer (all annular fits): 29.4 deg
- Radial mass PA twist inner-to-outer (fit-valid): 29.4 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.687, PA=27.4 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.088, free-centre drift=0.060 arcsec, fixed-centre m1=0.023, recentered m3/m4=0.029/0.030
- Isodensity PA twist across valid contour span: 16.7 deg over 0.201–2.006 θ_E
- Arc azimuthal coverage near θ_E: 0.389
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.134, 0.076) arcsec; |Delta r|=0.154 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.134, 0.076) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(-0.774, -0.464) arcsec; |Δr|=0.903 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.024, 0.030) arcsec; reference→reconstructed drift=0.049 arcsec
- Source circular-aperture map R50: 0.396 arcsec / 2.199 kpc
- Lens-light circular map R50: 1.584 arcsec / 3.176 kpc; R50/θ_E=0.963

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
