# Prompting Guideline (all 10 channels)

How to ask AI for research, scripts, pictures, video and voice. It comes from the 11 articles listed at the bottom.

## The 8 rules

1. **Say exactly what you want back.** Length, format, audience, and what it is for. Test: would a new employee understand it without asking you anything?
2. **Give the reason.** "This is read aloud by an AI voice, so write numbers as words" works better than "no digits".
3. **Paste the material.** Research, sources and past scripts go in first. The request goes at the end.
4. **Show examples.** Three to five good ones teach a style better than a page of rules. The AI copies everything in them, so remove what you do not want.
5. **Say what to do, not only what to avoid.** "An empty stone street" instead of "no cars".
6. **One job per prompt.** Research, then outline, then one scene, then review. Never "write me a 20-minute script about Rome".
7. **Allow "I don't know".** It cuts down on made-up facts.
8. **Change one thing at a time.** Start simple, look at the result, then fix the one thing that is wrong.

## Make a channel card first

Paste this at the top of every script prompt. It is what stops 10 channels from sounding like one.

> **Channel:** ______
> **Viewer:** one person, their age, what they already know, why they clicked
> **Voice:** three words, plus three short samples we like
> **Never say:** ______
> **Shape:** Trap / Countdown / Mystery / Rise and fall / Impossible thing / Official story, then doubt
> **Look:** one sentence, plus the style sheet image
> **Proof needed:** what counts as a good source on this channel
> **Length:** ______ minutes at 165 words a minute

**Example cards.** Every channel now has its own Channel Card file in its folder, so start from that one. These three show how to fill in the full form.

**History channel card**

> **Channel:** Small Army Wins (history)
> **Viewer:** an adult who likes a good story, remembers little from school, and watches in the evening or while doing something else
> **Voice:** calm, visual, a little dry. Short sentences in the present tense
> **Never say:** "did you know", "let's dive in", "changed history forever"
> **Shape:** Trap or Countdown
> **Look:** see the style sheet in the channel's Visual Guideline
> **Proof needed:** two independent sources, at least one from a historian or an original record
> **Length:** 15 to 20 minutes, 2,500 to 3,300 words

**Horror channel card**

> **Channel:** Scary Night Stories Animated (horror)
> **Viewer:** an adult alone in the evening, often listening in bed with headphones
> **Voice:** calm, plain, close. First person, past or present tense. The narrator never tries to sound scary
> **Never say:** "little did I know", "my blood ran cold", "I'll never forget", "true story" if it is not
> **Shape:** Slow closing-in
> **Look:** see the channel's Visual Guideline
> **Proof needed:** none for fiction, but say that it is fiction. Written permission for any story we did not write
> **Length:** three stories of 6 to 8 minutes, about 1,000 to 1,300 words each

**Animated drama channel card**

> **Channel:** Animated Secret Stories (never "MSA")
> **Viewer:** a young adult who wants a full story with a twist while eating or resting
> **Voice:** funny, fast, honest. First person. Each main person has their own way of talking
> **Never say:** "but before I continue, like and subscribe", brand names, insults about looks as a punchline
> **Shape:** Hidden identity
> **Look:** see the channel's Visual Guideline
> **Proof needed:** none, it is fiction. Main characters are 19 to 25. The hard rules in the topic guide always apply
> **Length:** one story of 14 to 16 minutes, 2,600 to 3,000 words

**Extra prompt for fiction, after the outline**

> List every clue in this outline and the scene where it is explained. Mark any clue that is never used, any reveal that has no clue before it, and any point where a smart person would simply call for help. Suggest one fix for each.

Your saved voice file (`~/.claude/youtube/voice.md`) is written for 40 to 60 second Shorts with jokes and a mascot. Do not use it for these channels as it is.

## The prompt chain for one video

Check each result before you paste it into the next prompt.

**1. Research**

> I am making a [15]-minute video for [viewer]. The question is: [promise].
> From the sources below, give me: a timeline with dates, the 5 people who matter and what each one wanted, 10 surprising concrete details, where the sources disagree, and what is still unknown.
> Put the source name and page after each point. If the sources do not say, write "not in sources".
> <sources>PASTE</sources>

**2. Angles**

> Give me 8 different ways to tell this story. For each: the odd thing at the centre, the opening moment, the last line, and the weakest point of this angle. Make them really different from each other.

**3. Outline**

> Outline angle [N] using the [Trap] shape. One line per scene, 12 to 18 scenes. Start each line with BUT or SO. Mark where the opening question is asked, where it is nearly answered, and where it is finally answered. Do not write the script yet.

**4. One scene at a time**

