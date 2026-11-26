# slacs1023 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 96
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 96
- Reviewed primary ER members: 41

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er00`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: 1.300–1.450 arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0064_sample0000`
- Final representative: `run0064_sample0000`

### Final reviewed ER-mode support

- `er00`: N=41, median θ_E=1.408 arcsec, median source circular R50=0.180 arcsec
- `er01`: N=59, median θ_E=1.515 arcsec, median source circular R50=0.192 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 41; bright: 10; faint: 31
- Post-PSF diagnostic valid: 41
- Inner-profile valid: 41
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.408 [1.399, 1.416] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.381 [11.375, 11.386]
- Tangential critical-curve area-equivalent Einstein radius: 1.418 [1.406, 1.435] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.387 [11.379, 11.396]
- Mean kappa inside selected critical curve: 0.998 [0.996, 1.000]
- Effective EPL density slope gamma': 1.657 [1.596, 1.742]
- Effective EPL axis ratio q: 0.852 [0.832, 0.877]
- Effective mass sky PA [deg E of N]: 165.8 [158.8, 173.2]
- Lens-light q at θ_E: 0.857 [0.856, 0.857]
- Mass-light |Delta PA|: 5.5 [1.1, 11.9] deg
- Mass-light Delta East: -0.067 [-0.113, -0.022] arcsec
- Mass-light Delta North: -0.017 [-0.045, 0.013] arcsec
- Mass-light |Delta r|: 0.074 [0.046, 0.125] arcsec
- Lens-light circular map R50 / θ_E: 0.748 [0.743, 0.753]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.412 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.418 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.004
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.384; M=241977228286.68 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.387; mean kappa=1.000
- Effective EPL density slope γ': 1.783
- Effective EPL axis ratio q: 0.838
- Effective EPL image PA: 75.0 deg
- Effective EPL sky PA: 165.0 deg E of N
- Lens-light shape at θ_E: q=0.857, image PA=75.6 deg, sky PA=165.6 deg E of N
- Effective EPL mismatch: 0.066; robust soft-L1 cost/pixel=0.004
- Fixed→free EPL centre release: Δmismatch=0.013 (0.196 fractional); Δrobust-cost=0.001
- Einstein radius implied by free EPL normalization: 1.384 arcsec; Δθ_E/θ_E=-0.020
- Effective EPL fit annulus: 0.706–2.119 arcsec
- Free-centre EPL diagnostic: q=0.833, γ'=1.783, PA=75.7 deg; |ΔC| from reference/κ peak=0.087/0.079 arcsec
- Fixed/free EPL sensitivity: Δq=-0.006, |ΔPA|=0.7 deg, Δγ'=-0.000
- Radial mass q (inner / Einstein / outer): 0.888 / 0.855 / 0.829
- Radial mass γ' (inner / Einstein / outer): 1.682 / 1.773 / 2.725
- Radial mass PA twist inner-to-outer (all annular fits): 2.9 deg
- Radial mass PA twist inner-to-outer (fit-valid): 2.9 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.847, PA=72.9 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.059, free-centre drift=0.033 arcsec, fixed-centre m1=0.023, recentered m3/m4=0.031/0.028
- Isodensity PA twist across valid contour span: 5.2 deg over 0.199–2.001 θ_E
- Arc azimuthal coverage near θ_E: 0.944
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.087, -0.012) arcsec; |Delta r|=0.087 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.087, -0.012) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.053, 0.134) arcsec; |Δr|=0.144 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.001, -0.019) arcsec; reference→reconstructed drift=0.036 arcsec
- Source circular-aperture map R50: 0.182 arcsec / 1.335 kpc
- Lens-light circular map R50: 1.056 arcsec / 3.468 kpc; R50/θ_E=0.748

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
