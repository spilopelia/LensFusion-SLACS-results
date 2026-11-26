# slacs0737 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 97
- Legacy automatic accepted: 65
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 65
- Reviewed primary ER members: 61

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: 0.922–1.019 arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0094_sample0000`
- Final representative: `run0094_sample0000`

### Final reviewed ER-mode support

- `er00`: N=36, median θ_E=0.816 arcsec, median source circular R50=0.239 arcsec
- `er01`: N=61, median θ_E=0.973 arcsec, median source circular R50=0.111 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 61; bright: 49; faint: 12
- Post-PSF diagnostic valid: 61
- Inner-profile valid: 61
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 0.973 [0.965, 0.981] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.455 [11.448, 11.462]
- Tangential critical-curve area-equivalent Einstein radius: 0.998 [0.988, 1.007] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.471 [11.463, 11.477]
- Mean kappa inside selected critical curve: 0.986 [0.984, 0.991]
- Effective EPL density slope gamma': 1.868 [1.793, 1.967]
- Effective EPL axis ratio q: 0.712 [0.666, 0.737]
- Effective mass sky PA [deg E of N]: 98.3 [90.0, 100.5]
- Lens-light q at θ_E: 0.871 [0.871, 0.871]
- Mass-light |Delta PA|: 4.4 [2.2, 12.8] deg
- Mass-light Delta East: -0.024 [-0.068, -0.006] arcsec
- Mass-light Delta North: 0.023 [0.012, 0.032] arcsec
- Mass-light |Delta r|: 0.035 [0.019, 0.077] arcsec
- Lens-light circular map R50 / θ_E: 1.035 [1.026, 1.045]

## Representative sample diagnostics

- Einstein radius from mean convergence: 0.971 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 0.998 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.028
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.453; M=283795097066.60 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.471; mean kappa=0.986
- Effective EPL density slope γ': 1.813
- Effective EPL axis ratio q: 0.713
- Effective EPL image PA: 10.6 deg
- Effective EPL sky PA: 100.6 deg E of N
- Lens-light shape at θ_E: q=0.871, image PA=12.7 deg, sky PA=102.7 deg E of N
- Effective EPL mismatch: 0.082; robust soft-L1 cost/pixel=0.006
- Fixed→free EPL centre release: Δmismatch=0.002 (0.028 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 0.969 arcsec; Δθ_E/θ_E=-0.002
- Effective EPL fit annulus: 0.485–1.456 arcsec
- Free-centre EPL diagnostic: q=0.715, γ'=1.813, PA=10.1 deg; |ΔC| from reference/κ peak=0.030/0.007 arcsec
- Fixed/free EPL sensitivity: Δq=0.002, |ΔPA|=0.4 deg, Δγ'=0.000
- Radial mass q (inner / Einstein / outer): 0.878 / 0.772 / 0.547
- Radial mass γ' (inner / Einstein / outer): 1.743 / 1.742 / 2.179
- Radial mass PA twist inner-to-outer (all annular fits): 4.1 deg
- Radial mass PA twist inner-to-outer (fit-valid): 4.1 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.783, PA=11.6 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.079, free-centre drift=0.030 arcsec, fixed-centre m1=0.028, recentered m3/m4=0.023/0.030
- Isodensity PA twist across valid contour span: 7.9 deg over 0.196–1.702 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.018, 0.024) arcsec; |Delta r|=0.030 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.018, 0.024) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.021, 0.107) arcsec; |Δr|=0.109 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(-0.001, 0.010) arcsec; reference→reconstructed drift=0.040 arcsec
- Source circular-aperture map R50: 0.104 arcsec / 0.704 kpc
- Lens-light circular map R50: 1.009 arcsec / 4.866 kpc; R50/θ_E=1.040

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
