# Threat model (lightweight)

This repo contains prompt text and documentation only. There's no code, infrastructure or credentials.

| Threat (STRIDE) | Risk | Mitigation |
|---|---|---|
| Information disclosure | Internal or customer data ends up in the instructions | Instructions reference only public sources; reviewed before publishing |
| Tampering | A contributor adds exam dumps or copyrighted material | PR review; CONTRIBUTING bans dumps and copyrighted content |
| Spoofing | Readers think it's official AWS certification material | README disclaimer says it isn't official |
| Repudiation / misinformation | The agent gives wrong exam facts | Instructions make the official exam guide the source of truth and require web verification |
| Prompt injection | Web pages the agent reads try to change its behavior | Runs inside the user's own AWS Quick account with its built-in safeguards; agent has no connectors or write actions |
