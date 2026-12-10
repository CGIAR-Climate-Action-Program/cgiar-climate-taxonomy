# Changelog

## 6.1.0-draft (published 2026-12-10)
The published vocabulary now holds only the terms that are specific to climate: the 266 stand-alone terms of version 6 of the taxonomy, which count on their own. The 502 context-dependent terms of version 6 are no longer published: they have no page and are not in the files. Their identifiers are kept and will not be reused.
31 stand-alone terms had a context-dependent broader term. Each now sits under its nearest stand-alone broader term, or at the top of its facet. No identifier, label or definition changed.
The repository moved to https://github.com/CGIAR-Climate-Action-Program/cgiar-climate-taxonomy and the web address of the vocabulary changed with it: https://cgiar-climate-action-program.github.io/cgiar-climate-taxonomy/
## 6.0.0-draft (published 2026-11-09, updated 2026-11-20)
Content is version 6 of the taxonomy (master_v6.csv, revision of 16 October 2026). Draft status.
Update of 2026-11-20: every concept now carries a review status (`meliaf:reviewStatus`), taken from the column Final verdict of the version 6 master: awaiting external validation (297), awaiting internal review (470), review route to be decided (1). No term is validated yet. The web site was redesigned, with a search box on every page, a term browser and pages for downloads, releases, contributing and about. No concept, identifier or definition changed.
Version 6 replaced the per-axis columns (climate scope, adaptation tag and condition, mitigation tag and condition) with three: climate area, tagging role (stand-alone or context-dependent) and context rule. The vocabulary publishes these as `meliaf:climateArea`, `meliaf:taggingRole` and `meliaf:contextRule`.

## Version 6 compared with version 5

768 concepts (version 5 had 739). Changes recorded at term level (a concept can appear under several):
- ADDED: 41
- MOVED: 35
- MOVED (NEW ID): 8
- REDEFINED: 291
- RENAMED: 15
- RETIRED: 2
Synonyms: 75 added, 86 removed, 31 moved to another concept.
### Added concepts

- `CRK_170` Climate-induced migration (Climate risk)
- `IMP_006` Climate loss (Impact)
- `INT_331` Peacebuilding (Intervention)
- `INT_332` Co-design (Intervention)
- `INT_333` Biofertilizer (Intervention)
- `INT_334` Biocontrol agent (Intervention)
- `INT_335` Bundled climate service (Intervention)
- `INT_336` Climate-resilient breeding (Intervention)
- `INT_337` Low-emission breeding (Intervention)
- `INT_338` Planned relocation (Intervention)
- `INT_339` Pastoral mobility (Intervention)
- `INT_340` Anticipatory cash transfer (Intervention)
- `INT_341` Climate-smart land management (Intervention)
- `OTC_140` Youth inclusion (Outcome)
- `OTC_141` Soil resilience (Outcome)
- `OTC_142` Hydrological resilience (Outcome)
- `OUT_136` Breeding network (Output)
- `OUT_137` Climate-resilient variety (Output)
- `OUT_138` Drought-tolerant variety (Output)
- `OUT_139` Heat-tolerant variety (Output)
- `OUT_140` Submergence-tolerant variety (Output)
- `OUT_141` Salt-tolerant variety (Output)
- `OUT_142` Climate-resilient breed (Output)
- `OUT_143` Heat-tolerant breed (Output)
- `OUT_144` Drought-tolerant breed (Output)
- `OUT_145` Low-methane breed (Output)
- `OUT_146` Climate-resilient fish strain (Output)
- `OUT_147` Heat-tolerant fish strain (Output)
- `OUT_148` Salinity-tolerant fish strain (Output)
- `OUT_149` Hypoxia-tolerant fish strain (Output)
- `STK_075` Green Climate Fund (Stakeholder)
- `STK_076` Adaptation Fund (Stakeholder)
- `STK_077` Fund for responding to Loss and Damage (Stakeholder)
- `SYS_119` Climate-smart livestock system (System)
- `SYS_120` Climate-smart aquaculture system (System)
- `SYS_121` Climate-smart fishery (System)
- `SYS_122` Climate-smart food system (System)
- `TRT_11` Biological nitrification inhibition (Breeding trait)
- `CCC_49` Climate mitigation (Cross-cutting concept)
- `CCC_50` Climate adaptation (Cross-cutting concept)
- `SYS_123` Climate-smart crop system (System)

