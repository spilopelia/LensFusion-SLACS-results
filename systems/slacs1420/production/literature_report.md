# slacs1420 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 96
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 96
- Reviewed primary ER members: 94

## Physical solution mode

- Automatic primary mode: `er01`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0030_sample0000`
- Final representative: `run0030_sample0000`

### Final reviewed ER-mode support

- `er00`: N=6, median θ_E=0.895 arcsec, median source circular R50=0.228 arcsec
- `er01`: N=94, median θ_E=1.053 arcsec, median source circular R50=0.148 arcsec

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

- Einstein radius from mean convergence: 1.053 [1.048, 1.059] arcsec
- Circularized Einstein mass: log10(M/Msun)=10.608 [10.604, 10.613]
- Tangential critical-curve area-equivalent Einstein radius: 1.058 [1.051, 1.065] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=10.619 [10.612, 10.626]
- Mean kappa inside selected critical curve: 1.014 [1.009, 1.025]
- Effective EPL density slope gamma': 1.989 [1.910, 2.105]
- Effective EPL axis ratio q: 0.598 [0.553, 0.652]
- Effective mass sky PA [deg E of N]: 112.2 [108.9, 113.6]
- Lens-light q at θ_E: 0.499 [0.498, 0.500]
- Mass-light |Delta PA|: 1.3 [0.3, 4.0] deg
- Mass-light Delta East: -0.044 [-0.078, -0.012] arcsec
- Mass-light Delta North: 0.023 [-0.002, 0.039] arcsec
- Mass-light |Delta r|: 0.053 [0.031, 0.100] arcsec
- Lens-light circular map R50 / θ_E: 0.854 [0.848, 0.859]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.049 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.056 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.007
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=10.605; M=40281350419.95 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=10.616; mean kappa=1.010
- Effective EPL density slope γ': 1.913
- Effective EPL axis ratio q: 0.580
- Effective EPL image PA: 21.6 deg
- Effective EPL sky PA: 111.6 deg E of N
- Lens-light shape at θ_E: q=0.498, image PA=22.0 deg, sky PA=112.0 deg E of N
- Effective EPL mismatch: 0.109; robust soft-L1 cost/pixel=0.009
- Fixed→free EPL centre release: Δmismatch=0.005 (0.045 fractional); Δrobust-cost=0.001
- Einstein radius implied by free EPL normalization: 1.033 arcsec; Δθ_E/θ_E=-0.016
- Effective EPL fit annulus: 0.524–1.573 arcsec
- Free-centre EPL diagnostic: q=0.585, γ'=1.915, PA=21.1 deg; |ΔC| from reference/κ peak=0.068/0.018 arcsec
- Fixed/free EPL sensitivity: Δq=0.005, |ΔPA|=0.5 deg, Δγ'=0.001
- Radial mass q (inner / Einstein / outer): 0.454 / 0.644 / 0.623
- Radial mass γ' (inner / Einstein / outer): 1.821 / 1.929 / 2.377
- Radial mass PA twist inner-to-outer (all annular fits): 4.3 deg
- Radial mass PA twist inner-to-outer (fit-valid): 4.3 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.579, PA=24.1 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.116, free-centre drift=0.051 arcsec, fixed-centre m1=0.047, recentered m3/m4=0.022/0.114
- Isodensity PA twist across valid contour span: 4.5 deg over 0.198–1.528 θ_E
- Arc azimuthal coverage near θ_E: 0.917
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.054, 0.042) arcsec; |Delta r|=0.068 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.054, 0.042) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(-0.055, 0.094) arcsec; |Δr|=0.109 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(-0.002, 0.024) arcsec; reference→reconstructed drift=0.022 arcsec
- Source circular-aperture map R50: 0.127 arcsec / 0.830 kpc
- Lens-light circular map R50: 0.901 arcsec / 1.129 kpc; R50/θ_E=0.859

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
