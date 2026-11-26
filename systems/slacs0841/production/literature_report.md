# slacs0841 production report

Review status: **auto_confident**

## Reconstruction selection

- Generated: 100
- Hard-valid: 70
- Legacy automatic accepted: 69
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 69
- Reviewed primary ER members: 70

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er00`
- Reviewed primary ER selection: `automatic_mode`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0060_sample0000`
- Final representative: `run0060_sample0000`

### Final reviewed ER-mode support

- `er00`: N=70, median θ_E=1.468 arcsec, median source circular R50=0.138 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 70; bright: 13; faint: 57
- Post-PSF diagnostic valid: 70
- Inner-profile valid: 70
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.468 [1.337, 1.655] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.172 [11.091, 11.277]
- Tangential critical-curve area-equivalent Einstein radius: 1.535 [1.370, 1.657] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.219 [11.124, 11.280]
- Mean kappa inside selected critical curve: 1.021 [0.999, 1.037]
- Effective EPL density slope gamma': 1.839 [1.665, 2.058]
- Effective EPL axis ratio q: 0.744 [0.672, 0.840]
- Effective mass sky PA [deg E of N]: 91.4 [81.7, 105.6]
- Lens-light q at θ_E: 0.678 [0.641, 0.700]
- Mass-light |Delta PA|: 8.8 [1.5, 23.7] deg
- Mass-light Delta East: -0.020 [-0.084, 0.042] arcsec
- Mass-light Delta North: -0.002 [-0.061, 0.044] arcsec
- Mass-light |Delta r|: 0.063 [0.027, 0.105] arcsec
- Lens-light circular map R50 / θ_E: 0.738 [0.651, 0.811]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.509 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.537 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.019
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.196; M=157027409781.44 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.212; mean kappa=0.998
- Effective EPL density slope γ': 1.732
- Effective EPL axis ratio q: 0.787
- Effective EPL image PA: 172.7 deg
- Effective EPL sky PA: 82.7 deg E of N
- Lens-light shape at θ_E: q=0.670, image PA=1.8 deg, sky PA=91.8 deg E of N
- Effective EPL mismatch: 0.117; robust soft-L1 cost/pixel=0.007
- Fixed→free EPL centre release: Δmismatch=0.002 (0.018 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 1.507 arcsec; Δθ_E/θ_E=-0.001
- Effective EPL fit annulus: 0.754–2.263 arcsec
- Free-centre EPL diagnostic: q=0.784, γ'=1.737, PA=172.7 deg; |ΔC| from reference/κ peak=0.058/0.108 arcsec
- Fixed/free EPL sensitivity: Δq=-0.003, |ΔPA|=0.0 deg, Δγ'=0.005
- Radial mass q (inner / Einstein / outer): 0.762 / 0.761 / unavailable
- Radial mass γ' (inner / Einstein / outer): 1.724 / 1.575 / unavailable
- Radial mass PA twist inner-to-outer (all annular fits): unavailable deg
- Radial mass PA twist inner-to-outer (fit-valid): unavailable deg; reliable fractions inner/Einstein/outer=1.000/1.000/0.000
- Isodensity shape near θ_E: q=0.787, PA=172.5 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.104, free-centre drift=0.016 arcsec, fixed-centre m1=0.021, recentered m3/m4=0.037/0.047
- Isodensity PA twist across valid contour span: 2.4 deg over 0.189–1.428 θ_E
- Arc azimuthal coverage near θ_E: 0.139
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(-0.058, 0.001) arcsec; |Delta r|=0.058 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(0.058, 0.001) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.223, 0.100) arcsec; |Δr|=0.244 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.005, 0.000) arcsec; reference→reconstructed drift=0.035 arcsec
- Source circular-aperture map R50: 0.020 arcsec / 0.142 kpc
- Lens-light circular map R50: 1.080 arcsec / 2.343 kpc; R50/θ_E=0.716

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
