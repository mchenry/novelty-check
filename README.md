# novelty-check-prompt

A reusable AI prompt for a preliminary literature review that judges whether a research idea is new.

Give an AI assistant a document describing your idea. It pulls out what the document claims is new, searches for related prior work, compares each claim against what it finds, and gives an overall novelty assessment with citations. It also writes search strings for you to run yourself in subscription databases the assistant can't reach.

> **This is a preliminary review, not a formal prior-art search or systematic review.** It helps you find related work faster; it does not replace your own reading, a librarian, or a patent attorney.

## What it does

1. **Pulls out the claims.** It summarizes the idea and lists each distinct claim of novelty (C1, C2, …).
2. **Plans the search.** It builds keywords, synonyms, terms from neighbouring fields and Boolean search strings, and suggests which databases fit the field.
3. **Searches.** It searches the sources the assistant can reach and says which ones it couldn't.
4. **Compares.** For each claim, a table shows the closest prior work, what overlaps, what differs and a verdict: *Already done / Largely done / Partly done / Appears new / Couldn't determine*.
5. **Gives an overall assessment.** Novelty rating, strongest prior art, framing suggestions and a confidence level.
6. **Writes searches for you to run.** Exact search strings for subscription databases, plus a way to feed your exported results back in.

## How to use it

### Option 1: one click into Claude (Claude desktop app)

These launchers open a new Claude session on this folder with the prompt ready. Claude asks you to confirm the folder, and the first message is typed in for you. Nothing is sent until you press Enter.

- **Mac:** double-click **`Ask the Advisor.app`**.
- **Windows:** double-click **`Ask the Advisor.bat`**.

Claude then asks for your document. You can paste it in, or give the path to a file. If you keep documents in this folder, put them in `private/`, which git ignores, so unpublished ideas are never committed.

You need the [Claude desktop app](https://claude.ai/download); if it isn't installed, the launcher offers to take you to the download page. The confidentiality advice below still applies: use an account your institution has approved for unpublished work.

**Mac: the first time you open the app.** The app is signed only for the computer it was built on, so macOS may refuse to open a copy downloaded from GitHub. Either right-click (or Control-click) the app, choose **Open** and confirm (or use **System Settings → Privacy & Security → Open Anyway**), or build it yourself in a few seconds, with nothing to install:

```bash
bash launcher/build.sh
```

The launchers read `Prompt.md` each time they open, so you don't need to rebuild anything after editing the prompt.

### Option 2: any AI assistant

1. Open an AI assistant that can search the web. **For unpublished ideas, use one your institution has approved for confidential material** (see below).
2. Copy the contents of [`Prompt.md`](Prompt.md) into one of these:
   - a saved prompt or custom instructions,
   - a project's instructions, if your assistant supports projects, or
   - the first message of a new conversation.
3. Attach or paste the document that describes your idea.
4. Read the results and **check every citation** by opening the link and confirming the source exists and says what is claimed.
5. Run the Step 6 search strings in your library's databases, export the results (titles and abstracts are enough) and give them back to the assistant. Ask it to redo Steps 4 and 5 with them included.
6. Push back in conversation, for example:
   - "Search the mechanism in other fields, not just this application."
   - "Is C2 really new, or a new combination of known parts?"
   - "Look for preprints and patents from the last two years."

## Confidentiality and disclosure

Ideas you check with this prompt are usually unpublished. Before using it:

- **Use an approved AI environment.** Choose an institutional or enterprise account whose terms say your data isn't used for training. Avoid personal consumer accounts for confidential work.
- **Searches reveal the idea.** The prompt tells the assistant to search with short, general terms rather than sentences from your document. Watch what it sends.
- **Possibly patentable ideas:** Talk to your technology transfer office or a patent attorney **before** sharing the idea with any outside service, AI included.
- **Don't commit your documents or results to this repository.** If you add examples, use made-up ideas.

## Limits

- AI assistants can **misstate or invent citations**. The prompt tells the assistant to mark unsure sources as `UNVERIFIED`, but you still need to check every one.
- Coverage depends on what the assistant can reach. Paywalled databases usually need your own searches (Step 6).
- Results vary from run to run. Run it again or ask follow-up questions for important decisions.
- "Nothing found" doesn't mean "nothing exists".

## Why a prompt and not an app?

Judging novelty is a matter of judgment: reading, comparing and weighing overlap, with a person reviewing every result. A prompt adapts to each idea and field, costs nothing to change, and needs no credentials or hosting. If this were used by many people, needed an auditable search record, or ran through institutional database APIs, an application around the search step would start to make sense.

## Repository contents

| File | Purpose |
|---|---|
| `Prompt.md` | The prompt to copy into your AI assistant |
| `README.md` | This file |
| `Ask the Advisor.app` | Mac launcher for the Claude desktop app |
| `Ask the Advisor.bat` | Windows launcher for the Claude desktop app |
| `launcher/open-prompt.sh` | What the Mac launcher runs: finds the prompt and builds the `claude://code/new` link that opens Claude |
| `launcher/main.applescript` | Source for the Mac launcher |
| `launcher/build.sh` | Rebuilds the Mac launcher with macOS's built-in tools |
| `.gitignore` | Keeps `private/` (your documents and results) out of git |

The launchers are general purpose and not tied to this prompt: copy `Ask the Advisor.app`, `Ask the Advisor.bat` and the `launcher/` folder unchanged into any folder that holds a prompt, and they open a Claude session for that prompt. They choose the prompt file like this: `Prompt.md` in any capitalization if there is one, otherwise the only `.md` file besides `README.md`. Adding a `first-message.txt` replaces the standard first message. If you change how the launchers work, change both `launcher/open-prompt.sh` and `Ask the Advisor.bat`, then rebuild the Mac app with `bash launcher/build.sh`.

## Contributing

Suggestions are welcome through issues or pull requests, especially:
- improvements to the search and comparison steps,
- field-specific database suggestions,
- examples using **made-up** ideas.

## License

<!-- Choose one, e.g. MIT or CC BY 4.0, and add a LICENSE file. -->
