# EcoForecast – HW1: "Breathe Right" (נושם נכון)

**Course:** Ecological Models Lab, Winter 2026-27
**Team:** Shahar Reichman, Adi Weisel
**App:** "Ecology in the Palm of Your Hand" (אקולוגיה בכף היד)
**Feature:** "Breathe Right": urban air quality in Tel Aviv-Yafo for active city residents

## The idea

Air quality in Tel Aviv changes from street to street and hour to hour, but the public monitoring data is hard to read.
"Breathe Right" helps an urban runner (our persona, Daniel) see live pollution levels from the Tel Aviv monitoring stations, compare areas of the city,
choose when and where to run, and explore a simple ecological model (Lotka-Volterra, insects and birds in Yarkon Park) that shows how traffic pollution can affect urban wildlife.

## Repository contents

| File | Description |
|---|---|
| `HW1_EcoForecast_RAG_notebook.ipynb` | Section 10: RAG search engine over 12 research papers (Colab-ready) |
| `figures/1_ecosystem.png` | Section 1: ecosystem diagram of the feature |
| `figures/2_empathy_map.png` | Section 2: empathy map of the persona |
| `figures/6_use_case.png` | Section 6: use case diagram |
| `figures/7_paper_prototype.png` | Section 7: paper prototype (5 screens) |
| `figures/9_odum_model.png` | Section 9: Odum model of the Yarkon Park urban ecosystem |

## Running the RAG notebook

1. Open the notebook in Google Colab (link below).
2. Runtime → Run all.
3. Without an API key, answers are extractive (relevant passages from the papers with citations).
   With a free Gemini key saved in Colab Secrets as `GEMINI_API_KEY`, the notebook writes a full answer grounded in the papers.

Open in Colab: `https://colab.research.google.com/github/ShaharReichman/EcoForecast-HW1/blob/main/HW1_EcoForecast_RAG_notebook.ipynb`

## Main research question

Is there a significant difference in NO₂ and PM2.5 concentrations between traffic stations, general urban stations and a green-area station in Tel Aviv-Yafo?
Data: hourly measurements from the national air monitoring network (data.gov.il).
Supporting study: Cohen, Potchter & Schnell (2014), *Environmental Pollution* 195, 73–83.
