# Paper 6 Review

## Summary

This paper tries to make LLM-based fault localization work on large Java projects. SBFL is cheap but not very accurate, learning-based tools need a lot of training data, and LLMs struggle because the coverage data is too big for their token limit and they lose track of calls between methods.

The idea is LLM4FL, which uses three LLM agents that copy how a developer debugs. The input is the failing test, its stack trace and the covered methods, and the output is a ranked list of suspicious methods with a reason for each. The Context Extraction Agent sorts the covered methods with Ochiai, splits them into groups that fit the token limit, and picks the most suspicious ones in each group based on a short failure reason it writes. The Debugger Agent then reads these methods, and the Reviewer Agent criticizes and re-ranks the result.

They used 675 faults in Defects4J, measured Top-1, 3, 5 and 10 at the method level, and compared against Ochiai, DeepFL, Grace, DepGraph, AutoFL and SoapFL. The result shows that LLM4FL finds 326 faults at Top-1, which is 18.55% more than AutoFL and 4.82% more than SoapFL, at about $0.05 per fault, but DepGraph is still better at every Top-N.

The takeaway is that splitting coverage, following the call graph and self-review all help LLM fault localization without training, and that the input order matters a lot.


## Strengths

- Each design choice is tied to a clear LLM problem (token limit, long inputs, missing call relations), and Table 1 compares it clearly.
- The evaluation is large (675 real faults, 14 projects) and covers various baselines.
- The ordering study (RQ3) is a useful and simple finding that other LLM tools that take a list as input can use.


## Weaknesses

- The supervised DepGraph beats LLM4FL at every Top-N, and Grace beats it at Top-5 and Top-10, so "outperforms supervised techniques" in the abstract is only partly true.
- Every result comes from a single run with GPT-4o-mini at temperature 0, with no repeated runs or statistical tests.
- The best result (LLM4FL with DepGraph order) needs DepGraph, which needs training, so it loses the "no training" benefit.



## Comments



### Novelty

- Most parts already exist on their own, so the new part is how they are combined for repository-level fault localization.
- Using the call graph as a tool lets the agent navigate the code in a structured way, which is different from AutoFL and SoapFL.
- Showing that method order changes the result in fault localization is new.



### Rigor

- The same LLM4FL setup gives different numbers in different places, which suggests the runs are not fully stable.
- Data leakage is only argued away by citing another study and hiding project names, even though Defects4J is very well known and likely seen in training.
- The Reviewer Agent produces explanations and possible fixes, but their quality is never evaluated.



### Relevance

- Debugging is expensive and many projects don't have training data, so a training-free tool that works at the repository level is useful in practice.
- The low cost ($0.05 per fault) makes it realistic to run on every failing test.
- Only Java and only one LLM were tested, so it is unclear if the results hold for other languages or models.



### Verifiability and Transparency

- Defects4J and GZoltar are public, and the model version and temperature are given, which helps replication.
- The prompts shown are described as "simplified", and no code or replication package is mentioned, so the exact setup can't be reproduced.
- Important settings are missing, such as the iteration limit for the Reviewer Agent and how many methods are picked per group.



### Presentation

- The paper is well organized, and Figure 1 and Figure 2 make the pipeline easy to follow.
- There are several mistakes and leftovers from the template, such as CS concepts.
