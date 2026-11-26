# slacs0330 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 98
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 98
- Reviewed primary ER members: 97

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0002_sample0000`
- Final representative: `run0002_sample0000`

### Final reviewed ER-mode support

- `er00`: N=3, median θ_E=1.080 arcsec, median source circular R50=0.142 arcsec
- `er01`: N=97, median θ_E=1.086 arcsec, median source circular R50=0.159 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `comparison_ready`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 97; bright: 77; faint: 20
- Post-PSF diagnostic valid: 97
- Inner-profile valid: 97
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.086 [1.073, 1.096] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.404 [11.393, 11.411]
- Tangential critical-curve area-equivalent Einstein radius: 1.099 [1.091, 1.109] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.414 [11.406, 11.422]
- Mean kappa inside selected critical curve: 0.997 [0.994, 1.000]
- Effective EPL density slope gamma': 1.889 [1.768, 2.013]
- Effective EPL axis ratio q: 0.672 [0.637, 0.710]
- Effective mass sky PA [deg E of N]: 112.9 [110.1, 116.8]
- Lens-light q at θ_E: 0.714 [0.712, 0.714]
- Mass-light |Delta PA|: 3.3 [0.9, 7.0] deg
- Mass-light Delta East: -0.013 [-0.048, 0.022] arcsec
- Mass-light Delta North: 0.022 [0.001, 0.043] arcsec
- Mass-light |Delta r|: 0.043 [0.019, 0.071] arcsec
- Lens-light circular map R50 / θ_E: 0.721 [0.715, 0.731]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.084 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.102 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.017
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.402; M=252226079806.61 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.413; mean kappa=0.994
- Effective EPL density slope γ': 1.881
- Effective EPL axis ratio q: 0.654
- Effective EPL image PA: 24.0 deg
- Effective EPL sky PA: 114.0 deg E of N
- Lens-light shape at θ_E: q=0.713, image PA=19.8 deg, sky PA=109.8 deg E of N
- Effective EPL mismatch: 0.071; robust soft-L1 cost/pixel=0.004
- Fixed→free EPL centre release: Δmismatch=0.003 (0.039 fractional); Δrobust-cost=0.000
- Einstein radius implied by free EPL normalization: 1.059 arcsec; Δθ_E/θ_E=-0.022
- Effective EPL fit annulus: 0.542–1.625 arcsec
- Free-centre EPL diagnostic: q=0.654, γ'=1.874, PA=23.8 deg; |ΔC| from reference/κ peak=0.033/0.039 arcsec
- Fixed/free EPL sensitivity: Δq=0.000, |ΔPA|=0.2 deg, Δγ'=-0.006
- Radial mass q (inner / Einstein / outer): 0.777 / 0.683 / 0.672
- Radial mass γ' (inner / Einstein / outer): 1.851 / 1.856 / 2.626
- Radial mass PA twist inner-to-outer (all annular fits): 5.3 deg
- Radial mass PA twist inner-to-outer (fit-valid): 5.3 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.677, PA=24.2 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.062, free-centre drift=0.035 arcsec, fixed-centre m1=0.034, recentered m3/m4=0.018/0.028
- Isodensity PA twist across valid contour span: 3.2 deg over 0.197–1.819 θ_E
- Arc azimuthal coverage near θ_E: 0.333
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.020, 0.027) arcsec; |Delta r|=0.033 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.020, 0.027) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(-0.144, 0.507) arcsec; |Δr|=0.527 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(-0.004, 0.009) arcsec; reference→reconstructed drift=0.043 arcsec
- Source circular-aperture map R50: 0.160 arcsec / 1.338 kpc
- Lens-light circular map R50: 0.779 arcsec / 3.976 kpc; R50/θ_E=0.719

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
