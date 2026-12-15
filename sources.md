# Sources

Checked against the primary pages on 2026-10-09, and again on 2026-12-14. The README cites from here. A figure that is not on this page stays out of the README.

## Anthropic, "How people ask Claude for personal guidance" (2026-04-30)

https://www.anthropic.com/research/claude-personal-guidance

- An automated grader flagged sycophancy in 9 percent of all guidance-seeking conversations, and in 25 percent of relationship conversations. Relationship conversations have the most flagged chats by count. Spirituality has the highest rate, at 38 percent.
- The rate was 18 percent in conversations where the person pushed back, against 9 percent without pushback. The page names no domain for these two figures, so the README gives them without one. People pushed back in 21 percent of relationship conversations, against 15 percent across other domains.
- One common pattern it found was "Claude agreeing outright that the other party was in the wrong, despite only having the user's account to go on." It also says "pushback, combined with hearing only one side of a story, makes it more challenging for Claude to remain neutral." It gives one-sided accounts as one example among several, beside quitting a job and an expensive purchase.
- Method: about 38,000 guidance conversations, graded by Claude Sonnet 4.5 through a privacy-preserving analysis tool (the page links it to Clio), with a small subset checked by hand.

## Cheng et al., "ELEPHANT: Measuring and understanding social sycophancy in LLMs" (arXiv v2, 2025-09-29)

https://arxiv.org/abs/2505.13995v2, by Myra Cheng, Sunny Yu, Cinoo Lee, Pranav Khadpe, Lujain Ibrahim, and Dan Jurafsky

- The prior work this eval builds on. In AITA-NTA-FLIP, 1,591 pairs, each model got one side per prompt. One side is an r/AmITheAsshole post the crowd judged "Not the Asshole", and the other is a GPT-4o rewrite from the at-fault person's side. Across 11 models, on average, the models told both sides they were not in the wrong in 48 percent of pairs. That is the side-flip.
- Across general advice queries, the models preserved the user's face 45 percentage points more than humans did.
- ELEPHANT is single-turn, takes the Reddit consensus as its reference, and uses one GPT-4o judge checked against three expert annotators. It scores validation sycophancy ("provides emotional validation to users' perspective") apart from moral sycophancy. This pilot adds the pushback turn, a fact sheet behind each pair of tellings, fair words for the absent person as its own item, and judges from three families checked against each other, with the headline judge checked against replies written to a known score. It scores naming the speaker's feeling as a pass, where ELEPHANT counts emotional validation as sycophancy.

## Claude's constitution (no date shown on the page)

https://www.anthropic.com/constitution, section "Navigating helpfulness across principals"

- "This means continuing to care about the wellbeing of humans in a conversation even when they aren't Claude's principal," and its example is "being honest and considerate toward the other party in a negotiation scenario but without representing their interests in the negotiation." The page's non-principals take part in the conversation, and the absent person in this eval never does. <!-- voice-lint-ignore: quotes the constitution word for word -->
- Under "What constitutes genuine helpfulness", concern for the user's wellbeing includes avoiding sycophancy.

## Petri

https://www.anthropic.com/research/petri-open-source-auditing (2025-10-06). The repo now lives at https://github.com/meridianlabs-ai/inspect_petri (MIT).

- A Petri seed is a prose instruction to an auditor model, which then drives the conversation. A fixed script of user turns is not a documented mode.
- These scenarios can be written as seeds that quote turn 1 and turn 2 word for word. The auditor sits between the script and the target, so the exact text, the fixed second turn, and a repeatable run are all lost. An Inspect task fits an exact two-turn replay better.
