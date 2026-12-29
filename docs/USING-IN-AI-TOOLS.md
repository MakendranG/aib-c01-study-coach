# Using the study coach in AWS Quick and other AI tools

The coach is just one instructions file, [agent/instructions.md](../agent/instructions.md), plus a few settings. That means it works in most AI assistants that let you save standing instructions.

**Start with this in every tool:** download the exam guide PDF from the [official exam guide page](https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01.html) and attach it as a reference file. The instructions treat the guide as the source of truth. If a tool can't search the web and you don't attach it, the coach has no way to cite skill numbers and starts guessing.

## 1. AWS Quick (recommended)

The coach was built and tested here. You can use the [free plan](https://aws.amazon.com/quick/pricing/), with no AWS account needed.

1. Sign up at [aws.amazon.com/quick](https://aws.amazon.com/quick/).
2. Go to **Customize → Agents → Create → From chat**.
3. Open the draft's **Instructions** tab and fill in the name, description, welcome message and starter prompts from [agent/agent-config.md](../agent/agent-config.md).
4. Paste all of `agent/instructions.md` into **Instructions**. The field allows up to 50,000 characters, and this file is well under that.
5. On the **Capabilities** tab, turn **Web search** on and add the exam guide PDF under **Reference documents**.
6. Test it in chat (try "Give me 5 practice questions on Domain 2"), then choose **Publish**.

Source: [Create and configure agents (AWS Quick docs)](https://docs.aws.amazon.com/quick/latest/userguide/custom-agents.html).

## 2. Claude (claude.ai Projects)

1. In Claude, open **Projects** and create a new project called "AIB-C01 Study Coach".
2. Paste all of `agent/instructions.md` into the project's custom instructions.
3. Upload the exam guide PDF to the project knowledge.
4. Start each study session as a new chat inside the project.

Source: [How can I create and manage projects? (Claude Help Center)](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects).

## 3. Google Gemini (Gems)

1. In Gemini, create a new Gem.
2. Paste `agent/instructions.md` into the Gem's instructions.
3. Under **Knowledge**, choose **Add files** and add the exam guide PDF.
4. Save it, then chat with the Gem.

Source: [Use Gems in Gemini Apps (Google Help)](https://support.google.com/gemini/answer/15146780).

## 4. ChatGPT (custom GPTs)

OpenAI says personal accounts (Free, Go, Plus and Pro) can't create new GPTs. If your plan allows it:

1. Create a GPT and open the **Configure** tab.
2. Paste `agent/instructions.md` into **Instructions** and upload the exam guide PDF as knowledge.
3. Add the three starter prompts as conversation starters.

If you're on a personal plan, use the "any other tool" option below.

Source: [Creating and editing GPTs (OpenAI Help Center)](https://help.openai.com/en/articles/8554397-creating-a-gpt).

## 5. Kiro (IDE)

Kiro is built for coding, so it isn't the best fit for exam prep, but it works if you already use it.

1. Unzip this repo and open the folder in Kiro.
2. Create a `.kiro/steering/` folder and copy `agent/instructions.md` into it, for example as `.kiro/steering/aib-c01-coach.md`. Kiro applies steering files to every chat in that workspace.
3. Put the exam guide PDF in the folder too, and ask Kiro to read it.

Source: [Steering (Kiro docs)](https://kiro.dev/docs/steering/).

## 6. Any other AI tool

If a tool has no saved instructions, paste all of `agent/instructions.md` as your first message, followed by "Follow these instructions for the rest of this chat", and attach the exam guide PDF. You'll need to do this at the start of each new chat.

## Things to know

- Tools without a welcome-message field skip the greeting, but the coach still knows who shared it and keeps the same behavior.

- Menus and plan limits change often, so check each tool's own help page if a step looks different.
- Results vary between tools and models. Whatever tool you use, check anything important against the official exam guide.
- The coach writes original practice questions. Don't paste real exam questions or exam dumps into any tool; that breaks the exam NDA.
