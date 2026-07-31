# Qualitative-example results (paper + supplementary)

16 focal ads from the 800-pair AdSelect benchmark. Selected shots + per-example IoU/F1/Precision/Recall vs golden shots (GT), for the three compared models. Metrics recomputed uniformly from `selected` vs `gt`.

- **GPT** — GPT-5.6 zero-shot (`openai_eval/results/openai_bench_off.json`)
- **Qwen-8B (ZS)** — Qwen3-VL-8B zero-shot (`adselect_bench/results/zeroshot/qwen3vl_8b.json`)
- **AdCraft** — Qwen3-VL-8B LoRA SFT, complement-6ep r512 (`qwen_pipeline/results/sft_6ep_all27_complement_mg/ep6_bench.json`)

## IoU / F1 summary

| Fig | Brand | Industry | Shots | GT | GPT IoU | Qwen-ZS IoU | **AdCraft IoU** | GPT F1 | Qwen-ZS F1 | **AdCraft F1** |
|---|---|---|--:|--:|--:|--:|--:|--:|--:|--:|
| S06_kmcFEZn_aSU | American Furniture Warehouse | Retail | 6 | 3 | 1.0 | 0.167 | **1.0** | 1.0 | 0.286 | **1.0** |
| S09_jlx-7S4ZlbU | NYC Health | Government / Organizations | 9 | 6 | 0.0 | 0.25 | **1.0** | 0.0 | 0.4 | **1.0** |
| S10_BRv0F6pAIHg | American Furniture Warehouse | Retail | 10 | 6 | 0.571 | 0.111 | **1.0** | 0.727 | 0.2 | **1.0** |
| S16_Y49mp9ICdkM | Rocket Mortgage | Legal / Financial | 16 | 5 | 0.667 | 0.067 | **1.0** | 0.8 | 0.125 | **1.0** |
| S20_uHYpxRu9aTw | Enjoy Illinois | Travel | 20 | 10 | 0.167 | 0.25 | **1.0** | 0.286 | 0.4 | **1.0** |
| S25_WLbVRrXow0Q | Folsom Auto Mall | Automotive / Vehicles | 25 | 14 | 0.167 | 0.059 | **1.0** | 0.286 | 0.111 | **1.0** |
| S36_zfMKQm93Oyo | Degree | Cosmetic / Hygiene | 36 | 22 | 0.462 | 0.294 | **0.375** | 0.632 | 0.455 | **0.545** |
| S40_JyaClLbq8Kg | Pure Flix | Entertainment / Media / Leisure | 40 | 18 | 0.32 | 0.24 | **0.542** | 0.485 | 0.387 | **0.703** |
| S05_Q1IseLTNhrw | U.S. Waterproofing | Services | 5 | 5 | 1.0 | 0.6 | **1.0** | 1.0 | 0.75 | **1.0** |
| S08_z8tT174R3C8 | Bravecto | Consumer Products | 8 | 8 | 1.0 | 0.5 | **1.0** | 1.0 | 0.667 | **1.0** |
| S11_hEsa4o3yobc | ADT | Home and Garden | 11 | 7 | 0.444 | 0.375 | **0.75** | 0.615 | 0.545 | **0.857** |
| S15_8VkgbvBnM_Y | Bigelow | Food / Beverages | 15 | 10 | 0.667 | 0.643 | **0.909** | 0.8 | 0.783 | **0.952** |
| S19_roe5Z1-A4mw | Southern New Hampshire University | Education | 19 | 14 | 0.647 | 0.2 | **0.667** | 0.786 | 0.333 | **0.8** |
| S22_Jg6gOKGOjpY | Favor | Restaurants | 22 | 11 | 0.643 | 0.579 | **0.769** | 0.783 | 0.733 | **0.87** |
| S29_rbH34q3F890 | Brillia | Health | 29 | 17 | 0.5 | 0.211 | **0.48** | 0.667 | 0.348 | **0.649** |
| S43_WilBFQo_YsM | Crumbl Cookies | Retail | 43 | 12 | 0.13 | 0.3 | **0.5** | 0.231 | 0.462 | **0.667** |
| **mean** |  |  |  |  | 0.524 | 0.303 | **0.812** | 0.631 | 0.437 | **0.878** |

