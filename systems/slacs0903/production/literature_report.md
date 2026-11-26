# slacs0903 production report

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
- Automatic representative: `run0004_sample0000`
- Final representative: `run0004_sample0000`

### Final reviewed ER-mode support

- `er00`: N=100, median θ_E=1.275 arcsec, median source circular R50=0.207 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 100; bright: 36; faint: 64
- Post-PSF diagnostic valid: 100
- Inner-profile valid: 100
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.275 [1.268, 1.284] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.661 [11.656, 11.667]
- Tangential critical-curve area-equivalent Einstein radius: 1.285 [1.277, 1.292] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.667 [11.661, 11.671]
- Mean kappa inside selected critical curve: 0.998 [0.997, 0.999]
- Effective EPL density slope gamma': 1.645 [1.579, 1.733]
- Effective EPL axis ratio q: 0.854 [0.829, 0.875]
- Effective mass sky PA [deg E of N]: 163.4 [159.1, 166.9]
- Lens-light q at θ_E: 0.882 [0.882, 0.883]
- Mass-light |Delta PA|: 15.0 [11.5, 19.3] deg
- Mass-light Delta East: -0.022 [-0.038, 0.005] arcsec
- Mass-light Delta North: 0.039 [0.009, 0.074] arcsec
- Mass-light |Delta r|: 0.049 [0.029, 0.080] arcsec
- Lens-light circular map R50 / θ_E: 0.777 [0.771, 0.784]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.277 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.288 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.009
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.662; M=458752204786.92 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.668; mean kappa=0.998
- Effective EPL density slope γ': 1.641
- Effective EPL axis ratio q: 0.873
- Effective EPL image PA: 71.5 deg
- Effective EPL sky PA: 161.5 deg E of N
- Lens-light shape at θ_E: q=0.882, image PA=88.3 deg, sky PA=178.3 deg E of N
- Effective EPL mismatch: 0.049; robust soft-L1 cost/pixel=0.002
- Fixed→free EPL centre release: Δmismatch=0.001 (0.012 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 1.086 arcsec; Δθ_E/θ_E=-0.149
- Effective EPL fit annulus: 0.638–1.915 arcsec
- Free-centre EPL diagnostic: q=0.873, γ'=1.640, PA=71.7 deg; |ΔC| from reference/κ peak=0.022/0.056 arcsec
- Fixed/free EPL sensitivity: Δq=0.000, |ΔPA|=0.2 deg, Δγ'=-0.000
- Radial mass q (inner / Einstein / outer): 0.958 / 0.848 / 0.843
- Radial mass γ' (inner / Einstein / outer): 1.717 / 1.640 / 2.012
- Radial mass PA twist inner-to-outer (all annular fits): 24.2 deg
- Radial mass PA twist inner-to-outer (fit-valid): 24.2 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.862, PA=75.5 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.063, free-centre drift=0.013 arcsec, fixed-centre m1=0.014, recentered m3/m4=0.023/0.041
- Isodensity PA twist across valid contour span: 32.7 deg over 0.198–1.815 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.006, 0.021) arcsec; |Delta r|=0.022 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.006, 0.021) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(-0.264, 0.168) arcsec; |Δr|=0.313 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.007, -0.002) arcsec; reference→reconstructed drift=0.048 arcsec
- Source circular-aperture map R50: 0.191 arcsec / 1.595 kpc
- Lens-light circular map R50: 0.989 arcsec / 5.717 kpc; R50/θ_E=0.775

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