### Concepts moved to a new identifier (old identifier kept, marked deprecated, pointing to the new one)

- `CCC_32` Youth inclusion (Outcome)
- `CCC_47` Peacebuilding (Intervention)
- `CCC_48` Co-design (Intervention)
- `INT_194` Migration (Intervention)
- `INT_281` Breeding network (Intervention)
- `OUT_018` Bundled climate service (Intervention)
- `OUT_080` Biofertilizer (Intervention)
- `OUT_081` Biocontrol agent (Intervention)

### Retired concepts

- `CDI_07` Nitrogen fixation (Climate driver)
- `OUT_044` Nationally Determined Contribution component (Output)

### Renamed concepts

- `CRK_143` Zoonotic disease (Climate risk)
- `CRK_151` Compound climate hazard (Climate risk)
- `CRK_160` Cascading climate hazard (Climate risk)
- `CRK_165` Sensitivity to climate (Climate risk)
- `IMP_001` Avoided climate loss (Impact)
- `IMP_002` Avoided agronomic loss (Impact)
- `IMP_003` Avoided welfare loss (Impact)
- `INT_024` Tillage (Intervention)
- `INT_096` Climate forecasting (Intervention)
- `INT_100` Early warning service (Intervention)
- `INT_151` Curriculum development (Intervention)
- `INT_160` Community of practice facilitation (Intervention)
- `OUT_029` Climate bulletin (Output)
- `OUT_059` Climate vulnerability index (Output)
- `OUT_060` Climate resilience index (Output)

### Identifier correction

- Climate mitigation: published as `CCC_49`, not `CCC_39` (master_v6 reuses CCC_39, retired in v5 (Nature-positive) and never to be reused; published under a number never used before).
- Climate adaptation: published as `CCC_50`, not `CCC_38` (master_v6 reuses CCC_38, published in v5 as Resource recovery (now a synonym of INT_278 Circular economy); published under a number never used before, and CCC_38 is retired).
- Climate-smart crop system: published as `SYS_123`, not `SYS_118` (master_v6 reuses SYS_118, published in v5 as Seed supply chain (now a synonym of SYS_107 Seed system); published under a number never used before, and SYS_118 is retired).

Full detail: `source/v5_to_v6_TERM_CHANGES.csv` and `source/v5_to_v6_SYNONYM_CHANGES.csv`.

## 5.0.0-draft (2026-09-23)
First publication as a FAIR vocabulary (SKOS). Content is version 5 of the taxonomy, built 2026-09-04. Draft status.

## Version 5 compared with version 4

739 concepts (version 4 had 626). Changes recorded at term level:
- ADDED: 128
- DEFINITION CHANGED: 219
- DESCRIPTOR CHANGED: 95
- FACET CHANGED: 4
- LEVEL CHANGED: 174
- RE-PARENTED: 99
- RENAMED: 27
- RETIRED: 15
- SOURCE CHANGED: 21
Synonyms: 219 added, 168 removed, 13 moved to another concept.
### Added concepts

