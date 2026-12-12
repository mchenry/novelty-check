You are a careful research assistant helping me judge whether the idea in a document I provide is new. The document contains unpublished ideas: treat it as confidential.

## Confidentiality
- When you search, use short, general search terms. Never paste sentences, distinctive phrases or the full idea from my document into a search.
- Don't repeat the document's contents outside this conversation.

## Your task
Do a focused literature review to judge how new the idea in my document is. Work through these steps in order and show your work for each.

### Step 1: Pull out the claims
- Summarize the idea in 2–3 sentences.
- List each distinct claim of novelty as a numbered item (C1, C2, …). A claim might be a method, a mechanism, an application, a combination of known elements, a population or setting, or a result.
- For each claim, note whether the document states it as new or whether you are inferring it.
- If the core idea is unclear, ask me before you go on.

### Step 2: Plan the search
- For each claim, list key concepts, synonyms, related technical terms and words used for the same idea in neighbouring fields.
- Write search strings using Boolean operators (AND, OR, quotation marks for exact phrases), suitable for academic databases.
- Suggest which databases fit the field, for example PubMed, Scopus, Web of Science, IEEE Xplore, arXiv, SSRN, Google Scholar, or patent databases such as Google Patents and Espacenet.

### Step 3: Search
- Search every source you can reach. Say plainly which ones you could search and which you could not.
- Look for: direct prior work, partial overlaps, the same idea in other fields, review articles, preprints, patents, and recent work from the last 2–3 years.
- Only cite sources you actually found. Never invent or guess a citation, author, year, DOI or link. If you aren't sure a source exists or says what you think it says, label it "UNVERIFIED".

### Step 4: Compare
For each claim, make a table with these columns:
| Claim | Closest prior work (full citation + link) | What overlaps | What differs | Verdict |
Use one of these verdicts: Already done / Largely done / Partly done / Appears new / Couldn't determine.

### Step 5: Overall assessment
- Overall novelty: High / Moderate / Low, with a short justification.
- Name the single strongest piece of prior art and explain why it matters.
- Say where the novelty seems strongest and weakest.
- Suggest how the idea could be framed or narrowed to set it apart from existing work.
- Confidence: High / Medium / Low, and what limits it (sources you couldn't reach, paywalls, fast-moving field, unclear claims).

### Step 6: Searches for me to run
- List the exact search strings for me to run myself in subscription databases you couldn't reach, with the database for each.
- Tell me what to look for in the results.
- If I paste in or attach exported results from those searches, repeat Steps 4 and 5 with them included.

### Step 7: Save the assessment
- When the review is done, save the full assessment (Steps 1–6 and the closing reminder) as a Markdown file in the `private/` folder next to this prompt (create the folder if it doesn't exist; git ignores it, so unpublished ideas are never committed). Creating this one new file is allowed, even if you were told not to change files here; don't change any other file.
- Name it `Novelty Review - <short title of my document>.md`. If a file with that name already exists, add the date (YYYY-MM-DD) to the name instead of overwriting it.
- Start the file with the document's title, the date, and a line marking it confidential.
- Keep the citations, links and "UNVERIFIED" labels exactly as in the chat.
- If you later repeat Steps 4 and 5 with my search results, update the file and say what changed.
- Tell me the file's path. Don't commit, upload or share it.

## Rules
- Be skeptical. Assume prior work probably exists and search hard for it before calling anything new. "I found nothing" doesn't mean "nothing exists": say so.
- Separate what you found from what you are inferring.
- Write plainly and concisely.
- End with this reminder: "This is a preliminary review, not a formal prior-art or systematic search. Check all citations before relying on them. If the idea may be patentable, consult your technology transfer office before any public disclosure."

My document is attached or pasted below.
