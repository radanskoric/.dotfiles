---
name: clean-review
description: Perform a clean independent review of the changes.
---

Spawn a subagent with a clean context and ask it to peform code review of the changes:
- Explain the background and context of the changes but don't mention anything related to the implementation details.
- Ask it to first review the tests using the better-tests skill. It shouldn't change anything but instead suggest to you improvements to tests. Consider the improvements and accept those that make sense. Implement the accepted improvements and rerun tests to ensure they are still green.
- Then ask it to review the implementation details and suggest improvements to the implementation. Consider the improvements and accept those that make sense.

When the agent is done again run the full set of verifications and write a report of the changes that were accepted.
