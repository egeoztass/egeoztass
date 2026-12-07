![Ege Öztaş · Independent AI Researcher · Lean 4, formal proofs and AI agents](./trefoil.svg)

## How far can AI get when every proof has to compile?

I worked with Codex and Claude on [Erdős problem #461](https://www.erdosproblems.com/461). We formalized two lower bounds in Lean 4. The part that keeps me curious is the gap between them and the original question.

For a window of a million consecutive positive integers, our first proof guarantees at least **1,000 distinct smooth components**. The question asks whether the count always grows at least linearly with the window length. Neither proof gets us there.

[**Read the Lean proofs ↗**](https://github.com/egeoztass/erdos-461-lean/blob/v0.1.0/Solution.lean)　·　[Statements and sources](https://github.com/egeoztass/erdos-461-lean#statements)　·　[AI contributions](https://github.com/egeoztass/erdos-461-lean#human-direction-ai-assistance-and-review)

### Away from the whiteboard

- [**Maintainer Queue**](https://github.com/Bunch-Studio/maintainer-queue) · I work on tools that let AI agents pick up tasks while maintainers keep the final say.
- [**Checkmate**](https://github.com/bluewave-labs/Checkmate) · I added [SMS alerts](https://github.com/bluewave-labs/Checkmate/pull/3534) and fixed a case where [email failures went unreported](https://github.com/bluewave-labs/Checkmate/pull/3837).
