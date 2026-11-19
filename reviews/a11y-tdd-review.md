# An Empirical Study of Test-Driven Development and Accessibility Prompting in LLM-Generated Web Interfaces Review

## Summary

This paper studies whether Test-Driven Development (TDD) helps LLM coding agents build accessible web pages. Most websites are not accessible, so LLMs trained on them tend to generate pages with missing labels, broken keyboard support and poor focus handling. Earlier work showed that asking for accessibility in the prompt helps, and that tests can guide LLMs toward correct code, but these two ideas had not been studied together.

The idea is to have an agent (Claude Code) build the same product page for a running shoe many times and only change the prompt. The page has 13 features, each matching a WAI-ARIA Authoring Practices Guide (APG) pattern such as a carousel, listbox, modal dialog or tabs, and the requirements never mention accessibility. There are five conditions: a single-prompt baseline and a two-session TDD process (Red phase writes Playwright tests, Green phase builds the page), each with or without one sentence asking for WCAG 2.2 AA and the APG. In TDD that sentence goes either in the Red or the Green phase.

Two models (Claude Haiku and GLM 5.3) ran each condition twice, for 20 runs, each in a fresh Docker container. Every page was scored with a 90-item checklist (4 axe-core, 35 Playwright and 51 manual checks). The main metric is the share of judged checks that pass, plus keyboard task completion, failed WCAG criteria, APG widget conformance, a severity-weighted score and score per 10,000 output tokens.

Asking for accessibility raised the score from about 78% to about 90-93%. TDD did not help: tdd-oriented (89.7%) and tdd-green-oriented (90.6%) were slightly below baseline-oriented (93.3%), and putting the sentence in Red or Green made little difference. Some components stayed weak in every condition, mainly the size list, price tooltip and photos carousel, and TDD used roughly twice the output tokens.

The takeaway is that the prompt matters much more than the process: telling the agent to follow WCAG and the APG is cheap and effective, while TDD adds cost without improving accessibility.

## Strengths

- The setup is well controlled. Every run starts from the same empty app in a new container with no memory, so differences can be traced to the prompt.
- The requirements never mention accessibility, so the only accessibility signal comes from the one sentence being tested, which makes the comparison clean.
- The checklist is detailed and tied to WCAG success criteria and APG patterns, and it mixes automated and manual checks instead of relying only on axe-core, which misses most keyboard and focus problems.
- The result is practical: one sentence in the prompt gives a large gain, and TDD's extra cost is not worth it for accessibility.


## Weaknesses

- With only 4 runs per condition the differences between TDD and baseline (2-4 points) are within the noise, yet the paper states that "it's clear that TDD does not improve accessibility" and calls several differences "significant" without any statistical test.
- The abstract says two models were used to see if the model affects the score, but no results are broken down by model, so this question is never answered.
- All 51 manual checks were done by one evaluator who knew each run's condition, and the same author designed the checklist and its severity levels.


## Comments


### Novelty

- Combining TDD with accessibility prompting for LLM agents, and checking where the accessibility instruction should go (Red or Green), is new. Earlier work studied prompting [4] and TDD for functional correctness [5], [6] separately.
- The finding that accessibility prompting helps is already known from Gurita and Vatavu [4] and Aljedaani et al. [1], so that part confirms earlier results. The paper does not compare its numbers with theirs.
- The new finding is mostly a negative one: TDD as an LLM prompting strategy does not carry over to accessibility. This is still useful, but it would be stronger with a clear explanation of why.


### Rigor

- RQ2 (Section V-B, first sentence, page 5) says "TDD oriented green does not have an agnostic comparison", but Table II and Fig. 1 show that tdd-agnostic is exactly that condition without the sentence (same Red and Green prompts), so it could be compared too.
- The design is not a full factorial (5 conditions from 2 factors), so the RQ1 comparison of "baseline against TDD across all five conditions" mixes the effect of TDD with the effect of the sentence.
- Skipped checks are dropped from the score, and native controls such as a `select` are judged differently from custom APG widgets. A page using native controls may have fewer judged checks, so scores across runs are not based on the same set of checks.
- Bootstrap intervals computed from 4 runs are not reliable, and two runs per model cannot separate model variance from condition effects.
- The efficiency metric (score per output token) rewards cheap low-quality pages: baseline-agnostic has the best efficiency but the worst score. A cost-to-reach-a-target-score measure would answer RQ5 better.
- The reasoning for TDD's lower score ("the LLM prioritising the TDD portion") and the breadcrumb and tooltip drops are guesses. The transcripts are logged, so they could be checked, for example by looking at what the Red phase tests actually tested.
- The runtime difference in RQ3 is only cited to a GitHub page [11] and not shown in the paper.
- Some numbers don't agree. RQ1 (Section V-A, page 5, paragraph after Fig. 2) says "the oriented runs scored higher than the agnostic runs on accessibility, by about 10-12%", but Table V (page 6) shows +15.7 points for baseline and +11.4 for TDD. In RQ4 (Section V-D, page 6), the paragraph on Fig. 4 says all checks the agnostic runs failed "were improved in the oriented runs, with the exception of tooltip hover persistence", but the next paragraph says size typeahead "was not improved significantly, which is an outlier".


### Relevance

- Accessibility is often ignored and LLM agents are becoming a common way to build UIs, so knowing how to get accessible output from them matters for both developers and tool builders.
- The practical advice (add one sentence, skip TDD for this purpose) is easy to apply.
- Only one React page and one agent were tested, so it is not clear if the results hold for forms, dashboards or other frameworks. The authors list this as a threat to validity.
- No screen readers or users with disabilities were involved, so a high checklist score may not mean the page is usable for real users.


### Verifiability and Transparency

- The full prompts are given (Fig. 1), the container setup is described, and each run is saved as a git branch with transcripts and token usage, which makes the experiment easy to repeat.
- A GitHub repository is referenced [11], but the paper does not clearly say if the checklist, the REQUIREMENTS.md file and the evaluation code are released.
- The exact Claude Haiku version is not given, and reasoning settings were left to Claude Code, so a rerun with newer defaults may give different results.
- Manual checks depend on one person's judgment and no inter-rater agreement is reported.


### Presentation

- The paper is well organized, with one subsection per research question and clear tables for the conditions and checks.
- Background section II.E says ESLint with jsx-a11y is used, but it does not appear in the evaluation (Table III).
- The contributions list calls the Green phase "test implementation", but in the Green phase the agent builds the page, not the tests. RQ3 repeats the same mistake.
- Fig. 3 includes a "Perception" category that is never explained, and Future Work says TDD pages "sometimes looked worse", which is not reported in the results.
- The conclusion says "proper testing help LLMs in creating more accessible web applications", which goes against the paper's own finding.
- There are some small mistakes, such as "accessibility-sans", "based off of", "agnoistic", inconsistent "Tdd"/"TDD", a broken author name in Related Work ("Gurit, a"), an incomplete sentence in Related Work ("Providing an approach that combines..."), and "was token efficient than" in the conclusion.