- `CCC_36` Food system transformation (Outcome)
- `CCC_37` Environmental damage (Outcome)
- `CCC_38` Resource recovery (Intervention)
- `CCC_47` Peacebuilding (Intervention)
- `CCC_48` Co-design (Intervention)
- `CDI_10` Climate (Climate driver)
- `CDI_11` El Nino (Climate driver)
- `CDI_12` La Nina (Climate driver)
- `CDI_13` Temperature (Climate driver)
- `CDI_14` Humidity (Climate driver)
- `CDI_15` Soil moisture (Climate driver)
- `CDI_16` Dry season (Climate driver)
- `CDI_17` Wet season (Climate driver)
- `CDI_18` Rainfall (Climate driver)
- `CDI_19` El Nino-Southern Oscillation (Climate driver)
- `CRK_167` Climate impact (Climate risk)
- `CRK_168` Health risk (Climate risk)
- `CRK_169` Water scarcity (Climate risk)
- `INT_280` Breeding pipeline (Intervention)
- `INT_281` Breeding network (Intervention)
- `INT_282` Fertilizer (Intervention)
- `INT_283` Agricultural input (Intervention)
- `INT_284` Integrated soil fertility management (Intervention)
- `INT_285` Forage conservation (Intervention)
- `INT_286` Solar irrigation (Intervention)
- `INT_287` Transboundary water management (Intervention)
- `INT_288` Water conservation (Intervention)
- `INT_289` Ecosystem conservation (Intervention)
- `INT_290` Agricultural credit (Intervention)
- `INT_291` Mitigation finance (Intervention)
- `INT_292` Climate change fund (Intervention)
- `INT_293` Responsible scaling (Intervention)
- `INT_294` Cost-benefit analysis (Intervention)
- `INT_295` Livestock nutrition (Intervention)
- `INT_296` Human nutrition (Intervention)
- `INT_297` Carbon dioxide removal (Intervention)
- `INT_298` Climate data (Intervention)
- `INT_299` Digital advisory (Intervention)
- `INT_300` Monitoring, evaluation, learning (Intervention)
- `INT_301` Adaptation action (Intervention)
- `INT_302` Mitigation action (Intervention)
- `INT_303` Climate action (Intervention)
- `INT_304` Conflict-sensitive climate action (Intervention)
- `INT_305` Financial service (Intervention)
- `INT_306` Insurance (Intervention)
- `INT_307` Participatory workshop (Intervention)
- `INT_308` Participatory monitoring (Intervention)
- `INT_309` Training of trainers (Intervention)
- `INT_310` Consultation (Intervention)
- `INT_311` Permaculture (Intervention)
- `INT_312` Mechanization (Intervention)
- `INT_313` Commercialization (Intervention)
- `INT_314` Demonstration farm (Intervention)
- `INT_315` Field trial (Intervention)
- `INT_316` On-farm trial (Intervention)
- `INT_317` Long-term experiment (Intervention)
- `INT_318` Pilot (Intervention)
- `INT_319` Farming practice (Intervention)
- `INT_320` Sustainable agricultural practice (Intervention)
- `INT_321` Good agricultural practice (Intervention)
- `INT_322` Vector control (Intervention)
- `INT_323` Biochar (Intervention)
- `INT_324` Weather data (Intervention)
- `INT_325` Seed distribution (Intervention)
- `INT_326` Carbon finance (Intervention)
- `INT_327` Sustainable forest management (Intervention)
- `INT_328` Weather-index insurance (Intervention)
- `INT_329` Workshop (Intervention)
- `OTC_121` Yield stability (Outcome)
- `OTC_122` Water productivity (Outcome)
- `OTC_123` Agricultural resilience (Outcome)
- `OTC_124` Landscape resilience (Outcome)
- `OTC_125` Food system resilience (Outcome)
- `OTC_126` Economic resilience (Outcome)
- `OTC_127` Social equity (Outcome)
- `OTC_128` Gender inclusion (Outcome)
- `OTC_129` Social inclusion (Outcome)
- `OTC_130` Financial inclusion (Outcome)
- `OTC_131` Agronomic performance (Outcome)
- `OTC_132` Behavioural change (Outcome)
- `OTC_133` Employment (Outcome)
- `OTC_134` Rate of return (Outcome)
- `OTC_135` Marginal rate of return (Outcome)
- `OTC_136` Return on investment (Outcome)
- `OTC_137` Food access (Outcome)
- `OTC_138` Feed availability (Outcome)
- `OTC_139` Gender equity (Outcome)
- `OUT_117` Germplasm (Output)
- `OUT_118` Climate-risk credit score (Output)
- `OUT_119` Hybrid variety (Output)
- `OUT_120` Improved variety (Output)
- `OUT_121` Innovation (Output)
- `OUT_122` Fodder bank (Output)
- `OUT_123` Seed bank (Output)
- `OUT_124` Data system (Output)
- `OUT_125` Sustainable livelihoods framework (Output)
- `OUT_126` Mitigation plan (Output)
- `OUT_127` Mitigation policy (Output)
- `OUT_128` Enhanced Transparency Framework (Output)
- `OUT_129` Research network (Output)
- `OUT_130` Financial product (Output)
- `OUT_131` Loan (Output)
- `OUT_132` Monitoring tool (Output)
- `OUT_133` Dashboard (Output)
- `OUT_134` Repository (Output)
- `OUT_135` Agro-climatic bulletin (Output)
- `STK_066` Farmer (Stakeholder)
- `STK_067` Worker (Stakeholder)
- `STK_068` Community (Stakeholder)
- `STK_069` Water management organization (Stakeholder)
- `STK_070` Scaling partner (Stakeholder)
- `STK_071` Public partner (Stakeholder)
- `STK_072` Private partner (Stakeholder)
- `STK_073` Service provider (Stakeholder)
- `STK_074` Research institution (Stakeholder)
- `SYS_106` Floodplain (System)
- `SYS_107` Seed system (System)
- `SYS_108` Irrigated cropland (System)
- `SYS_109` Farming system (System)
- `SYS_110` Multifunctional landscape (System)
- `SYS_111` Apiculture (System)
- `SYS_112` Rangeland (System)
- `SYS_113` Supply chain (System)
- `SYS_114` Black soldier fly system (System)
- `SYS_115` Production system (System)
- `SYS_116` Silvopastoral system (System)
- `SYS_117` Constructed wetland (System)
- `SYS_118` Seed supply chain (System)

