---
task: Check an assistant's answer
skills:
  - skill: chat-with-an-assistant
    level: basics
  - skill: keep-a-manual
    level: basics
  - skill: verify-an-answer
    level: basics
arguments:
  question: "What does the `ls` command do?"
goal: Learn what `ls` does and show that you checked it
success:
  - A saved conversation with a question and a follow-up
  - A notes entry in your own words naming the claim, a second source and your verdict
  - The second source is not the assistant
---

# Check an assistant's answer

Ask an AI assistant the question above. Pick one claim in its answer and look
for a second source. Record what you found in your manual.

Any other command name works as an argument, and you may choose your own. The
skills are the same.

## Success

- [ ] You saved the conversation
- [ ] Your notes name the claim, the second source and your verdict
- [ ] The second source is independent of the assistant
