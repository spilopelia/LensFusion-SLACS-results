# slacs1430 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 99
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 99
- Reviewed primary ER members: 90

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0076_sample0000`
- Final representative: `run0076_sample0000`

### Final reviewed ER-mode support

- `er00`: N=10, median θ_E=1.458 arcsec, median source circular R50=0.304 arcsec
- `er01`: N=90, median θ_E=1.461 arcsec, median source circular R50=0.307 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 90; bright: 50; faint: 40
- Post-PSF diagnostic valid: 90
- Inner-profile valid: 90
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.461 [1.455, 1.466] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.713 [11.710, 11.716]
- Tangential critical-curve area-equivalent Einstein radius: 1.512 [1.498, 1.528] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.736 [11.729, 11.745]
- Mean kappa inside selected critical curve: 0.985 [0.983, 0.988]
- Effective EPL density slope gamma': 1.500 [1.451, 1.567]
- Effective EPL axis ratio q: 0.719 [0.692, 0.754]
- Effective mass sky PA [deg E of N]: 116.9 [114.1, 119.6]
- Lens-light q at θ_E: 0.826 [0.826, 0.826]
- Mass-light |Delta PA|: 8.2 [5.5, 11.0] deg
- Mass-light Delta East: -0.092 [-0.127, -0.064] arcsec
- Mass-light Delta North: 0.056 [0.036, 0.077] arcsec
- Mass-light |Delta r|: 0.104 [0.080, 0.143] arcsec
- Lens-light circular map R50 / θ_E: 0.843 [0.836, 0.848]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.461 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.516 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.037
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.713; M=516333690061.48 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.738; mean kappa=0.984
- Effective EPL density slope γ': 1.516
- Effective EPL axis ratio q: 0.699
- Effective EPL image PA: 26.8 deg
- Effective EPL sky PA: 116.8 deg E of N
- Lens-light shape at θ_E: q=0.826, image PA=35.1 deg, sky PA=125.1 deg E of N
- Effective EPL mismatch: 0.064; robust soft-L1 cost/pixel=0.004
- Fixed→free EPL centre release: Δmismatch=0.004 (0.065 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 1.124 arcsec; Δθ_E/θ_E=-0.231
- Effective EPL fit annulus: 0.730–2.191 arcsec
- Free-centre EPL diagnostic: q=0.703, γ'=1.515, PA=26.2 deg; |ΔC| from reference/κ peak=0.102/0.047 arcsec
- Fixed/free EPL sensitivity: Δq=0.004, |ΔPA|=0.5 deg, Δγ'=-0.001
- Radial mass q (inner / Einstein / outer): 0.841 / 0.711 / 0.628
- Radial mass γ' (inner / Einstein / outer): 1.549 / 1.510 / 1.940
- Radial mass PA twist inner-to-outer (all annular fits): 21.4 deg
- Radial mass PA twist inner-to-outer (fit-valid): 21.4 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.734, PA=25.0 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.112, free-centre drift=0.053 arcsec, fixed-centre m1=0.033, recentered m3/m4=0.083/0.036
- Isodensity PA twist across valid contour span: 61.4 deg over 0.199–1.836 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.087, 0.052) arcsec; |Delta r|=0.102 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.087, 0.052) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(-0.332, 0.196) arcsec; |Δr|=0.385 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(-0.020, 0.028) arcsec; reference→reconstructed drift=0.022 arcsec
- Source circular-aperture map R50: 0.315 arcsec / 2.126 kpc
- Lens-light circular map R50: 1.237 arcsec / 5.482 kpc; R50/θ_E=0.847

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
