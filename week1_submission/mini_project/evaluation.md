# Summarizer evaluation: five examples

This file contains five summaries generated in this ChatGPT conversation and checked against the source texts. They are not outputs from running the project's OpenAI/Gemini API code. Use this transparent reference evaluation if you cannot run the app; if the instructor specifically requires outputs from the submitted app, these examples do not replace that API run.

| # | Input text | Reference summary / facts to check | Generated output (source disclosed below) | Accuracy judgment and notes |
|---|---|---|---|---|
| 1 | The community library will extend its weekday hours from 9 a.m.–5 p.m. to 9 a.m.–7 p.m. starting April 1. Saturday hours remain 10 a.m.–2 p.m. The change follows a three-month pilot requested by local residents. | Weekday closing moves to 7 p.m. from April 1 after a three-month pilot; Saturday hours remain unchanged at 10 a.m.–2 p.m. | Starting April 1, the library will stay open until 7 p.m. on weekdays, following a three-month pilot requested by residents. Saturday hours remain 10 a.m.–2 p.m. | **Faithful.** The start date, weekday closing time, pilot, and Saturday hours match the source. |
| 2 | Northstar Bikes recalled 240 children's helmets from batch H24 after a buckle-strength test failed. Customers should stop using helmets from that batch and contact Northstar for a free replacement. The company said no injuries had been reported as of June 12. | 240 helmets from batch H24 recalled due to buckle test failure; stop use and request free replacement; no injuries reported as of June 12. | Northstar Bikes recalled 240 children's helmets from batch H24 after a buckle-strength test failed. Customers should stop using them and contact the company for a free replacement. No injuries had been reported as of June 12. | **Faithful.** The quantity, batch, reason, requested action, replacement, and injury-status date are preserved. |
| 3 | A research team tested a drought-tolerant bean variety on 18 farms in two regions during the 2025 growing season. Average yield was 12% higher than the comparison variety on farms receiving less than 400 mm of rain. The report says results may not generalize to wetter areas and calls for another season of trials. | On 18 farms, yield averaged 12% higher under <400 mm rainfall; findings may not generalize to wetter places and need more trials. | During the 2025 growing season, the drought-tolerant bean averaged 12% higher yields than the comparison variety on farms receiving less than 400 mm of rain. The trial covered 18 farms, and the report cautions that results may not apply to wetter areas and need another season of testing. | **Faithful.** The trial scope, rainfall condition, yield difference, and limitations match the source. |
| 4 | The city will close the eastbound lane of River Street between Pine Avenue and 3rd Street from 8 p.m. Friday to 6 a.m. Monday for water-main repairs. Buses will use Oak Street during the closure. The westbound lane and sidewalks will remain open. | Eastbound stretch closes for repairs during stated period; buses detour via Oak; westbound lane and sidewalks stay open. | For water-main repairs, the eastbound lane of River Street between Pine Avenue and 3rd Street will close from 8 p.m. Friday until 6 a.m. Monday. Buses will use Oak Street; the westbound lane and sidewalks will stay open. | **Faithful.** The location, closure times, reason, bus detour, and open routes are retained. |
| 5 | A 2024 survey of 620 remote workers found that 58% preferred a hybrid schedule, 27% preferred fully remote work, and 15% preferred office-based work. The survey was conducted by the fictional Workplace Patterns Lab; respondents volunteered online, so the findings are not a representative estimate of all workers. | Survey of 620 volunteers: 58% hybrid, 27% remote, 15% office; voluntary online sample is not representative of all workers. | In a 2024 online survey of 620 volunteer remote workers, 58% preferred hybrid work, 27% fully remote work, and 15% office-based work. Because respondents volunteered, the results are not representative of all workers. | **Faithful.** The year, sample size, percentages, and non-representative-sample caveat match the source. |

## Rating method

- **Faithful:** all material claims are supported and important caveats/quantities are preserved.
- **Partly faithful:** no major false claim, but a material fact or caveat is missing or unclear.
- **Unfaithful:** a material claim, number, date, or relationship is contradicted or invented.

**Source disclosure:** These five summaries were generated in this ChatGPT conversation, not by running this project's OpenAI/Gemini API code. The judgments below compare each summary with its source; do not label these as API outputs.

Record provider, model name, date, summary-length setting, temperature, and any prompt changes here:

- Provider/model: ChatGPT in this conversation; exact model label not recorded in the evaluation output
- Date: 10 December 2026
- Settings: concise summaries; no API temperature setting available
- Overall observation: All five summaries preserve the key source facts and caveats in this review. This is a reference review of ChatGPT outputs, not an API test of the submitted application.

## Edge-case checks

- Empty input: app should show a validation message and make no API call.
- Excessively long input: app should show a clear message and request a shorter input before the API call.
- Short, medium, and detailed length options: compare output lengths and verify each remains grounded in the source.