> Write scene [4] only, [200] words, using the outline and research above.
> It will be read aloud by one narrator. Present tense. Say who did what to whom. One idea per sentence. Use only facts from the research and put [source number] after each.
> End on a line that makes the next scene necessary.
> Here are three passages in the voice I want. Match the rhythm, do not copy the words: <examples>PASTE</examples>

**5. Hard review, in a fresh chat**

> You are watching this video tired, on a phone. Go through the script and mark: the exact line where you would leave and why, any scene that joins with "and then", any line you cannot picture, any phrase that sounds like AI, and any fact without a source. Do not rewrite it. Give me the 5 fixes that matter most.

**6. Fact check**

Use the prompts in the [Fact Checking Guideline](Fact%20Checking%20Guideline.md).

## Picture prompts

**Order:** subject + action + place + framing + style and light.

> [A Mongol rider in a felt coat] [turns in the saddle and looks back] [on a dry open steppe]. [Wide shot from a low angle, rider in the left third, empty sky on the right for text]. [Flat paper cut-out illustration, muted ochre and green, dark outlines, soft side light].

**Keep people the same**

1. Make one clear reference picture of each person, side and place. Approve it once.
2. Attach it every time. Say "the same man as in image 1". Describe only what is new.
3. End with a keep line: "Keep his face, coat, helmet and colours identical. Change nothing else."
4. Make each new picture from the approved original. Do not make a copy of a copy.
5. Give every reference a job: "image 1 is the man, image 2 is the place, image 3 is the style only".

Draft small, fix one thing per try, and enlarge only the final picture. Put place names and numbers on in the edit, not in the AI picture.

## Video prompts

**Order:** camera + subject + action + place + style and mood.

> Slow push in. The same rider as the reference image sits still on his horse while dust drifts past behind him. Open steppe at dusk. Flat paper cut-out illustration, muted ochre. Ambient sound: wind, distant hooves.

- One action and one camera move in each clip.
- Plan clips of 4 to 10 seconds. Lengths differ by tool, so check yours.
- Start from an approved picture. It holds the look better than words alone.
- For a planned move, give the first and last picture and describe only what happens between them.
- Put speech in quotation marks. Describe sounds separately.
- Say "smooth, steady camera", not "no shaking".

## Voice prompts

- Write numbers as words when they could be misread: "fifteen ninety-seven", "thirteen ships".
- Spell hard names the way they sound, or use your tool's pronunciation list. Test every name before the full recording.
- Get pace and feeling from the sentences: short ones for tension, a new line for a pause.
- Pick the voice first. It affects the result more than any tag does.
- Pause tags depend on the model. ElevenLabs says its v3 and v4 models do not support `<break>` tags.
- Record one scene at a time, so a mistake costs one scene.

## When it goes wrong

| Problem | Fix |
|---|---|
| Sounds generic | Add real details from the research, plus three voice samples |
| Sounds like AI | Ask for a list of its own weak phrases, then rewrite those lines yourself |
| Invented facts | Limit it to the pasted sources and ask for exact quotes first |
| Ignores part of the prompt | Too many jobs. Split it |
| Face or armour changes | Go back to the approved picture and add the keep line |
| Clip is chaotic | Cut it to one action and one camera move |
| Every video feels the same | Change the shape, not only the topic |

## Where the articles disagree

- **Tags like `<sources>`:** Anthropic's documentation recommends them. Its blog says modern models often manage with clear headings. We use them for long pasted material only.
- **Saying what you do not want:** Runway says avoid it completely. Google allows it for clean exclusions such as "no logos". Try the positive wording first.
- **Asking for likes inside the video:** the HackerNoon template puts a like-and-subscribe request in the middle. None of the three history videos we studied stops its story to ask, so we leave it out.

## Articles read (28 December 2026)

1. [Anthropic: best practices for prompt engineering](https://claude.com/blog/best-practices-for-prompt-engineering)
2. [Anthropic docs: prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) (writing, examples, long documents and chaining sections)
3. [Anthropic docs: reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)
4. [OpenAI: prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering) (prompt-writing sections, not the code)
5. [Google: Gemini prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies) (most of the page)
6. [Google Cloud: Veo 3.1 prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
7. [Runway: AI video prompting guide](https://runwayml.com/resources/ai-video-prompting-guide) (all the advice, some of the 92 samples)
8. [Google Cloud: Nano Banana prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) (most of the page)
9. [Runware: keeping characters consistent](https://runware.ai/docs/models/google-nano-banana-2/guides/character-consistency) (first half)
10. [ElevenLabs: text to speech best practices](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/best-practices) (most of the page)
11. [HackerNoon: an AI prompt for YouTube scripts](https://hackernoon.com/i-built-an-ai-prompt-that-actually-writes-youtube-scripts-worth-watching)
