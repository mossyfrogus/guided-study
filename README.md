# Guided Study

Upload your course material, choose your study days, and let the AI guide the reading, questions, and review. A whole course, one lesson, or an unstructured packet all work. You can study toward any deadline or go at your own pace.

## Download

[Download the latest skill package](https://github.com/mossyfrogus/guided-study/releases/latest/download/guided-study.zip), then extract it and follow the steps below.

You can also open the [skill instructions](guided-study/SKILL.md) directly.

### What do I do with the `agents` folder?

For an ordinary chat, nothing: attach or paste **only `guided-study/SKILL.md`**, along with your course material. You do not need to upload, edit, or configure the `agents` folder.

The optional `agents/openai.yaml` file supplies Codex's display name, short description, and suggested starting prompt. It does not contain extra tutors or teaching instructions. If you install the folder as a native skill, leave it in place alongside `SKILL.md` and follow your app's installation instructions. All teaching behavior is in `SKILL.md`.

## Start in a chat

1. Attach `guided-study/SKILL.md`, or paste its contents into the conversation.
2. Upload or paste the material you want to study.
3. Send this message:

> Follow the Guided Study instructions and lead my study sessions. Read the material, help me set my pace, and ask one question at a time.

If you already know your schedule, add something like:

> I want to finish by [date]. I study on Mondays, Wednesdays, and Saturdays.

Otherwise, the AI will ask. The deadline can be a test, a personal goal, or anything else. If your app cannot read a file, paste the relevant text or provide a readable version. Some apps may need large materials in smaller parts; the AI should tell you what it has and has not read.

The workflow is contained in that one SKILL.md file. Native skill installation is optional and depends on your app; the attach-or-paste approach needs no special installation. It still depends on the AI following the instructions and having access to your materials.

## What can I be tested on?

Only the curriculum you provide counts toward questions, grading, reading waivers, and review. Tell the tutor if you want additional material included as coursework. You can ask “Which passage supports that answer?” at any time.

For example, if the lesson says RAM loses its contents without power, the tutor can ask what happens during an outage. It can illustrate that with a desk being cleared. The physical reason RAM loses data is outside the test unless the course explains it.

Guided Study instructs the tutor to stay within your materials by default. “Explain that again” keeps the discussion within the course. “Look up why RAM needs power” authorizes one lookup. The tutor labels and cites outside findings separately, then returns to the curriculum. This instruction does not disable your app’s browsing tools.

## What happens next

- A table shows your study sessions, source locations, reading amounts, and review work.
- Each reading batch starts with what to look for and understand.
- You can take an optional pre-test to see whether some reading can be waived. A waiver is not a guarantee of exam readiness.
- Questions explore your understanding and help you apply it. Reading stays in a sensible sequence; practice mixes topics within the completed batch, and later review mixes previously studied topics while giving weak areas more attention.
- When an answer reveals a gap, the AI uses your reasoning to explain the missing connection, with a familiar analogy or concrete example when useful. It connects that explanation back to the course concept before giving you a fresh check.
- When a picture helps, the tutor can generate an illustration in ChatGPT Desktop or draw a diagram in Claude Desktop, depending on the tools available in your chat. It explains what to notice and follows up with a fresh question. A text sketch or table works when graphics are unavailable. You can ask for more visuals, more detail, or a shorter explanation at any time.
- Later sessions check what you retained before providing a recap. Immediate success after teaching is kept separate from later independent recall.
- Missed days or extra reading change the remaining plan. The AI asks about any unrecorded work before assuming you missed it.
- At the session's end, choose **Continue studying** for more practice or more reading, or **End session** to preserve progress.

## How to answer

Explain your answer in your own words and share what led you to it. You do not need a polished response. If you are unsure, say what you understand so far and where you get stuck. “I don't know” is useful—it tells the AI to help rather than keep you guessing.

You can say **Clarify the question**, **Give me a hint**, **Show an example**, **Show me a diagram**, **Illustrate that analogy**, **Stick to text**, **Use an analogy**, or **Explain it directly**. Clarifying confusing wording does not count against your understanding. Asking for help is welcome; the AI keeps track of support so it can revisit the topic later.

## End safely

You may stop at any point, including halfway through a lesson. Say **End session** and wait for the checkpoint and save status.

- If the AI verifies a save to an available storage location, it will identify that location and tell you that you can close.
- Otherwise, copy or download the checkpoint before closing. A message displayed in chat is not a guarantee of permanent storage.

Closing the app abruptly may lose progress since the last checkpoint. This skill does not provide automatic background saving or reminders.

## Resume

In the same conversation, say **Continue studying**.

In a new conversation, provide `guided-study/SKILL.md`, your latest checkpoint, and the source material, then say **Resume studying**. The checkpoint carries your schedule, reading position, learning evidence, and next step; the AI may still need the original file to reference its wording.

The package contains no personal study history, question bank, or account credentials. 

## Validation

The original version passed structural validation and independent scenario review covering missed study days, extra reading, partial reading waivers, unsupported versus assisted answers, and checkpoint recovery. The teaching, mixed-review, and curriculum scope refinements have been structurally checked and manually reviewed; they still need learner trials. A real study session in your chosen app is still needed to verify that app's behavior. This is a reusable instruction workflow, not a standalone application or a guarantee of learning outcomes.
