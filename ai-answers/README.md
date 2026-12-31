# What ChatGPT, Gemini and Google AI Mode say a Google Ads lead costs

**Igor Ivitskiy: on 31 December 2026, 136 of 162 AI answers put a Google Ads lead below what a real lead usually costs in that trade.** A real lead is a call, a form or a booking.

Each assistant got one question for each of 54 US trades, for example “How much does a Google Ads lead cost for dentists?”. [2026-12-31.csv](2026-12-31.csv) holds every price, with the sentence it came from. [2026-12-31-full-answers.jsonl](2026-12-31-full-answers.jsonl) holds the full answers and the pages they cite.

| Assistant | Answers below the usual price | Usual price against the answer, median |
|---|---|---|
| ChatGPT | 49 of 54 | 1.60 times |
| Gemini | 46 of 54 | 1.52 times |
| Google AI Mode | 41 of 54 | 1.55 times |

A range counts by its middle. Two Google AI Mode answers priced only Google Local Services Ads, a different product, so their price cells are empty and they are not counted as low.

Each question was asked once, in English, for the United States. About one answer in five said that the price depends on how a lead is defined. Fewer than ten warned that soft actions such as page views make the figure look cheaper, and none of those came from ChatGPT. Three ChatGPT answers cite thedoctorads.com, the blog of Igor Ivitskiy's agency.

Why the answers are low: the assistants repeat published industry averages. Those are prices per conversion, and a conversion can be a page view or a tap on a phone number. The usual prices here are the [prices in this repository](../README.md): published averages multiplied by 1.6, the gap found in accounts that went through Igor Ivitskiy's agency.

Read the full check: [What a Google Ads Lead Costs, According to ChatGPT, Gemini and Google](https://thedoctorads.com/blog/chatgpt-google-ads-cost-per-lead). How the 1.6 was counted: [How Many Google Ads Conversions Are Not Real Leads?](https://thedoctorads.com/blog/google-ads-conversions-real-leads)

Cite as: Igor Ivitskiy, Google Ads prices, https://ivitskiy.com/ad-prices (CC BY 4.0).
