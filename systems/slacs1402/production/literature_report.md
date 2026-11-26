# slacs1402 production report

Review status: **manual_reviewed**

## Reconstruction selection

- Generated: 100
- Hard-valid: 100
- Legacy automatic accepted: 97
- Manual force-includes: 0
- Manual force-excludes: 0
- Effective legacy-QC selected: 97
- Reviewed primary ER members: 98

## Physical solution mode

- Automatic primary mode: `er00`
- Final reviewed primary mode: `er01`
- Reviewed primary ER selection: `manual_membership_override`
- Reviewed primary ER window: unavailable–unavailable arcsec
- ER gap threshold: 0.750 × ensemble IQR (config)
- Automatic representative: `run0075_sample0000`
- Final representative: `run0075_sample0000`

### Final reviewed ER-mode support

- `er00`: N=2, median θ_E=1.208 arcsec, median source circular R50=0.278 arcsec
- `er01`: N=98, median θ_E=1.273 arcsec, median source circular R50=0.264 arcsec

### Central-image phenotype within reviewed primary ER group

- Status: `single_phenotype`
- Classification domain: `pre_psf`
- Central non-arc aperture radius: 0.200 arcsec
- Pre-PSF central/arc peak-ratio threshold: 0.001
- Classified: 98; bright: 98; faint: 0
- Post-PSF diagnostic valid: 98
- Inner-profile valid: 98
- Phenotype is defined from the intrinsic pre-PSF source-only image in the fixed central non-arc aperture; post-PSF strength is reported separately as an observability diagnostic and does not relabel the phenotype.
- The 0.01 threshold is a reconstruction phenotype threshold, not a calibrated observational central-image detection significance.

## Primary-mode headline lens parameters

Values below are p50 [p16, p84] across the final reviewed primary ER group; these intervals describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

- Einstein radius from mean convergence: 1.273 [1.159, 1.325] arcsec
- Circularized Einstein mass: log10(M/Msun)=11.420 [11.339, 11.455]
- Tangential critical-curve area-equivalent Einstein radius: 1.277 [1.166, 1.331] arcsec
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.422 [11.343, 11.459]
- Mean kappa inside selected critical curve: 0.999 [0.998, 1.001]
- Effective EPL density slope gamma': 1.843 [1.720, 1.970]
- Effective EPL axis ratio q: 0.880 [0.804, 0.938]
- Effective mass sky PA [deg E of N]: 68.2 [30.5, 78.8]
- Lens-light q at θ_E: 0.762 [0.757, 0.764]
- Mass-light |Delta PA|: 9.2 [1.7, 44.0] deg
- Mass-light Delta East: -0.011 [-0.034, 0.011] arcsec
- Mass-light Delta North: -0.001 [-0.029, 0.018] arcsec
- Mass-light |Delta r|: 0.030 [0.014, 0.052] arcsec
- Lens-light circular map R50 / θ_E: 0.798 [0.767, 0.878]

## Representative sample diagnostics