## Selected shots (shot indices, 1-based)

| Fig | GT | GPT | Qwen-8B (ZS) | AdCraft |
|---|---|---|---|---|
| S06_kmcFEZn_aSU | 1 3 6 | 1 3 6 | 2 4 5 6 | 1 3 6 |
| S09_jlx-7S4ZlbU | 1 2 3 4 5 6 | 9 | 1 2 7 8 | 1 2 3 4 5 6 |
| S10_BRv0F6pAIHg | 1 2 3 4 9 10 | 1 2 4 5 10 | 2 5 7 8 | 1 2 3 4 9 10 |
| S16_Y49mp9ICdkM | 3 13 14 15 16 | 2 13 14 15 16 | 1 4 5 6 7 8 9 10 11 12 13 | 3 13 14 15 16 |
| S20_uHYpxRu9aTw | 2 3 4 5 6 9 18 19 20 21 | 6 7 17 21 | 2 4 6 7 10 11 13 14 17 21 | 2 3 4 5 6 9 18 19 20 21 |
| S25_WLbVRrXow0Q | 1 2 3 15 16 17 18 19 20 21 22 23 24 25 | 1 4 5 7 8 15 25 | 4 7 8 15 | 1 2 3 15 16 17 18 19 20 21 22 23 24 25 |
| S36_zfMKQm93Oyo | 1 3 4 5 6 7 8 9 10 11 12 13 14 15 16 18 19 20 21 34 35 36 | 1 2 3 4 5 8 13 14 15 16 23 29 32 34 35 36 | 2 3 4 7 8 10 13 16 23 24 25 26 27 28 29 30 31 32 33 34 35 36 | 2 3 4 5 8 10 12 14 16 17 18 19 20 21 22 23 24 25 26 27 28 29 |
| S40_JyaClLbq8Kg | 1 2 3 6 9 10 11 13 14 21 22 23 24 33 34 38 39 40 | 1 2 3 6 12 13 15 25 28 31 32 34 36 39 40 | 6 7 8 12 13 19 24 35 36 37 38 39 40 | 1 2 3 6 8 13 14 15 18 21 22 23 34 35 36 37 38 39 40 |
| S05_Q1IseLTNhrw | 1 2 3 4 5 | 1 2 3 4 5 | 1 3 5 | 1 2 3 4 5 |
| S08_z8tT174R3C8 | 1 2 3 4 5 6 7 8 | 1 2 3 4 5 6 7 8 | 2 4 7 8 | 1 2 3 4 5 6 7 8 |
| S11_hEsa4o3yobc | 2 3 4 5 7 10 11 | 2 4 5 6 7 9 | 2 4 5 9 | 2 3 4 5 6 10 11 |
| S15_8VkgbvBnM_Y | 2 3 5 8 9 10 11 12 13 15 | 2 3 4 5 6 8 9 10 11 15 | 2 3 4 5 6 7 9 10 11 12 13 14 15 | 2 3 5 8 9 10 11 12 13 14 15 |
| S19_roe5Z1-A4mw | 1 4 5 6 7 8 9 10 11 12 13 14 18 19 | 1 2 3 4 5 7 8 10 11 13 14 17 18 19 | 4 7 8 15 | 1 2 3 4 5 6 7 8 9 10 11 14 16 17 18 19 |
| S22_Jg6gOKGOjpY | 5 9 11 12 14 15 17 18 19 20 22 | 5 7 9 10 12 14 15 17 18 20 21 22 | 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 | 5 9 10 11 12 14 15 17 18 20 21 22 |
| S29_rbH34q3F890 | 1 2 3 4 5 6 12 13 19 20 21 22 25 26 27 28 29 | 1 3 4 6 9 11 12 13 15 16 20 21 22 23 28 29 | 1 4 6 7 15 28 | 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 20 22 28 29 |
| S43_WilBFQo_YsM | 32 33 34 35 36 37 38 39 40 41 42 43 | 1 3 6 10 14 16 18 22 24 26 30 32 33 43 | 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 | 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 |