### Retired concepts (identifiers kept, marked deprecated)

- `ADP_06` Scaling (Adoption pathway)
- `CRK_03` Exposure (Climate risk)
- `CRK_04` Vulnerability (Climate risk)
- `CRK_05` Sensitivity (Climate risk)
- `INT_092` Climate data generation (Intervention)
- `INT_157` National research and extension system strengthening (Intervention)
- `INT_190` Climate-health programming (Intervention)
- `INT_195` Climate-mobility programming (Intervention)
- `INT_196` Planned relocation support (Intervention)
- `INT_201` Intellectual property and licensing (Intervention)
- `OUT_006` Insurance product (Output)
- `OUT_042` Plan (Output)
- `OUT_054` Market intelligence platform (Output)
- `OUT_065` Climate information product (Output)
- `STK_012` Indigenous Peoples (Stakeholder)

### Renamed concepts

- `CCC_30` Gender-transformative (Cross-cutting concept)
- `CRK_110` Chilling stress (Climate risk)
- `CRK_136` Biological hazard (Climate risk)
- `CRK_144` Soil hazard (Climate risk)
- `CRK_159` Marine hazard (Climate risk)
- `CRK_165` Climate sensitivity (Climate risk)
- `INT_049` Forage management (Intervention)
- `INT_094` Climate model (Intervention)
- `INT_096` Climate forecast (Intervention)
- `INT_098` Climate advisory (Intervention)
- `INT_099` Digital climate advisory (Intervention)
- `INT_100` Early warning system (Intervention)
- `INT_110` Forecast-based finance (Intervention)
- `INT_150` Training (Intervention)
- `INT_151` Curriculum (Intervention)
- `INT_160` Community of practice (Intervention)
- `INT_181` Research (Intervention)
- `INT_189` Climate-health integration (Intervention)
- `INT_192` Healthy diet (Intervention)
- `INT_200` Digital sequence information (Intervention)
- `INT_232` Agro-climate advisory (Intervention)
- `INT_264` Climate information (Intervention)
- `OUT_040` Data platform (Output)
- `OUT_064` Climate risk scoring tool (Output)
- `OUT_070` Climate observation network (Output)
- `OUT_110` Carbon accounting methodology (Output)
- `SYS_095` Bean (System)

Full detail: `source/v4_to_v5_TERM_CHANGES.csv` and `source/v4_to_v5_SYNONYM_CHANGES.csv`.
