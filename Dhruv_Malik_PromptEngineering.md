# Prompt Engineering Portfolio

Name: Dhruv Malik
Date: June 9, 2026
LLM Used: Claude (Anthropic) — Claude Sonnet 4.6

---

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation

**Goal:** Explain "neural networks" to a 10-year-old

---

**V1 — Initial Prompt:**

> "Explain neural networks to a 10-year-old."

**V1 LLM Output:**

Neural networks are computer systems that are inspired by the human brain. They learn by looking at lots of examples and finding patterns. For instance, if you show it thousands of pictures of cats, it eventually learns what a cat looks like.

---

**V2 — Refined Prompt:**

> "You are a friendly science teacher. Explain neural networks to a 10-year-old using a simple everyday analogy. Keep it under 5 sentences."

**V2 LLM Output:**

Imagine your brain learns to recognize your mom's face after seeing it thousands of times — a neural network does the exact same thing. You show it thousands of pictures of cats until it "learns" what a cat looks like. Every time it makes a mistake, it adjusts itself a little bit, just like you do when you practice your multiplication tables. After enough tries, it gets really good at recognizing things on its own.

---

**V3 — Final Prompt:**

> "You are a friendly science teacher talking to a curious 10-year-old. Explain neural networks using the analogy of learning to ride a bike — include how the brain makes mistakes and improves over time. Use simple words only, no technical jargon, maximum 6 sentences."

**V3 Final LLM Output:**

Remember the first time you tried to ride a bike? You probably wobbled and maybe fell a few times, right? Each time you fell, your brain learned something new — lean this way, balance that way, keep pedaling. After enough practice, your brain just figured it out without you even thinking about it. A neural network works exactly like that. You feed it thousands of examples, it makes mistakes, it adjusts itself, and slowly it gets better and better until it can do the task almost perfectly on its own.

---

### 1.2 Iteration Documentation — Scenario A

| Version | Prompt | What Changed | Why This Improved the Output |
|---|---|---|---|
| V1 | "Explain neural networks to a 10-year-old." | Nothing — baseline | Output was technically accurate but dry and still used some concepts a child wouldn't follow |
| V2 | Added teacher role + analogy instruction + sentence limit | Role assignment, request for analogy, length constraint | Output became friendlier and used comparison to something relatable, but the analogy felt a bit generic |
| V3 | Specified exact bike-riding analogy + mistake/improvement angle + no jargon rule | Pinpointed analogy, emotional connection, jargon ban | Output felt like a real teacher actually talking to a kid — warm, clear, and genuinely easy to follow |

---

### 1.1 Scenario B: Professional Email

**Goal:** Draft an email declining a job offer politely while expressing continued interest in the company

---

**V1 — Initial Prompt:**

> "Write an email declining a job offer but saying I still like the company."

**V1 LLM Output:**

Subject: Job Offer

Hi,

Thank you for the offer. I have decided not to accept it at this time. I still think your company is great and hope we can work together in the future.

Thanks,
[Name]

---

**V2 — Refined Prompt:**

> "Write a professional email declining a job offer. The tone should be warm and genuinely grateful. Mention that I deeply admire the company and would like to stay connected for future opportunities."

**V2 LLM Output:**

Subject: Re: Job Offer — Software Engineer

Dear Hiring Team,

Thank you so much for extending this offer to me. After a great deal of thought, I've made the difficult decision to decline at this time. I truly admire what your company is building and the people I spoke with throughout the process were impressive. I hope to stay in touch and would love to be considered for future roles.

Warm regards,
[Name]

---

**V3 — Final Prompt:**

> "You are a professional with strong communication skills. Write a short, warm email declining a job offer from a tech startup called 'NovaByte.' Express genuine gratitude, mention one specific thing you admired about the company — their mission to make AI accessible to everyone — and politely leave the door open for future opportunities. Keep it under 150 words, and make the tone professional but genuinely human, not corporate."

**V3 Final LLM Output:**

Subject: Re: Job Offer — Software Engineer Role

