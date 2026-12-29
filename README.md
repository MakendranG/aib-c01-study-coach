# AIB-C01 Study Coach: an AWS Quick agent for the AI Business Strategist exam

A study coach agent you can set up in [AWS Quick](https://aws.amazon.com/quick/) to prepare for the [AWS Certified AI Business Strategist (AIB-C01)](https://aws.amazon.com/certification/certified-ai-business-strategist/) exam.

It's built for business folks, not engineers. It helps you think like an AI business strategist rather than memorise answers.

> 👋 **From Makendran:** I cleared AIB-C01 with help from this coach, and I'm sharing it so you can prep the same way, for free. Read [my note](A-NOTE-FROM-MAKENDRAN.md) for how I'd suggest using it.

## What it does

- **Doubt clearing**: short answers with a business example, the exam guide skill number, and side-by-side comparisons for concepts that are easy to mix up (like RAG vs fine-tuning).
- **Practice sessions**: one question at a time, with why the right answer wins and why your pick was weaker.
- **Mock exams**: fresh papers weighted by domain, then graded question by question with a domain score table and a study plan. It never hands out an answer key.
- **Study plans**: week by week, built around your exam date and weak areas.

Every question it writes is original. It doesn't reproduce real exam questions.

## Set it up (about 5 minutes)

The quickest route is [AWS Quick](https://aws.amazon.com/quick/). Its [free plan](https://aws.amazon.com/quick/pricing/) works with a personal email or a Google, Apple or GitHub login, and you don't need an AWS account.

1. Sign up at [aws.amazon.com/quick](https://aws.amazon.com/quick/).
2. Go to **Customize → Agents → Create → From chat**.
3. Copy the name, description, welcome message and starter prompts from [agent/agent-config.md](agent/agent-config.md).
4. Paste the full contents of [agent/instructions.md](agent/instructions.md) into **Instructions**.
5. On **Capabilities**, turn on web search and attach the exam guide PDF from the [official exam guide page](https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01.html) as a reference document.
6. Test it with "Give me 5 practice questions on Domain 2", then publish.

**Prefer another tool?** The same instructions work in Claude Projects, Gemini Gems, ChatGPT custom GPTs, Kiro or any chat assistant. See [docs/USING-IN-AI-TOOLS.md](docs/USING-IN-AI-TOOLS.md).

## Tips

- Treat the official exam guide as the final word. The agent's told to do the same.
- Mock scores around 70% or higher suggest you're on track, but the real exam uses scaled scoring.
- Mark answers as High, Medium or Guess when you submit a mock. The coach flags lucky guesses for review.

## Disclaimer

This is a personal project. It isn't official AWS Training and Certification material, and it doesn't contain or claim to contain real exam questions. AI-generated explanations can be wrong, so check anything important against the [official exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01.html).

## Security

This repo has no executable code. It contains agent instructions and documentation only. To report a problem, see [SECURITY.md](SECURITY.md).

## Community

Join the [AWS Quick User Group – Bengaluru](https://www.linkedin.com/groups/26260146/) to share what you're building with AWS Quick.

## License

This library is licensed under the MIT-0 License. See the [LICENSE](LICENSE) file.
