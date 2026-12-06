
# AI Model API Pricing

API prices for 95 AI models (language, reasoning, coding, multimodal, OCR, speech and more), per million tokens in US dollars, checked between 2026-10-22 and 2026-12-01.

Compiled by [ReviewRamble](https://www.reviewramble.com). Findings and charts: [AI model API prices compared](https://www.reviewramble.com/research/ai-model-pricing). The live table is updated as prices change; this file is a snapshot.

## Columns

| Column | Meaning |
|---|---|
| name | Model name |
| provider | Company that makes the model |
| category | language, reasoning, coding, small, multimodal, ocr, speech, etc. |
| openWeights | true if the weights are openly downloadable |
| contextWindow | Context window as stated by the provider |
| input | USD per 1M input tokens |
| output | USD per 1M output tokens (blank if not billed per token) |
| cachedInput | USD per 1M cached input tokens, where offered |
| blended | (3 x input + output) / 4, a typical chat and agent mix |
| from | Where the price was checked (provider API page or hosting platform) |
| checked | Date the price was last checked |

## Notes

- Prices change often. Check `checked` and the provider before relying on a figure.
- Models billed per image, per second or per request are listed with whatever per-token rate applies, or left blank.

## License and citation

CC BY 4.0. Please credit "ReviewRamble, AI model API pricing" with a link to https://www.reviewramble.com/research/ai-model-pricing.

## Mirrors

- Hugging Face: https://huggingface.co/datasets/reviewramble/ai-model-pricing
- Kaggle: https://www.kaggle.com/datasets/reviewramble/ai-model-api-pricing-95-models-dec-2026
- Zenodo: https://zenodo.org/records/24907731 (DOI [10.5281/zenodo.24907731](https://doi.org/10.5281/zenodo.24907731))