- Einstein radius from mean convergence: 1.195 arcsec
- Tangential critical-curve area-equivalent Einstein radius: 1.205 arcsec
- Critical-minus-mean Einstein-radius fraction: 0.009
- Critical-curve topology: selected_enclosing
- Circularized Einstein mass: log10(M/Msun)=11.365; M=231734417457.77 Msun
- Projected mass enclosed by selected tangential critical curve: log10(M/Msun)=11.372; mean kappa=0.998
- Effective EPL density slope γ': 1.720
- Effective EPL axis ratio q: 0.955
- Effective EPL image PA: 139.0 deg
- Effective EPL sky PA: 49.0 deg E of N
- Lens-light shape at θ_E: q=0.758, image PA=160.9 deg, sky PA=70.9 deg E of N
- Effective EPL mismatch: 0.053; robust soft-L1 cost/pixel=0.003
- Fixed→free EPL centre release: Δmismatch=0.007 (0.123 fractional); Δrobust-cost=0.001
- Einstein radius implied by free EPL normalization: 1.164 arcsec; Δθ_E/θ_E=-0.025
- Effective EPL fit annulus: 0.597–1.792 arcsec
- Free-centre EPL diagnostic: q=0.958, γ'=1.721, PA=138.2 deg; |ΔC| from reference/κ peak=0.059/0.049 arcsec
- Fixed/free EPL sensitivity: Δq=0.003, |ΔPA|=0.7 deg, Δγ'=0.001
- Radial mass q (inner / Einstein / outer): 0.806 / 0.945 / 0.920
- Radial mass γ' (inner / Einstein / outer): 1.788 / 1.729 / 1.986
- Radial mass PA twist inner-to-outer (all annular fits): 18.6 deg
- Radial mass PA twist inner-to-outer (fit-valid): 18.6 deg; reliable fractions inner/Einstein/outer=1.000/1.000/1.000
- Isodensity shape near θ_E: q=0.923, PA=133.5 deg, PA fit-valid fraction=1.000
- Isodensity contour diagnostics near θ_E: free-fit mismatch=0.058, free-centre drift=0.016 arcsec, fixed-centre m1=0.014, recentered m3/m4=0.031/0.030
- Isodensity PA twist across valid contour span: 20.8 deg over 0.190–1.803 θ_E
- Arc azimuthal coverage near θ_E: 1.000
- Final component ownership: source=latent, convergence=latent, lens_light=latent
- Effective mass centre relative to lens-light centre (model frame): (Delta x, Delta y)=(0.032, -0.050) arcsec; |Delta r|=0.059 arcsec
- Effective mass centre relative to lens-light centre (sky frame): (Delta East, Delta North)=(-0.032, -0.050) arcsec
- Source centroid relative to effective mass centre: (Δx, Δy)=(-0.023, 0.083) arcsec; |Δr|=0.087 arcsec
- Lens-light centre provenance: active_lens_light_reference_geometry; reconstructed-light centre=(0.013, 0.033) arcsec; reference→reconstructed drift=0.024 arcsec
- Source circular-aperture map R50: 0.240 arcsec / 1.481 kpc
- Lens-light circular map R50: 1.018 arcsec / 3.535 kpc; R50/θ_E=0.853

Literature-facing positions are relative angular offsets in arcsec: mass is reported relative to the lens-light centre and source relative to the effective mass centre. Model-frame x/y remain in samples.tsv for reproducibility. When celestial WCS orientation is available, mass-light offsets additionally report Delta East/Delta North; absolute RA/Dec are not synthesized. +x follows increasing tensor column and +y follows increasing tensor row.
ER-mode grouping and the circularized Einstein mass continue to use the maintained mean-convergence Einstein radius. The critical-area Einstein radius and the kappa-integrated projected mass inside its selected closed contour are secondary topology-sensitive diagnostics and do not alter selection or mode membership.
Orientation PA intervals use a continuous branch modulo 180 degrees; endpoints may be negative or exceed 180. The ensemble doubled-angle mean owns the branch independently of the representative. An undefined axial reference yields unavailable PA quantiles.
The quoted effective EPL q/PA/γ' retain the historical light-centred 0.5–1.5 θ_E post-processing compression of reconstructed κ for literature comparison; they are not image-plane EPL lens-model posterior parameters. The fitted normalization is free, so the separately reported implied EPL Einstein radius is a compression-consistency diagnostic rather than the primary θ_E definition.
Radial annular-EPL q(θ)/PA(θ)/γ'(θ) and free-centre isodensity q(θ)/PA(θ) are complementary morphology diagnostics. Fixed-global-centre m=1 measures lopsidedness/centroid asymmetry, while recentered m=3/m=4 measure residual contour complexity after translation/q/PA are absorbed. Arc azimuthal coverage is reported as independent geometric data-support QC.
Ensemble percentile intervals in `summary.tsv` describe reconstruction-ensemble spread, not calibrated Bayesian credible intervals.

Mass-window comparison: [raw fits](mass_windows/window_fits.tsv), [definitions and paired summaries](mass_windows/window_definitions.json). Primary values above retain the primary aperture convention.
