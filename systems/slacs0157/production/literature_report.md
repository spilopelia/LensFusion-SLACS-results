# slacs0157 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 98
- Legacy automatic accepted: 97
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 97
- Reviewed primary ER members: 34

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er00`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: 0.700–1.250 arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0042_sample0000`
- Final representative: `run0099_sample0000`

### Final reviewed ER-mode support

- `er00`: N=34, median θ_E=0.956 arcsec, median source circular R50=0.438 arcsec
- `er01`: N=64, median θ_E=1.432 arcsec, median source circular R50=0.396 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `single_phenotype`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 34; bright: 34; faint: 0
- Post-PSF diagnostic valid: 34
- Inner-profile valid: 34
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 0.956 [0.897, 1.013] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.591 [11.535, 11.640]
- Tangential critical-curve area-equivalent Einstein radius: 0.982 [0.912, 1.108] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.611 [11.547, 11.712]
- Mean kappa inside selected critical curve: 0.994 [0.986, 0.999]
- Effective EPL density slope gamma': 1.267 [1.197, 1.323]
- Effective EPL axis ratio q: 0.825 [0.711, 0.880]
- Effective mass sky PA [deg E of N]: 4.0 [-21.6, 45.9]
- Lens-light q at θ_E: 0.682 [0.680, 0.684]
- Mass-light |Delta PA|: 58.0 [24.3, 79.7] deg
- Mass-light Delta East: -0.010 [-0.083, 0.038] arcsec
- Mass-light Delta North: 0.033 [-0.026, 0.089] arcsec
- Mass-light |Delta r|: 0.081 [0.040, 0.145] arcsec
- Lens-light circular map R50 / θ_E: 0.983 [0.897, 1.045]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.000 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.005 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.005
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.630; M=426403661692.91 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.634; mean kappa=1.001
- Effective EPL density slope γ': 1.300
- Effective EPL axis ratio q: 0.840
- Effective EPL image PA: 101.7 deg
- Effective EPL sky PA: 11.7 deg E of N
- Lens-light shape at θ_E: q=0.680, image PA=158.7 deg, sky PA=68.7 deg E of N
- Effective EPL mismatch: 0.043; robust soft-L1 cost/pixel=0.002
- Fixed→free EPL centre release: Δmismatch=0.000 (0.007 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 0.521 arcsec; Δθ_E/θ_E=-0.480
- Effective EPL fit annulus: 0.500–1.501 arcsec
- Free-centre EPL diagnostic: q=0.842, γ'=1.301, PA=101.6 deg; |ΔC| from reference/κ peak=0.023/0.082 arcsec
- Fixed/free EPL sensitivity: Δq=0.001, |ΔPA|=0.1 deg, Δγ'=0.001
- Radial mass q (inner / Einstein / outer): 0.761 / 0.786 / 0.933
- Radial mass γ' (inner / Einstein / outer): 1.555 / 1.282 / 1.409
- Radial mass PA twist inner-to-outer (all annular fits): 66.3 deg
- Radial mass PA twist inner-to-outer (fit-valid): 66.3 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.793, PA=108.9 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.113, free-centre drift=0.027 arcsec, fixed-centre m1=0.020, recentered m3/m4=0.040/0.048
- Isodensity PA twist across valid contour span: 24.1 deg over 0.276–2.208 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.003, -0.022) arcsec; |Delta r|=0.023 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.003, -0.022) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(-0.486, -0.297) arcsec; |Δr|=0.570 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.005, -0.011) arcsec; reference→reconstructed drift=0.022 arcsec
- Source circular-aperture map R50: 0.403 arcsec / 3.255 kpc
- Lens-light circular map R50: 0.900 arcsec / 5.737 kpc; R50/θ_E=0.900

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
