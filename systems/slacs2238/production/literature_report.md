# slacs2238 production report

Review status: **auto_confident**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 94
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 94
- Reviewed primary ER members: 94

## Physical solution mode

- Automatic primary mode: `er01`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `automatic_mode`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0091_sample0000`
- Final representative: `run0091_sample0000`

### Final reviewed ER-mode support

- `er00`: N=6, median θ_E=1.183 arcsec, median source circular R50=0.185 arcsec
- `er01`: N=94, median θ_E=1.256 arcsec, median source circular R50=0.129 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 94; bright: 72; faint: 22
- Post-PSF diagnostic valid: 94
- Inner-profile valid: 94
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.256 [1.253, 1.258] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.110 [11.108, 11.112]
- Tangential critical-curve area-equivalent Einstein radius: 1.265 [1.261, 1.269] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.116 [11.113, 11.119]
- Mean kappa inside selected critical curve: 0.999 [0.998, 1.000]
- Effective EPL density slope gamma': 1.973 [1.888, 2.077]
- Effective EPL axis ratio q: 0.784 [0.763, 0.802]
- Effective mass sky PA [deg E of N]: 134.2 [132.9, 135.7]
- Lens-light q at θ_E: 0.783 [0.783, 0.783]
- Mass-light |Delta PA|: 8.0 [6.5, 9.3] deg
- Mass-light Delta East: -0.014 [-0.028, 0.000] arcsec
- Mass-light Delta North: 0.008 [-0.008, 0.020] arcsec
- Mass-light |Delta r|: 0.022 [0.011, 0.036] arcsec
- Lens-light circular map R50 / θ_E: 0.742 [0.739, 0.746]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.258 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.269 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.009
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.112; M=129314799547.47 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.119; mean kappa=1.001
- Effective EPL density slope γ': 1.964
- Effective EPL axis ratio q: 0.775
- Effective EPL image PA: 44.9 deg
- Effective EPL sky PA: 134.9 deg E of N
- Lens-light shape at θ_E: q=0.783, image PA=52.2 deg, sky PA=142.2 deg E of N
- Effective EPL mismatch: 0.054; robust soft-L1 cost/pixel=0.003
- Fixed→free EPL centre release: Δmismatch=0.001 (0.012 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 1.340 arcsec; Δθ_E/θ_E=0.065
- Effective EPL fit annulus: 0.629–1.888 arcsec
- Free-centre EPL diagnostic: q=0.776, γ'=1.963, PA=44.9 deg; |ΔC| from reference/κ peak=0.016/0.040 arcsec
- Fixed/free EPL sensitivity: Δq=0.000, |ΔPA|=0.0 deg, Δγ'=-0.001
- Radial mass q (inner / Einstein / outer): 0.782 / 0.761 / unavailable
- Radial mass γ' (inner / Einstein / outer): 1.778 / 1.929 / unavailable
- Radial mass PA twist inner-to-outer (all annular fits): unavailable deg
- Radial mass PA twist inner-to-outer (fit-valid): unavailable deg; reliable fractions inner/Einstein/outer=1.000/1.000/0.000
- Isodensity shape near θ_E: q=0.776, PA=44.1 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.045, free-centre drift=0.032 arcsec, fixed-centre m1=0.028, recentered m3/m4=0.031/0.010
- Isodensity PA twist across valid contour span: 17.4 deg over 0.197–1.620 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.013, 0.010) arcsec; |Delta r|=0.016 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.013, 0.010) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(-0.100, 0.204) arcsec; |Δr|=0.227 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.007, 0.000) arcsec; reference→reconstructed drift=0.033 arcsec
- Source circular-aperture map R50: 0.129 arcsec / 0.955 kpc
- Lens-light circular map R50: 0.930 arcsec / 2.326 kpc; R50/θ_E=0.739

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
