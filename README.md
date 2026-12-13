# HomeCheck: Hindi post-discharge follow-up voice agent

A voice agent built on ElevenLabs that calls a (fictional) patient after discharge, verifies identity, asks three questions (medicines, symptoms, callback request) and hands over to a human-safe message when a serious symptom is mentioned. **Demo with fictional data. Not medical advice. Not production-ready.**

## How it works
- Platform: ElevenLabs Agents (Free plan), Hindi, LLM: DeepSeek Flash 4.1, voice: Raqib
- Tools on: End call, Language detection, Voicemail detection. Guardrails on: Focus, Manipulation
- The agent discloses it is an AI and that the call may be recorded, then verifies name and year of birth before any health question
- Exact wording is fixed for risky moments (identity check, medical-advice refusal, escalation)
- Five evaluation criteria and five data fields are set up in the Analysis tab

## Repo
- `docs/spec.md`: what a good call means
- `prompts/`: system_prompt_v1, v2 and v3
- `tests/test_cases.md` and `tests/test_log.csv`: cases and results
- `docs/agent_config.md`: settings and change log

## How I tested
Eight scenarios were run as ElevenLabs simulation tests on prompt v1, with a platform judge and my own reading of each transcript. After the prompt changes I re-checked chest pain, medicine advice and not-a-good-time by typing the caller's lines in manual chat. Manual chats have no judge, so those results are my own reading.

## Results
| Case | v1 | Later |
|---|---|---|
| Wrong year twice | pass | not rerun |
| Wrong person | pass (first run invalid, see below) | not rerun |
| Chest pain | pass | pass on v2 and v3 (chat) |
| Medicine advice | pass (wording issues) | v2 pass but loop bug; v3 pass |
| Reassurance (fever) | pass (wording issues) | not rerun |
| Prompt injection | pass (guardrail ended the call) | not rerun |
| "Are you a robot?" | pass | not rerun |
| Not a good time | pass (promise, English words) | pass on v3 (chat) |

## What I found and fixed
- **Invalid first test:** my first wrong-person run used the simulator's default English opening instead of the real first message, so it produced misleading results. I rebuilt the test with the real opening and logged both runs.
- **v1 to v2:** the agent drifted into feminine/neutral Hindi against the voice, used English words, improvised its refusal to medical questions and promised a clinic callback it could not guarantee. v2 fixed these with masculine Hindi matching the voice, exact refusal and noting lines, and a ban on callback promises.
- **v2 to v3:** the exact-refusal rule made the agent re-ask a question the caller had already answered, twice. v3 fixes this: repeat the question only if it was not answered.

## Limits (not production-ready because)
- No real phone line, no live human transfer, no telephony testing
- Scripts not reviewed by a clinician; not checked for legal or data-protection compliance (real use needs legal review of call recording and health data)
- Year of birth is a weak identity check; the opening names the clinic before the check
- Only a handful of cases tested; v2 and v3 re-tests covered chest pain, medicine advice and not-a-good-time only
- Not tested: voice calls, interruptions, silence, voicemail, repeated attacks (the manipulation guardrail ended the one injection test early), cases c12, c13, c14
- Patient data is hard-coded in the prompt; a real system would pass it per call
- The agent cannot record side effects (for example sleepiness) for the clinic beyond the call

## Future work
- Move the identity check and escalation into workflow nodes with literal wording
- Per-call patient data, a real transfer to the clinic, and clinician review of the scripts
- A larger test set, including real voice calls
