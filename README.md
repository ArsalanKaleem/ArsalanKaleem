<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <img src="assets/banner-light.svg" width="100%" alt="Arsalan Kaleem" />
</picture>

# Arsalan Kaleem

I'm a software engineer and independent researcher, studying for my BS in Computer Science at **Shaikh Ayaz University, Shikarpur**, Sindh, Pakistan.

I like problems where the standard answer turns out to be wrong. Most of my work checks a common method against real data, and I publish the code, the data and the cases where it fails. Each project below starts with the one thing it adds that wasn't there before.

[Portfolio](https://arsalankaleem.github.io/portfolio/) · [ORCID](https://orcid.org/0009-0002-9054-6965) · [Hugging Face](https://huggingface.co/ArsalanKaleem) · [LinkedIn](https://linkedin.com/in/arsalankaleem) · [Email](mailto:arsalanabbasi.here@gmail.com)

---

## Research

**AI reliability and safety**

- [**TraceWarden**](https://github.com/ArsalanKaleem/tracewarden): a firewall that scores each tool call an LLM agent proposes *before it runs*, points to the tool output the prompt injection came from, and keeps false alarms within a set budget using conformal calibration.
- [**swe-inject**](https://github.com/ArsalanKaleem/swe-inject): a benchmark that labels prompt injection against coding agents at the level of individual steps. I used it to show that guards trained on synthetic data fail on real agents.
- [**unlearning-audit**](https://github.com/ArsalanKaleem/unlearning-audit): a preregistered audit of LLM unlearning that compares against a set of facts the model was never taught, so "forgotten" can be measured against "never known". Its follow-up, [**robust-unlearning**](https://github.com/ArsalanKaleem/robust-unlearning), shows that matching the never-taught level is still not forgetting.
- [**debiasability-curve**](https://github.com/ArsalanKaleem/debiasability-curve): varies how strong a spurious correlation is to test whether trimming sparse-autoencoder features actually removes a concept.

**Low-resource NLP (Sindhi and Urdu)**

- [**LAFZ**](https://github.com/ArsalanKaleem/LAFZ): extends an open LLM's vocabulary after training. Urdu and Sindhi text needs 47–49% fewer tokens and generation runs about 1.9× faster.
- [**MorphoTok-SD-UR**](https://github.com/ArsalanKaleem/MorphoTok-SD-UR): a preregistered study of morphology-aware tokenization with gold data from native Sindhi speakers. It is also the home of [**SindhiNorm**](https://pypi.org/project/sindhinorm/), a spelling normalizer for Sindhi checked against native speakers. [Try it](https://huggingface.co/spaces/ArsalanKaleem/sindhinorm) · `pip install sindhinorm`
- [**Sindhi-Jev**](https://github.com/ArsalanKaleem/sindhi-JEV): a 7M-parameter checker that compares Sindhi OCR text with the scan and flags, letter by letter, where the dots are wrong. It runs on a CPU. [Live demo](https://huggingface.co/spaces/ArsalanKaleem/sindhijev) · [Zenodo](https://doi.org/10.5281/zenodo.24544095) · `pip install sindhijev`

**Geospatial accessibility in Sindh**

- [**SWAI**](https://github.com/ArsalanKaleem/Sindh-Water-Access-index-SWAI-): drinking-water access for 5,159 villages. It shows that using annual rainfall in the standard method flips the ranking, so the driest districts come out looking best served.
- [**RHAI**](https://github.com/ArsalanKaleem/Rural-Healthcare-Accessibility-Index--RHAI-): travel time to the nearest health facility over the real road network, plus a measure of how much incomplete open data distorts the result.
- [**flood-recovery-sindh**](https://github.com/ArsalanKaleem/flood-recovery-sindh): matched-counterfactual satellite analysis of 555k cropland cells after the 2022 floods.
- [**FHARI**](https://github.com/ArsalanKaleem/FHARI) · [**CODA**](https://github.com/ArsalanKaleem/CODA): health access when roads flood, and whether flood losses and chronic shortages of water, health care and market access hit the same villages.

## Publications

- **Kaleem, A.** (2026). *Matching the never-taught level is not forgetting: retain-only fine-tuning exposes calibrated unlearning.* arXiv preprint. [arXiv:2612.09572](https://arxiv.org/abs/2612.09572)
- **Kaleem, A.** (2026). *Compared to what? Calibrating machine-unlearning diagnostics with present, absent and suppressed anchors.* arXiv preprint. [arXiv:2611.29285](https://arxiv.org/abs/2611.29285)
- **Kaleem, A.**, Soomro, S., Jan, U., Haseja, S. (2026). *Estimating drinking-water access at the village level in Sindh, Pakistan, using open geospatial data: why annual rainfall changes the rankings.* International Journal of Advanced Research, 3(7), 1068–1082. [doi:10.5281/zenodo.24134151](https://doi.org/10.5281/zenodo.24134151)
- **Kaleem, A.** (2026). *What open geospatial data can and cannot tell us about geographic access to rural public primary care.* International Journal of Advanced Research, 3(5), 1606–1624. [doi:10.5281/zenodo.22828857](https://doi.org/10.5281/zenodo.22828857)
- **Kaleem, A.** (2026). *Better morphological segmentation does not give a better language model: a preregistered study of tokenization for Sindhi and Urdu.* Preprint. [doi:10.20944/preprints202612.0132.v1](https://doi.org/10.20944/preprints202612.0132.v1)
- **Kaleem, A.** (2026). *Synthetic-trained guards fail on real LLM agents: step-level evidence from tool-use and coding-agent prompt injection.* Preprint. [doi:10.20944/preprints202611.0859.v1](https://doi.org/10.20944/preprints202611.0859.v1)
- **Kaleem, A.** (2026). *Post-hoc vocabulary extension for low-resource languages: gains beyond fine-tuning, a pre-tokenizer limit, and effects on degenerate generation.* Preprint. [doi:10.20944/preprints202610.2314.v1](https://doi.org/10.20944/preprints202610.2314.v1)
- **Kaleem, A.** (2026). *Seasonally decoupled recovery of flooded cropland after the 2022 Sindh floods: a matched-counterfactual satellite assessment.* Preprint. [doi:10.20944/preprints202610.1600.v1](https://doi.org/10.20944/preprints202610.1600.v1)

## Open data and software

| Resource | Type | Link |
| --- | --- | --- |
| Sindhi-Jev v2 | Model · Hugging Face | [huggingface.co/ArsalanKaleem/sindhijev](https://huggingface.co/ArsalanKaleem/sindhijev) |
| Sindhi-Jev demo | Space · Hugging Face | [huggingface.co/spaces/ArsalanKaleem/sindhijev](https://huggingface.co/spaces/ArsalanKaleem/sindhijev) |
| SindhiNorm demo | Space · Hugging Face | [huggingface.co/spaces/ArsalanKaleem/sindhinorm](https://huggingface.co/spaces/ArsalanKaleem/sindhinorm) |
| Sindhi Morphology Gold | Dataset · Hugging Face, Kaggle | [Hugging Face](https://huggingface.co/datasets/ArsalanKaleem/sindhi-morph-gold) · [Kaggle](https://www.kaggle.com/datasets/arsalankaleem/sindhi-morphology-gold) |
| AgentDojo-Steps | Dataset · Hugging Face, Kaggle | [Hugging Face](https://huggingface.co/datasets/ArsalanKaleem/agentdojo-steps) · [Kaggle](https://www.kaggle.com/datasets/arsalankaleem/agentdojo-steps) |
| swe-inject-steps | Dataset · Hugging Face, Kaggle | [Hugging Face](https://huggingface.co/datasets/ArsalanKaleem/swe-inject-steps) · [Kaggle](https://www.kaggle.com/datasets/arsalankaleem/swe-inject-steps) |
| GPT-2 never-taught injected | Model · Hugging Face | [huggingface.co/ArsalanKaleem/gpt2-never-taught-injected](https://huggingface.co/ArsalanKaleem/gpt2-never-taught-injected) |
| Never-Taught Facts | Dataset · Hugging Face, Kaggle | [Hugging Face](https://huggingface.co/datasets/ArsalanKaleem/never-taught-facts) · [Kaggle](https://www.kaggle.com/datasets/arsalankaleem/never-taught-facts) |
| Sindh 2022 Flood Cropland Recovery | Dataset · Kaggle | [kaggle.com/datasets/arsalankaleem/sindh-2022-flood-cropland-recovery](https://www.kaggle.com/datasets/arsalankaleem/sindh-2022-flood-cropland-recovery) |
| Sindh Water Access Index (SWAI) | Dataset · Kaggle | [kaggle.com/datasets/arsalankaleem/sindh-water-access-index-swai](https://www.kaggle.com/datasets/arsalankaleem/sindh-water-access-index-swai) |
| Rural Healthcare Accessibility (RHAI) | Dataset · Kaggle | [kaggle.com/datasets/arsalankaleem/sindh-rural-healthcare-accessibility-rhai](https://www.kaggle.com/datasets/arsalankaleem/sindh-rural-healthcare-accessibility-rhai) |
| sindhijev | Python package · PyPI | [pypi.org/project/sindhijev](https://pypi.org/project/sindhijev/) |
| sindhinorm | Python package · PyPI | [pypi.org/project/sindhinorm](https://pypi.org/project/sindhinorm/) |
| Sindhi-Jev | Software · Zenodo | [10.5281/zenodo.24544095](https://doi.org/10.5281/zenodo.24544095) |
| SindhiNorm / MorphoTok-SD-UR | Software · Zenodo | [10.5281/zenodo.24093293](https://doi.org/10.5281/zenodo.24093293) |
| Sindh Water Access Index (SWAI) | Software and data · Zenodo | [10.5281/zenodo.21422759](https://doi.org/10.5281/zenodo.21422759) |

## Engineering

I also build and ship apps, mostly with Flutter, Firebase and Python:

- [**Documentum**](https://github.com/ArsalanKaleem/Documentum): writes a project's documentation using parallel AI agents and several LLM providers.
- [**Gloria**](https://github.com/ArsalanKaleem/Gloria): an open-source RAG assistant for universities (hybrid BGE + BM25 search), built for Shaikh Ayaz University.
- [**SIMUL**](https://github.com/ArsalanKaleem/simul-watch-together-app): watch YouTube in sync with others, with video chat and screen sharing.
- [**Aestimo**](https://github.com/ArsalanKaleem/Aestimo) · [**F1-Vision**](https://github.com/ArsalanKaleem/F1-Vision) · [**Nuntius**](https://github.com/ArsalanKaleem/Nuntius) · [**ForgeOS**](https://github.com/ArsalanKaleem/forge-os)

<sub>Python · PyTorch · Hugging Face · Earth Engine · GeoPandas · OSMnx · FastAPI · Flutter · Dart · Firebase · Docker</sub>
