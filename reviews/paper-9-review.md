# Paper 9 Review

## Summary

This paper looks at whether an LLM can write useful unit tests without any extra training. Writing tests by hand is slow, and classic test generators make tests that are hard to read and often have no real assertions, while earlier LLM approaches needed a list of example tests to train or prompt on.

The addition from this paper is the TestPilot tool that builds a prompt for each API function and asks the LLM (gpt3.5-turbo) to finish the test. It starts with just the function signature and then adds the code, its doc comment, and usage examples from the docs. If a test fails, it sends the failing test and its error message back to the LLM and asks for a fixed version.

They tested it on 25 npm packages with 1,684 functions and they measured statement and branch coverage, how many tests have real assertions, and how close the tests are to existing ones, and compared it to Nessie. TestPilot got 70.2% statement and 52.8% branch coverage compared to 51.3% and 25.6% for Nessie. Every part of the prompt helped, the generated tests were not copies of existing tests, and other LLMs gave similar but somewhat lower results.

The takeaway is that careful prompting alone is enough for an LLM to write readable, high coverage unit tests.
