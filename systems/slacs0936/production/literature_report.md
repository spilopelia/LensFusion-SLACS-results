# slacs0936 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 100
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 100
- Reviewed primary ER members: 54

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: 1.000–1.200 arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0091_sample0000`
- Final representative: `run0039_sample0000`

### Final reviewed ER-mode support

- `er00`: N=46, median θ_E=0.909 arcsec, median source circular R50=0.261 arcsec
- `er01`: N=54, median θ_E=1.066 arcsec, median source circular R50=0.267 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_sparse`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 54; bright: 52; faint: 2
- Post-PSF diagnostic valid: 54
- Inner-profile valid: 54
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.066 [1.038, 1.101] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.167 [11.144, 11.195]
- Tangential critical-curve area-equivalent Einstein radius: 1.076 [1.045, 1.110] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.174 [11.150, 11.201]
- Mean kappa inside selected critical curve: 0.999 [0.996, 1.000]
- Effective EPL density slope gamma': 1.872 [1.723, 1.980]
- Effective EPL axis ratio q: 0.851 [0.791, 0.910]
- Effective mass sky PA [deg E of N]: 151.2 [135.7, 169.3]
- Lens-light q at θ_E: 0.799 [0.798, 0.800]
- Mass-light |Delta PA|: 15.0 [3.3, 37.6] deg
- Mass-light Delta East: -0.025 [-0.050, -0.007] arcsec
- Mass-light Delta North: 0.013 [-0.011, 0.034] arcsec
- Mass-light |Delta r|: 0.038 [0.020, 0.059] arcsec
- Lens-light circular map R50 / θ_E: 0.883 [0.857, 0.910]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.105 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.113 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.007
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.198; M=157819445350.53 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.204; mean kappa=0.999
- Effective EPL density slope γ': 1.913
- Effective EPL axis ratio q: 0.837
- Effective EPL image PA: 74.4 deg
- Effective EPL sky PA: 164.4 deg E of N
- Lens-light shape at θ_E: q=0.798, image PA=54.6 deg, sky PA=144.6 deg E of N
- Effective EPL mismatch: 0.060; robust soft-L1 cost/pixel=0.003
- Fixed→free EPL centre release: Δmismatch=0.002 (0.028 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 1.150 arcsec; Δθ_E/θ_E=0.041
- Effective EPL fit annulus: 0.552–1.657 arcsec
- Free-centre EPL diagnostic: q=0.839, γ'=1.911, PA=74.3 deg; |ΔC| from reference/κ peak=0.025/0.012 arcsec
- Fixed/free EPL sensitivity: Δq=0.001, |ΔPA|=0.1 deg, Δγ'=-0.002
- Radial mass q (inner / Einstein / outer): 0.848 / 0.872 / 0.801
- Radial mass γ' (inner / Einstein / outer): 1.805 / 1.868 / 2.729
- Radial mass PA twist inner-to-outer (all annular fits): 22.3 deg
- Radial mass PA twist inner-to-outer (fit-valid): 22.3 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.859, PA=73.4 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.039, free-centre drift=0.029 arcsec, fixed-centre m1=0.022, recentered m3/m4=0.011/0.021
- Isodensity PA twist across valid contour span: 21.3 deg over 0.194–1.819 θ_E
- Arc azimuthal coverage near θ_E: 0.972
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.015, 0.020) arcsec; |Delta r|=0.025 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.015, 0.020) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(0.331, 0.164) arcsec; |Δr|=0.370 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.020, 0.021) arcsec; reference→reconstructed drift=0.021 arcsec
- Source circular-aperture map R50: 0.218 arcsec / 1.488 kpc
- Lens-light circular map R50: 0.943 arcsec / 3.084 kpc; R50/θ_E=0.854

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
