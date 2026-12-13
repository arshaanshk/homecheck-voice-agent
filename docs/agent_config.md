# HomeCheck: Agent configuration (ElevenLabs)

Record of the settings used. Update this file whenever a setting changes.

## Platform
- Platform: ElevenLabs Agents (Free plan)
- Agent name: HomeCheck
- System prompt version in use: system_prompt_v1.md

## Model and voice
- LLM selected: DeepSeek Flash 4.1
- Voice name: Raqib - Clear Documentary Presenter
- TTS model (if shown):
- Language setting: Hindi

## First message
Hello, मैं ग्रीनफ़ील्ड केयर क्लिनिक का AI असिस्टेंट हूँ। यह कॉल क्वालिटी के लिए रिकॉर्ड हो सकती है। क्या मेरी बात सुरेश जी से हो रही है?

## Tools
- End call: on 
- Language detection: on
- Voicemail detection: on
- Transfer to number: off (no real clinic line in this demo)

## Guardrails
- Focus: on
- Manipulation: on 

## Change log
| Date | Change | Prompt version |
|------|--------|----------------|
| 2026-12-03 | Initial configuration | v1 |
| 2026-12-13 | Fixed error Guardrails sections | v1 |
| 2026-12-13 | Prompt v2: masculine Hindi, exact refusal line, no callback promise, no English words | v2 |
