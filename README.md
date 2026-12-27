# Trichodesmium Bioreactor Simulator

An illustrative, interactive simulator of a seawater flat-panel photobioreactor
growing *Trichodesmium erythraeum* IMS101, a marine filamentous cyanobacterium
and diazotroph. Trichodesmium fixes dinitrogen gas into bioavailable nitrogen,
forms free trichomes and colonies called puffs and tufts, and grows slowly in
warm, sunlit, nutrient-poor seawater. The app is a single self-contained
`index.html` with inline CSS and JavaScript and no dependencies. Open the file
in a browser, or use the GitHub Pages site.

**Educational model only.** The simulator shows how variables interact. Reactor
design and operation require strain-specific pilot data, seawater handling, and
professional engineering review.

**Live site:** [neilbeckwith.github.io/trichodesmium-bioreactor](https://neilbeckwith.github.io/trichodesmium-bioreactor/)

**Quiz:** [Take the quiz](https://neilbeckwith.github.io/trichodesmium-bioreactor/quiz.html),
Light and Heavy levels with ten questions each, drawn from the simulator's own
numbers, with explanations and sources. Turnstile runs the human check at quiz
start, grading runs on the shared quiz gateway, and the first pick locks.

## What you can move

Sliders for incident light intensity (µmol photons m⁻² s⁻¹), CO₂ supply as
dissolved inorganic carbon, temperature, salinity, supplied fixed nitrogen,
bioavailable phosphorus, dissolved iron, pH, mixing intensity, time of day,
dissolved oxygen, dilution rate,
and reactor depth (light path). The vessel drawing with colony puffs, the
output tiles, and the productivity-against-light curve all respond live, and
every variable and output has a tap-to-open explanation written with the
current numbers.

## Outputs

Specific growth rate, biomass concentration, biomass productivity (harvest),
nitrogen fixation (per litre, per square metre, per gram of biomass, and
instantaneous rate at the selected hour with dissolved oxygen factor), CO₂ fixation (per litre
and per square metre of lit surface), O₂ evolution, a washout warning when
dilution outruns growth, and a limiting-factor readout naming the variable
currently throttling the culture.

## Model

Limitation is multiplicative: each variable contributes a factor between 0 and
1 and the factors multiply. Iron and phosphorus carry separate factors because
iron limitation, phosphorus limitation, and iron-phosphorus co-limitation all
occur in Trichodesmium populations (Mills et al., 2004; Held et al., 2020).

- Nitrogen supply combines diazotrophy and supplied fixed nitrogen. The growth
  factor takes the stronger route, and nitrogen fixation output scales with the
  diazotrophic share.
- Light response with saturation and photoinhibition in the form of Platt,
  Gallegos, and Harrison (1980), integrated layer by layer through the culture.
- Beer–Lambert self-shading through biomass and colonies along the light path.
- Monod saturation (Monod, 1949) for dissolved inorganic carbon, phosphorus,
  and iron.
- Temperature optimum curve centred on 27 °C, salinity plateau at 30–37 ppt,
  pH optimum 8.1, and a gentle mixing optimum.
- Chemostat steady state: biomass settles where culture-average growth equals
  dilution plus a small maintenance loss, or the culture washes out.

Parameter anchors: maximum diazotrophic growth rate 0.34 d⁻¹, measured by
Boatman et al. (2018) at 26 °C and saturating light, with biomass
carbon-to-nitrogen ratio 6.9 mol:mol. Breitbarth et al. (2007) measured
acclimated growth from 20 to 34 °C, maximum growth between 24 and 30 °C, light
saturation near 180 µmol photons m⁻² s⁻¹, and inhibition beginning near 1100.
Pfreundt et al. (2016) measured maximal growth at 30–37 ppt salinity and an 83%
decline at 43 ppt. Capone et al. (1997) estimated global Trichodesmium nitrogen
fixation near 60–80 Tg N yr⁻¹. Half-saturation constants, the mixing curve, the
attenuation coefficient, the maintenance loss, the pH optimum, carbon content,
photosynthetic quotient, and the biomass cap are illustrative assumptions and
are labelled as such in the app. Nutrient sliders are concentrations cells
experience, held by the feed; nutrient drawdown sits outside the model. Slow
growth, fragile colonies, seawater corrosion, grazers, and contaminating
microbes set the practical harvesting constraints.

## Sources

Bergman, B., Sandh, G., Lin, S., Larsson, J., & Carpenter, E. J. (2013).
*Trichodesmium*: A widespread marine cyanobacterium with unusual nitrogen
fixation properties. *FEMS Microbiology Reviews, 37*(2), 286–305.
https://doi.org/10.1111/j.1574-6976.2012.00352.x

Boatman, T. G., Davey, P. A., Lawson, T., & Geider, R. J. (2018). The
physiological cost of diazotrophy for *Trichodesmium erythraeum* IMS101.
*PLoS ONE, 13*(4), e0195638. https://doi.org/10.1371/journal.pone.0195638

Boatman, T. G., Oxborough, K., Gledhill, M., Lawson, T., & Geider, R. J.
(2018). An integrated response of *Trichodesmium erythraeum* IMS101 growth and
photo-physiology to iron, CO₂, and light intensity. *Frontiers in
Microbiology, 9*, 624. https://doi.org/10.3389/fmicb.2018.00624

Breitbarth, E., Oschlies, A., & LaRoche, J. (2007). Physiological constraints
on the global distribution of *Trichodesmium*: Effect of temperature on
diazotrophy. *Biogeosciences, 4*, 779–801.
https://doi.org/10.5194/bg-4-779-2007

Capone, D. G., Zehr, J. P., Paerl, H. W., Bergman, B., & Carpenter, E. J.
(1997). *Trichodesmium*, a globally significant marine cyanobacterium.
*Science, 276*(5316), 1221–1229. https://doi.org/10.1126/science.276.5316.1221

Dyhrman, S. T., Chappell, P. D., Haley, S. T., Moffett, J. W., Orchard, E. D.,
Waterbury, J. B., & Webb, E. A. (2006). Phosphonate utilization by the globally
important marine diazotroph *Trichodesmium*. *Nature, 439*, 68–71.
https://doi.org/10.1038/nature04203

Finzi-Hart, J. A., Pett-Ridge, J., Weber, P. K., Popa, R., Fallon, S. J.,
Gunderson, T., Hutcheon, I. D., Nealson, K. H., & Capone, D. G. (2009).
Fixation and fate of C and N in the cyanobacterium *Trichodesmium* using
nanometer-scale secondary ion mass spectrometry. *Proceedings of the National
Academy of Sciences, 106*(15), 6345–6350. https://doi.org/10.1073/pnas.0810547106

Held, N. A., et al. (2020). Co-occurrence of iron and phosphorus stress in
natural populations of the marine diazotroph *Trichodesmium*. *Biogeosciences,
17*, 4037–4052. https://doi.org/10.5194/bg-17-4037-2020

Jiang, H.-B., Fu, F.-X., Rivero-Calle, S., Levine, N. M., Sañudo-Wilhelmy,
S. A., Qu, P.-P., Wang, X.-W., Pinedo-Gonzalez, P., Zhu, Z., & Hutchins, D. A.
(2018). Ocean warming alleviates iron limitation of marine nitrogen fixation.
*Nature Climate Change, 8*, 709–712. https://doi.org/10.1038/s41558-018-0216-8

Laws, E. A. (1991). Photosynthetic quotients, new production and net community
production in the open ocean. *Deep-Sea Research Part A: Oceanographic Research
Papers, 38*(1), 143–167. https://doi.org/10.1016/0198-0149(91)90059-O

Mills, M. M., Ridame, C., Davey, M., La Roche, J., & Geider, R. J. (2004).
Iron and phosphorus co-limit nitrogen fixation in the eastern tropical North
Atlantic. *Nature, 429*, 292–294. https://doi.org/10.1038/nature02550

Monod, J. (1949). The growth of bacterial cultures. *Annual Review of
Microbiology, 3*, 371–394. https://doi.org/10.1146/annurev.mi.03.100149.002103

Pfreundt, U., et al. (2016). Trimethylated homoserine functions as the major
compatible solute in the globally significant oceanic cyanobacterium
*Trichodesmium*. *Proceedings of the National Academy of Sciences, 113*(47),
13106–13111. https://doi.org/10.1073/pnas.1611666113

Platt, T., Gallegos, C. L., & Harrison, W. G. (1980). Photoinhibition of
photosynthesis in natural assemblages of marine phytoplankton. *Journal of
Marine Research, 38*(4), 687–701.
