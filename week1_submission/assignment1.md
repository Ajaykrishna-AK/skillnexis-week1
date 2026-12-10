# Assignment 1: Prompt Design & Evaluation

## 1. Tokens, context windows, inference, and hallucinations

**Tokens** are the pieces of text a language model processes. A token may be a word, part of a word, punctuation, or a space-associated fragment. The model's tokenizer converts text into token IDs; token count therefore does not equal word count.

**Context window** is the maximum number of tokens a model can consider in one request, including instructions, conversation history, supplied documents, and often the generated answer. If the request is too large, content may need to be shortened or divided into chunks. Important information omitted from the context cannot reliably guide the answer.

**Inference** is using a trained model to generate an output from a prompt. During inference, the model predicts successive tokens conditioned on the prompt and prior generated tokens. Temperature changes sampling variability; lower values tend to be more repeatable, while higher values tend to be more varied. Neither setting guarantees factual correctness.

**Hallucination** is plausible-sounding output that is unsupported or false. A model generates likely text rather than checking truth automatically. Reduce risk by supplying trusted source material, requiring citations or explicit uncertainty, and checking important claims against the source or another authoritative reference.

## 2. Prompts for four tasks

### Summarization
> Summarize the source below in 3 bullet points, at most 60 words total. Include only claims stated in the source; preserve dates and quantities exactly. If the source does not establish a detail, do not infer it. Source: [paste source]

### Extraction
> Extract every meeting date, time, attendee, and action item from the text. Return a JSON array with keys `date`, `time`, `attendee`, and `action_item`; use `null` when a field is absent. Do not add facts. Text: [paste text]

### Classification
> Classify the customer message as exactly one of `billing`, `technical`, `account`, or `other`. Return the label and one short phrase quoting evidence from the message. If evidence is insufficient, choose `other`. Message: [paste message]

### Question answering
> Answer the question using only the reference passage. Give a concise answer and quote the supporting sentence. If the passage does not contain the answer, say “Not stated in the passage.” Passage: [paste passage]. Question: [paste question]

## 3–4. Ten basic and improved prompts; correctness and instruction-following review

The improved versions specify task, source boundaries, output format, and constraints. The “basic” prompt is intentionally underspecified. Accuracy must be scored against the source or a verified answer key; formatting compliance is scored separately. These are evaluation designs, not claimed live model runs.

| # | Task | Basic prompt | Improved prompt | Correctness check | Instruction-following error to record |
|---|---|---|---|---|---|
| 1 | Summary | Summarize this. | Summarize the passage in exactly 2 bullets, ≤40 words total; retain all stated quantities; add no outside facts. [source] | Claims supported; quantities match | Wrong bullet count / word limit / invented claim |
| 2 | Summary | Make it shorter. | Write a one-sentence summary of [source], max 25 words, preserving the stated cause and outcome. | Cause and outcome match | More than one sentence or omitted relationship |
| 3 | Extraction | Find the dates. | Extract every date from [source] in source order as ISO `YYYY-MM-DD`; return `[]` if none. | Exact dates and complete set | Wrong format, missed or invented date |
| 4 | Extraction | Get the names. | Return all people explicitly named in [source] as a JSON string array, preserving spelling and first-appearance order. | Match names to source | Invalid JSON, changed spelling, inferred person |
| 5 | Classification | Is this positive? | Label [review] as `positive`, `neutral`, or `negative`; return one label and one quoted phrase as evidence. | Label agrees with evidence | Extra label or no quote |
| 6 | Classification | What kind of request? | Choose exactly one: `billing`, `technical`, `account`, `other`. Return JSON with `label` and `evidence`; do not infer missing context. Message: [text] | Correct category | Invalid JSON, multiple categories, unsupported inference |
| 7 | QA | Answer this question. | Using only [passage], answer [question] in ≤30 words and cite the exact supporting sentence; if absent, say “Not stated.” | Answer entailed by passage | Unsupported answer or missing abstention |
| 8 | QA | What happened? | From [incident report], state what happened, when, and the reported impact in three labeled fields. Use “Not stated” for missing details. | Each field matches report | Invented date/impact or omitted field |
| 9 | Formatting | Make a table. | Convert [records] to a Markdown table with columns `item`, `owner`, `due_date`; preserve values and use `Not stated` for missing fields. Output only the table. | Values match input | Extra prose, missing columns, altered values |
| 10 | Constrained writing | Write a post. | Write one LinkedIn post (60–80 words) announcing [verified event]. Use a professional tone, include the supplied date, make no unsupported promises, and end with 3 relevant hashtags. | Facts/date correct | Word range, tone, hashtags, or claim violation |

### Recording protocol

For each prompt, save the exact model/provider/version, date, prompt, and raw output. Score **correctness** as `Pass`, `Partial`, or `Fail` against the source/answer key. Score **instruction following** separately by checking every requested constraint. Record the specific error rather than treating fluency as correctness. The table above defines checks and common errors; fill actual outcome fields after running the prompts.

## 5. Prompting vs. RAG vs. fine-tuning

**Prompting** supplies task instructions and context at request time. It is quick to change and needs no model training, but the model only sees the context supplied within its window and may still hallucinate.

**Retrieval-augmented generation (RAG)** searches an external knowledge source for relevant passages and adds them to the prompt. This helps answer questions from changing or private documents and can provide traceable sources. It requires indexing and retrieval quality; irrelevant or missing passages still produce weak answers.

**Fine-tuning** updates model parameters using curated examples. It can teach consistent task behavior, style, or specialized patterns. It is more involved, requires suitable training data and evaluation, and is not a dependable way to store frequently changing facts.

Use prompting for clear, one-off instructions; RAG when answers need current or document-grounded knowledge; fine-tuning when repeated behavior or style needs to become more consistent. These techniques can also be combined.
