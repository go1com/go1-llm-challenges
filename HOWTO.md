# Adding a challenge

This document explains how to add a candidate-facing LLM interview challenge to this repository.

1. Create a directory under `challenges/<role>/<challenge-name>/`, using a clear, lowercase, hyphenated name. Reuse an existing role directory when appropriate.
2. Add a `README.md` that sets out the scenario, task, time available, permitted tools and any information needed to understand the supplied data. Allow candidates to choose an approach and output that suits the exercise.
3. Add the synthetic data and other files needed at the start of the exercise. Define important fields, time windows and known limitations. Never include real customer, employee or confidential company data.
4. Keep answer keys, evaluation notes and any material intended to be introduced later in the interviewer's private materials, outside this repository. A public repository should not contain secrets or private interview material, including in Git history.
5. Check the files and instructions independently. Pilot the exercise with representative interviewers and people at the target level, including a timed trial, before adopting it. Review accessibility and make reasonable accommodations available.
6. Add the challenge to the root README and follow Go1's normal review process.

Good challenges ask candidates to work through a realistic, contained problem, use AI purposefully, verify what matters and explain their judgement. They should allow more than one reasonable approach. The format and skills should fit the role; not every challenge needs to be a coding task. An interviewer's private guide should explain how to assess different valid approaches and what additional information to offer if used.
