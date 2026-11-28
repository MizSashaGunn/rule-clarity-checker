# Rule Clarity Checker

Paste a QA rule and see what would make two graders, or an AI, score it differently, with a suggested fix for each problem.

**Live page:** https://mizsashagunn.github.io/rule-clarity-checker/

## What it checks

- **Vague words**, like "professional", "appropriate" or "good"
- **Feelings instead of behaviour**, like "showed genuine empathy" or "tried to"
- **Times without numbers**, like "promptly" or "timely"
- **Two checks in one**, like "verified the account **and** offered a callback"
- **Absolute words**, like "always", "never" or "every"
- **Missing N/A rules** for situations that don't happen on every call, such as holds, transfers or refunds
- **Undefined terms**, like acronyms or quoted model names
- **Nothing a grader can hear**: no observable action
- **No pass rule**: it doesn't say what passes
- **Too long**: over 30 words

It checks up to 20 rules at once, highlights the problem words, suggests a "Pass if… N/A if… Fail otherwise" pattern, and downloads a report.

## Why

If a rule can be read two ways, two graders will score the same call differently, and so will an automated system. This is applied philosophy: the study of definitions, put to work on QA.

The checks are simple word-based guides, not a final judgement. Always have a person review important rules.

## Privacy

The page saves nothing and sends nothing: no cookies, analytics or tracking. It uses your device's built-in font and loads nothing from other websites. The live site is hosted on GitHub Pages, and GitHub may log visitors' IP addresses for security. See the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Credits

Made by Sasha Gunn. Built with [Claude](https://claude.ai). Released under the [MIT License](LICENSE). All examples are generic or made up.