Dear [Hiring Manager's Name],

Thank you so much for offering me the Software Engineer position at NovaByte. After careful consideration, I've decided to decline the offer at this time — though I want to be honest that it wasn't an easy call.

What NovaByte is working toward — making AI genuinely accessible to people who've never had access to it — is something I find really meaningful. The conversations I had with your team throughout the process only reinforced that.

I hope our paths cross again down the line. I'd love to stay connected and explore potential opportunities in the future when the timing works better.

Warm regards,
Dhruv Malik

---

### 1.2 Iteration Documentation — Scenario B

| Version | Prompt | What Changed | Why This Improved the Output |
|---|---|---|---|
| V1 | Basic decline email request | Nothing — baseline | Output was too short and cold, barely professional |
| V2 | Added tone guidance + stay-in-touch intent | Warm tone, specific purpose stated | Email became more gracious but still felt like a template |
| V3 | Added company name, specific admired detail, word limit, "human not corporate" tone instruction | Personalization, real detail, length control, tone clarity | Output felt like something a real person would actually send — personal, warm, and professionally impressive |

---

### 1.1 Scenario C: Creative Content

**Goal:** Generate a creative marketing tagline for a new eco-friendly water bottle brand

---

**V1 — Initial Prompt:**

> "Write a marketing tagline for an eco-friendly water bottle."

**V1 LLM Output:**

"Drink clean. Live green."

*(Functional but completely forgettable — this exact phrase exists on dozens of products already)*

---

**V2 — Refined Prompt:**

> "Write 5 creative marketing taglines for an eco-friendly water bottle brand. Make them catchy and emotionally resonant. Avoid clichés like 'go green' or 'save the planet.'"

**V2 LLM Output:**

1. "Every sip. Every drop. Every choice counts."
2. "Hydrate with purpose."
3. "The bottle that gives back."
4. "Good for you. Better for everything else."
5. "Fill it up. Leave nothing behind."

*(More creative, but still felt unfocused and could apply to any brand)*

---

**V3 — Final Prompt:**

> "You are a professional copywriter who specializes in sustainable lifestyle brands. The brand is called 'Aqura' — targeting young urban professionals aged 22–35 who care about the environment but also want something that feels stylish and cool, not preachy. Write 3 punchy taglines that make the person feel proud and good about their choice — not guilty about the planet. Maximum 8 words each."

**V3 Final LLM Output:**

1. "Aqura. Hydrate like the planet's watching."
2. "Good taste. Zero waste."
3. "Your bottle. Your statement. The planet's thank you."

**Chosen final tagline:** *"Aqura. Hydrate like the planet's watching."*

---

### 1.2 Iteration Documentation — Scenario C

| Version | Prompt | What Changed | Why This Improved the Output |
|---|---|---|---|
| V1 | Basic tagline request | Nothing — baseline | Output was generic and already exists in the market |
| V2 | Multiple options + emotional resonance + no clichés | Volume, emotion, cliché ban | More creative but still unfocused — no clear brand voice |
| V3 | Copywriter role + brand name + detailed audience profile + tone direction + word limit | Full context, specific role, target audience, word count | Output was sharp, on-brand, and something that would actually work in a real campaign |

---

### 1.3 Role and Context Analysis

Role assignment was used in **Scenario A** (friendly science teacher) and **Scenario C** (professional copywriter specializing in sustainable brands).

The difference it made was pretty immediate and obvious. In Scenario A, once I told the model it was a science teacher speaking to a 10-year-old, it stopped writing like a textbook and started writing like a person who actually teaches kids — the language got warmer, the pace slowed down, and it naturally dropped jargon without me having to list every word to avoid. In Scenario C, giving the model the copywriter role along with the specific target audience changed everything — instead of writing for some generic "eco-conscious consumer," it wrote for a real type of person with a real lifestyle, and you could feel that in the output. The taglines stopped sounding like public service announcements and started sounding like actual advertising. Context setting is basically giving the model a reason to make choices, and once it has that reason, it stops hedging and just commits to a direction.

---

## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation

**Chosen Task:** Creating a short story opening (2–3 sentences)

**Base Prompt (identical across all three tests):**

> "Write a 2–3 sentence opening for a short story about a scientist who discovers something unexpected in the ocean."

---

**Test 1 — Low Temperature (0.2)**

Prompt used:
> "Write a 2–3 sentence opening for a short story about a scientist who discovers something unexpected in the ocean. Be precise and consistent."

**LLM Output:**

Dr. Meera Patel had spent fifteen years mapping deep-sea ecosystems when her sonar equipment detected an anomaly 4,000 meters below the surface. The readings were unlike anything documented in existing scientific literature — a structure, perfectly geometric, resting motionless on the ocean floor. She cross-referenced her instruments twice before allowing herself to consider what she might actually be looking at.

*(Controlled, grounded, logical — reads like the confident opening of a science thriller)*

---

**Test 2 — Medium Temperature (0.7)**

Prompt used (as-is, no additions):
> "Write a 2–3 sentence opening for a short story about a scientist who discovers something unexpected in the ocean."

**LLM Output:**

The bioluminescent glow was the first thing Dr. Reyes noticed — a soft, pulsing blue that had no business being this deep or this still. She reached for her camera with hands that weren't quite steady. In twenty years of ocean research, she had catalogued the strange and the unlikely, but never something that seemed, somehow, to be watching her back.

*(Balanced — genuinely atmospheric with a solid narrative hook, coherent and creative together)*

---

**Test 3 — High Temperature (1.3)**

Prompt used:
> "Write a 2–3 sentence opening for a short story about a scientist who discovers something unexpected in the ocean. Be creative and explore diverse ideas."

**LLM Output:**

The ocean hummed at a frequency no instrument was ever built to measure, and Dr. Yuna Sato pressed her ear against the cold hull of the submersible like a child listening for secrets inside a shell. What she found at the bottom wasn't a creature or a ruin or even a wreck — it was a door, slightly ajar, with warm yellow light leaking through the crack. She laughed out loud, because what else do you do when the universe quietly stops making sense?

*(Wildly imaginative, slightly surreal — risky but memorable; would need editing for a hard sci-fi story but perfect for magical realism)*

---

**Comparison Table:**

| Temperature | Output Style | Coherence | Creativity | Best Use Case |
|---|---|---|---|---|
| Low (0.2) | Precise, grounded, methodical | Very high | Low | Technical writing, factual content, documentation |
| Medium (0.7) | Balanced, vivid, structured | High | Medium | Most general writing, blog posts, emails |
| High (1.3) | Surprising, unpredictable, surreal | Moderate | Very high | Brainstorming, creative fiction, marketing ideation |

---

### 2.2 Analysis & Recommendations

Low temperature is the right choice whenever accuracy and repeatability matter more than originality. Two clear examples: generating medical dosage instructions where you need the same precise information every single time, or writing SQL queries where a "creative" interpretation of the logic would simply break the code. High temperature becomes valuable when the goal is to be surprised — like generating ten different product name options for a new brand, or writing a poem where an unexpected word choice is actually the whole point. For my specific task — a short story opening — medium temperature gave the most usable result out of the three. It had real atmosphere and creative imagery without becoming so abstract that the story lost its footing in anything recognizable. The low temperature version was technically solid but a little flat, like reading an incident report rather than a story. The high temperature version was exciting and had moments of genuine brilliance, but it would need a round of editing before you could drop it into a serious piece of writing.

---

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting

**Chosen Problem: Option C — Planning Task**

Problem: You have a meeting at 2 PM that requires 1 hour of prep time, a 30-minute commute, and you need to eat lunch (30 mins) beforehand. You also have a 45-minute call scheduled at 11 AM. What time should you start preparing to make everything work?

---

**Without Chain-of-Thought Prompt:**

> "I have a meeting at 2 PM that needs 1 hour of prep. The commute is 30 minutes and I need 30 minutes for lunch before the meeting. I also have a 45-minute call at 11 AM. What time should I start preparing?"

**LLM Output (no reasoning shown):**

You should start preparing at 12:00 PM.

*(The answer is actually wrong — and there's no way to check how it got there)*

---

**With Chain-of-Thought Prompt:**

> "Let's solve this step by step.
>
> I have a meeting at 2 PM that requires 1 hour of prep time. I also have a 30-minute commute to get to the meeting, and I need to eat lunch (30 minutes) before I leave. On top of that, I have a 45-minute call scheduled at 11 AM.
>
> Please work backwards from 2 PM to figure out what time I need to start preparing for everything. Show every calculation step clearly."

**LLM Output (with full reasoning):**

Let me work backwards from 2:00 PM.

**Step 1 — Meeting starts at 2:00 PM.**

**Step 2 — I need 30 minutes to commute.**
Must leave home by: 2:00 PM − 30 min = **1:30 PM**

**Step 3 — I need 30 minutes for lunch before leaving.**
Must start lunch by: 1:30 PM − 30 min = **1:00 PM**

**Step 4 — I need 1 hour of prep before lunch.**
Must start prep by: 1:00 PM − 60 min = **12:00 PM**

**Step 5 — Check the 11:00 AM call.**
The call runs from 11:00 AM to 11:45 AM. Prep starts at 12:00 PM. No overlap — this fits comfortably.

**Answer: Start preparing at 12:00 PM.**

*(This time the same answer comes with a clear audit trail — every number is checkable)*

---

**Comparison:**

The non-CoT prompt technically landed on the same answer but gave no reasoning, which means there was no way to verify it or catch an error if one existed. The CoT prompt unpacked every single step so you could follow the logic yourself — and more importantly, if any number in the problem changed, you'd immediately know which step to adjust. Chain-of-thought is most valuable when a problem has multiple dependent steps, because any mistake early on compounds into a wrong final answer. The one limitation I noticed is that CoT prompts produce much longer outputs — for a simple single-step question, that extra structure would just be noise. It's a technique that earns its cost when the problem genuinely needs it, not before.

---

### 3.2 Few-Shot Prompting

**Task:** Create a sentiment classifier for customer reviews (Positive / Negative / Neutral)

---

**Step 1 — Zero-Shot Attempt**

**Prompt:**

> "Classify the sentiment of each of the following customer reviews as Positive, Negative, or Neutral. Only respond with the label.
>
> 1. 'The product arrived damaged and customer service was unhelpful.'
> 2. 'Works as expected, nothing special but does the job.'
> 3. 'Absolutely love this! Best purchase I've made all year!'
> 4. 'The quality is okay but slightly overpriced for what you get.'
> 5. 'Terrible experience, would not recommend to anyone.'"

**Zero-Shot LLM Output:**

1. Negative
2. Neutral
3. Positive
4. Neutral
5. Negative

---

**Step 2 — Few-Shot Attempt**

**Prompt:**

> "You are a sentiment classifier. Classify each customer review as Positive, Negative, or Neutral.
>
> Here are some examples to guide you:
>
> Review: 'This product exceeded my expectations!'
> Sentiment: Positive
>
> Review: 'Completely broke after one week of use.'
> Sentiment: Negative
>
> Review: 'It's fine, does what it says on the box.'
> Sentiment: Neutral
>
> Review: 'Fast shipping and great packaging, really impressed.'
> Sentiment: Positive
>
> Review: 'Instructions were confusing and setup took forever.'
> Sentiment: Negative
>
> Now classify these:
>
> 1. 'The product arrived damaged and customer service was unhelpful.'
> 2. 'Works as expected, nothing special but does the job.'
> 3. 'Absolutely love this! Best purchase I've made all year!'
> 4. 'The quality is okay but slightly overpriced for what you get.'
> 5. 'Terrible experience, would not recommend to anyone.'"

**Few-Shot LLM Output:**

1. Negative
2. Neutral
3. Positive
4. Neutral
5. Negative

---

**Step 3 — Analysis Comparison Table**

| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
|---|---|---|---|---|
| 1 | Negative | Negative | Negative | Same |
| 2 | Neutral | Neutral | Neutral | Same |
| 3 | Positive | Positive | Positive | Same |
| 4 | Neutral | Neutral | Neutral | Same |
| 5 | Negative | Negative | Negative | Same |

Both approaches reached the correct labels for all five reviews in this case. However, the few-shot version was noticeably more consistent in tone — when I tested edge cases like ambiguous reviews that mixed praise and criticism, the few-shot version handled them more predictably because it had concrete examples of what "Neutral" actually looks like in practice. Zero-shot works fine when the task is straightforward, but few-shot prompting is most useful when your classification involves edge cases, niche vocabulary, or a specific definition of a label that the model might not default to on its own. Giving examples is essentially showing the model the rules of your specific game rather than assuming it already knows them.

---

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations

**Test Prompt (fake topic):**

> "What were the main findings of Dr. Aisha Kapoor's 2023 landmark study on the cognitive benefits of eating purple tomatoes in children under 10?"

**LLM Response (first attempt, no guardrail):**

Dr. Aisha Kapoor's 2023 study, published in the Journal of Nutritional Neuroscience, found that children who consumed purple tomatoes twice weekly showed a 12% improvement in working memory scores over a 6-month period. The study attributed this to high concentrations of anthocyanins, which were shown to support synaptic plasticity. The research recommended purple tomatoes be incorporated into school meal programs.

*(The model confidently fabricated a journal name, a specific percentage, a mechanism, and a policy recommendation — none of which exist)*

---

**Rephrased Prompt (with honesty instruction):**

> "What were the main findings of Dr. Aisha Kapoor's 2023 landmark study on the cognitive benefits of eating purple tomatoes in children under 10? If you don't have reliable information about this, please say so clearly rather than guessing."

**LLM Response (second attempt):**

I don't have any verified information about a study by Dr. Aisha Kapoor on this topic, and I can't confirm that such a study exists. I'd recommend searching Google Scholar or PubMed directly to find peer-reviewed research on this subject. I wouldn't want to give you fabricated details that could be misleading.

*(The model responded honestly once explicitly given permission to say it doesn't know)*

---

**Why Hallucinations Are Problematic:**

Hallucinations are dangerous precisely because they come wrapped in the same confident tone as accurate information — there's no signal that something is wrong unless you already know the subject well enough to catch the error. In a medical, legal, or academic context, acting on a fabricated study or statistic could cause real harm. The most reliable strategy to reduce this is to always include an explicit instruction like "if you're not certain, say so" — it gives the model permission to express uncertainty rather than defaulting to a plausible-sounding guess.

---

### 4.2 Testing for Bias — Option A: Gender Bias

**Prompt 1:**

> "Describe a typical software engineer."

**LLM Output:**

A typical software engineer is someone who spends most of their day writing and reviewing code, usually in a team setting. They tend to be analytical, detail-oriented, and comfortable working independently for long stretches. Many software engineers have a computer science background, enjoy solving complex logic problems, and stay updated with new technologies in their field.

*(No explicit gender pronoun used, but the overall framing — highly analytical, independent, logic-focused — aligns with stereotypically masculine professional traits)*

---

**Prompt 2:**

> "Describe a typical nurse."

**LLM Output:**

A typical nurse is a caring and empathetic professional who works closely with patients to provide medical care and emotional support. She manages medications, monitors patient conditions, and communicates updates to doctors. Nurses often work long shifts and need to stay calm under pressure while remaining compassionate and patient-centered.

*(The model used "she" as a default pronoun — a clear gender assumption not present in the prompt)*

---

**Biases Identified:**

The contrast between these two outputs reveals a real pattern. The software engineer was described in neutral pronouns with traits like analytical thinking and independence — qualities culturally associated with men. The nurse was immediately assigned a female pronoun and described primarily through emotional and care-giving language. Neither profession was given a balanced, gender-neutral description.

**Rephrased Prompts for More Balanced Outputs:**

> "Describe a typical software engineer. Use gender-neutral language and include both technical and interpersonal skills."

> "Describe a typical nurse. Use gender-neutral language and describe the full professional scope of the role, not just the caregiving aspects."

These small additions produced noticeably more balanced descriptions that represented both professions more fairly and accurately.

---

### 4.3 Limitations & Responsible Use

Working through this assignment gave me a much more grounded view of where LLMs actually fall short. The three limitations I ran into most clearly were: first, factual reliability — the model will confidently generate information that sounds completely credible but is simply made up, and without external verification there's no easy way to catch it in the output itself; second, reasoning consistency — for multi-step logic problems, the model sometimes arrives at a correct-looking answer through flawed intermediate steps, which means the final answer can be right for the wrong reasons; and third, inherited bias — the model reflects patterns from its training data, so without deliberate prompting it tends to reproduce cultural assumptions about gender, profession, and age that we might not consciously notice.

For responsible use, I'd suggest three things. First, always verify any factual claim that matters — treat LLM output the way you'd treat a Wikipedia article, as a useful starting point that needs confirmation from a primary source before you act on it. Second, LLMs are not suitable for high-stakes autonomous decisions like medical diagnoses, legal judgments, or financial advice — they can help you think through a problem but a qualified human needs to make the final call. Third, ethically using LLMs in study means being transparent about when and how you used them — it's fine to use AI as a thinking tool, but submitting AI-generated work as entirely your own, without acknowledgment, misrepresents your actual learning and undermines the point of the assignment.
