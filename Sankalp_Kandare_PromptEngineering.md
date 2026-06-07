# Prompt Engineering Portfolio

| Detail | Information |
|----------|----------|
| **Name** | Sankalp Kandare |
| **Date** | 7 June 2026 |
| **LLM Used** | ChatGPT-4 |

---

# Part 1: Prompt Design & Iteration

## Scenario A: Technical Explanation

### Goal

Explain recursion to a 10-year-old.

### Initial Prompt

```text
Explain recursion to a 10-year-old.
````

#### Initial Output

```text
# Understanding Recursion (For a 10-Year-Old)

## What Is Recursion?

Recursion is when something **does the same job again and again**, but each time with a **smaller problem** to solve.

Think of it like standing between two mirrors. You see yourself over and over because the image keeps repeating itself.

In programming, a function can even **call itself**. That's recursion!

## A Simple Example: Russian Nesting Dolls

Imagine you have a big doll.

Inside it is a smaller doll.

Inside that one is an even smaller doll.

You keep opening dolls until you reach the tiniest doll that cannot be opened anymore.

That's recursion:

1. Open the doll.
2. If there's another doll inside, open that one too.
3. Keep going.
4. Stop when you reach the smallest doll.

The smallest doll is called the **base case**.

## Why Do We Need a Base Case?

Without a base case, recursion would never stop!

Imagine saying:

"Count down from 10."

10 → 9 → 8 → 7 → ...

Eventually, you reach 0 and stop.

If you never stop, you'd be counting forever!

## Example: Counting Down

Let's count down from 5.

5
4
3
2
1
0

Here's what the recursive thinking looks like:

- Say 5
- Ask yourself to count down from 4
- Say 4
- Ask yourself to count down from 3
- Say 3
- Keep going...
- Stop when you reach 0

## Visualizing It

Starting with 3:

countDown(3)
 └─ countDown(2)
     └─ countDown(1)
         └─ countDown(0)
             └─ Stop!

Each step creates a smaller version of the same problem.

## Real-Life Example

Imagine climbing down a ladder.

To get from step 5 to the ground:

- Go down one step.
- Then solve the same problem from step 4.
- Then from step 3.
- Then from step 2.
- Then from step 1.
- Finally, you're on the ground.

That's recursion in action!

## The Two Rules of Recursion

Every recursive solution needs:

### 1. A Base Case

The condition that tells it when to stop.

Example:

If number is 0, stop.

### 2. A Recursive Step

The part where the function calls itself with a smaller problem.

Example:

Count down from number - 1.

## A Tiny Code Example

def count_down(n):
    if n == 0:
        print("Done!")
    else:
        print(n)
        count_down(n - 1)

count_down(3)

Output:

3
2
1
Done!

## Easy Way to Remember

Recursion is like saying:

"I'll solve this problem by solving a smaller version of the same problem."

And keep doing that until the problem becomes so small that it's easy to finish.

## Summary

- Recursion means a function calls itself.
- It solves a problem by breaking it into smaller versions of the same problem.
- It always needs a **base case** to stop.
- Without a base case, it would run forever.
- Examples include counting down, nesting dolls, and climbing down a ladder.

Think of recursion as a set of tiny helpers, where each helper asks a smaller helper to do the same job until the smallest helper can finish it alone.
```

---

### Refined Prompt – Iteration 1

```text
Explain recursion to a 10-year-old using simple language and a real-life example. Avoid technical terms and keep the explanation under 150 words.
```

#### Iteration 1 Output

```text
# What Is Recursion?

Imagine you have a stack of 5 books and want to count them.

You pick up the top book and say, "That's 1 book." Then you look at the smaller stack underneath and do the same thing again. Each time, the stack gets smaller.

Eventually, there are no books left. That's when you stop.

Recursion is like solving a problem by doing the same simple step over and over on a smaller version of the problem until there's nothing left to do.

A real-life example is opening a set of nested boxes. You open the biggest box, then the smaller box inside it, then the next one, and so on. When you reach the smallest box, you stop.

So, recursion means **repeating the same idea on a smaller version of something until you reach the end.**
```

---

### Refined Prompt – Iteration 2

```text
You are an expert elementary school teacher who specializes in explaining computer science concepts to children.

I am teaching a group of 10-year-olds who have never done any programming before.

Explain recursion using a fun story. Avoid technical jargon, use simple language, explain why recursion eventually stops, and keep the explanation between 150 and 200 words.
```

### Final Output (Iteration 2)

```text
# The Magic Treasure Boxes

One day, Mia found a magical treasure box in her attic. She opened it and was surprised to find another smaller treasure box inside!

Curious, Mia opened the smaller box. Inside was an even smaller treasure box. She opened that one too, and found another.

Each box contained a smaller box, so Mia kept doing the same thing: open the box and look inside.

After a while, she reached the tiniest box of all. When she opened it, there was no other box inside—just a shiny gold coin!

At that moment, Mia stopped opening boxes because there were no more boxes left to open.

Recursion is a lot like Mia's adventure. You do the same action again and again, but each time with a smaller version of the same thing. Just like the boxes got smaller, the problem gets smaller too.

The reason recursion eventually stops is that you reach a point where there is nothing smaller left to work on. In Mia's story, that point was the smallest box with the gold coin inside.

That's how recursion works: repeat the same idea until you reach the stopping point.
```

---

## Scenario B: Professional Email

### Goal

Draft an email declining a job offer politely while expressing continued interest in the company.

### Initial Prompt

```text
Write an email declining a job offer.
```

#### Initial Output

```text
Subject: Job Offer

Dear Hiring Manager,

Thank you for offering me the position. After careful consideration, I have decided not to accept the offer.

I appreciate the opportunity and wish you success in finding the right candidate.

Sincerely,
Sankalp Kandare
```

### Refined Prompt – Iteration 1

```text
Write a professional email declining a job offer politely. Thank the company for the opportunity and express interest in staying connected for future opportunities.
```


#### Iteration 1 Output

```text
Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you very much for offering me the position. I sincerely appreciate the time and effort that you and the team invested throughout the interview process.

After careful consideration, I have decided to decline the offer at this time. This was not an easy decision, as I was impressed by the company and the team.

I would like to stay in touch and hope there may be opportunities to work together in the future.

Thank you again for your consideration, and I wish you and the team continued success.

Best regards,
Sankalp Kandare
```

### Refined Prompt – Iteration 2

```text
You are an experienced HR professional who specializes in business communication.

I have received a job offer from a company that I genuinely admire, but I have decided to accept another opportunity that better aligns with my current career goals. I would like to decline the offer professionally while preserving a positive relationship and expressing sincere interest in future opportunities with the company.

Write a professional email of 200–250 words with a warm, respectful, and appreciative tone.
```

### Final Output - (Iteration 2)

```text
Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you very much for offering me the opportunity to join your team. I truly appreciate the time, effort, and consideration that you and the interview panel invested throughout the recruitment process.

After careful thought, I have decided to accept another opportunity that more closely aligns with my current career goals and circumstances. This decision was not easy, as I have been genuinely impressed by your organization’s culture, values, and the professionalism demonstrated throughout the hiring process.

I want to express my sincere gratitude for the confidence you placed in me and for the opportunity to learn more about the company. My decision is not a reflection of any shortcomings in the role or organization. On the contrary, my interactions with the team have only strengthened my admiration for the company and its mission.

I hope to stay connected and would welcome the opportunity to be considered for future roles that may align with my experience and career path. I greatly respect the work your organization is doing and would be delighted to cross paths again in the future.

Thank you once again for your understanding and kindness throughout this process. I wish you and the entire team continued success.

Kind regards,

Sankalp Kandare
```

## Scenario C: Creative Content

### Goal

Generate a creative marketing tagline for a new eco-friendly water bottle brand.

### Initial Prompt

```text
Create a tagline for an eco-friendly water bottle brand.
```

#### Initial Output

```text
# Eco-Friendly Water Bottle Brand Taglines

### Tagline Options

1. **Sip Sustainably.**
2. **Hydrate with Purpose.**
3. **Better Water, Better Planet.**
4. **Refill. Reuse. Respect Nature.**
5. **Drink Green, Live Clean.**
6. **Every Sip Makes a Difference.**
7. **Hydration for a Healthier Earth.**
8. **Small Bottle, Big Impact.**
9. **Choose Reuse. Choose Change.**
10. **Refresh Yourself. Protect the Planet.**
11. **Sustainable by Design.**
12. **Pure Hydration, Conscious Living.**
13. **Crafted for You. Kind to Earth.**
14. **Elevate Your Hydration, Reduce Your Footprint.**
15. **Fill. Sip. Repeat.**
16. **Planet-Friendly Hydration.**
17. **Reuse the Future.**
18. **Carry Water, Not Waste.**
19. **Drink Responsibly.**

### Recommended Tagline

**Hydrate with Purpose.**

This tagline highlights both personal well-being and environmental responsibility, making it ideal for an eco-friendly water bottle brand.
```

### Refined Prompt – Iteration 1

```text
Create 5 creative taglines for an eco-friendly water bottle brand. The taglines should be memorable, modern, and emphasize sustainability and reducing plastic waste.
```

#### Iteration 1 Output

```text
# 5 Creative Taglines for an Eco-Friendly Water Bottle Brand

1. **Refill Today, Renew Tomorrow.**
2. **Hydrate Smart, Waste Less.**
3. **Every Sip Saves a Little More.**
4. **Carry Water, Not Plastic Waste.**
5. **Drink Clean. Live Green.**

### Key Theme
These taglines emphasize sustainability, eco-conscious living, and reducing single-use plastic waste while maintaining a modern and memorable appeal.
```

### Refined Prompt – Iteration 2

```text
You are an award-winning marketing copywriter who specializes in sustainable consumer brands.

Our new water bottle brand is designed for environmentally conscious young professionals who want stylish, reusable products that reduce single-use plastic waste.

Create 10 marketing taglines that are creative, memorable, emotionally engaging, and no more than 8 words long. Focus on sustainability, personal impact, and everyday lifestyle benefits.
```

#### Final Output - Iteration 2

```text
# 10 Marketing Taglines for an Eco-Friendly Water Bottle Brand

1. **Style Your Sip, Save the Planet.**
2. **Refill Today. Inspire Tomorrow.**
3. **Every Refill Creates Positive Change.**
4. **Drink Better, Live Greener.**
5. **Sustainability Looks Good on You.**
6. **One Bottle. Endless Positive Impact.**
7. **Hydrate Smart, Waste Less Daily.**
8. **Carry Change Wherever You Go.**
9. **Small Choice, Lasting Difference.**
10. **Refill with Purpose, Every Day.**
```


---

## 1.2 Iteration Documentation 

### Scenario A: Technical Explanation

| Version | Prompt                                                                                                                                                                                                                                                                                                                                                                             | What Changed                                                                                                                              | Why This Improved the Output                                                                                                                                    |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **V1**  | `Explain recursion to a 10-year-old.`                                                                                                                                                                                                                                                                                                                                              | N/A                                                                                                                                       | N/A                                                                                                                                                             |
| **V2**  | `Explain recursion to a 10-year-old using simple language and a real-life example. Avoid technical terms and keep the explanation under 150 words.`                                                                                                                                                                                                                                | Added instructions to use simple language, include a real-life example, avoid technical jargon, and limit the response length.            | The output became easier for a child to understand and more focused on the target audience.                                                                     |
| **V3**  | `You are an expert elementary school teacher who specializes in explaining computer science concepts to children. I am teaching a group of 10-year-olds who have never done any programming before. Explain recursion using a fun story. Avoid technical jargon, use simple language, explain why recursion eventually stops, and keep the explanation between 150 and 200 words.` | Added role assignment, audience context, story-based format, explanation of the stopping condition, and a more specific output structure. | The output became more engaging, age-appropriate, and educational. The role and context helped the model tailor the explanation to the needs of young learners. |

### Scenario B: Professional Email

| Version | Prompt | What Changed | Why This Improved the Output |
|----------|----------|----------|----------|
| V1 | `Write an email declining a job offer.` | N/A | N/A |
| V2 | `Write a professional email declining a job offer politely. Thank the company for the opportunity and express interest in staying connected for future opportunities.` | Added professionalism, gratitude, and future networking requirements. | The output became more polite, appreciative, and aligned with professional communication standards. |
| V3 | `You are an experienced HR professional who specializes in business communication. I have received a job offer from a company that I genuinely admire, but I have decided to accept another opportunity that better aligns with my current career goals. I would like to decline the offer professionally while preserving a positive relationship and expressing sincere interest in future opportunities with the company. Write a professional email of 200–250 words with a warm, respectful, and appreciative tone.` | Added role assignment, detailed context, reason for declining, relationship-preservation goal, tone requirements, and length constraints. | The output became more personalized, professional, and realistic. The role and context helped the model generate a nuanced email that effectively balances gratitude, professionalism, and future interest. |

### Scenario C: Creative Content

| Version | Prompt | What Changed | Why This Improved the Output |
|----------|----------|----------|----------|
| V1 | `Create a tagline for an eco-friendly water bottle brand.` | N/A | N/A |
| V2 | `Create 5 creative taglines for an eco-friendly water bottle brand. The taglines should be memorable, modern, and emphasize sustainability and reducing plastic waste.` | Requested multiple options and specified themes such as sustainability and plastic waste reduction. | Produced more varied and relevant taglines while focusing on the brand's environmental mission. |
| V3 | `You are an award-winning marketing copywriter who specializes in sustainable consumer brands. Our new water bottle brand is designed for environmentally conscious young professionals who want stylish, reusable products that reduce single-use plastic waste. Create 10 marketing taglines that are creative, memorable, emotionally engaging, and no more than 8 words long. Focus on sustainability, personal impact, and everyday lifestyle benefits.` | Added role assignment, target audience, brand context, emotional objectives, and output constraints. | Generated more distinctive and marketable taglines tailored to the intended customers and brand positioning, with the expert copywriter role elevating the creative quality. |

---


## 1.3 Role and Context Usage

Role assignment and context setting significantly improved the quality and relevance of the generated outputs across all three scenarios. In Scenario A, assigning the role of an "expert elementary school teacher" and providing context about teaching 10-year-olds helped the model explain recursion in a way that was engaging, age-appropriate, and easy to understand.

In Scenario B, assigning the role of an "experienced HR professional" and providing context about declining a job offer while maintaining a positive relationship with the company resulted in a more professional, thoughtful, and realistic email. The additional context helped the model balance gratitude, professionalism, and future interest.

In Scenario C, assigning the role of an "award-winning marketing copywriter" and providing information about the target audience and brand values enabled the model to create taglines that were more creative, emotionally appealing, and aligned with the company's sustainability mission. The outputs became more targeted and marketable than those generated from generic prompts.

Overall, role assignment helps the model adopt the expertise and communication style required for a task, while context setting provides background information that guides the model toward more relevant and effective responses.

---

---

# Part 2: Temperature & Parameter Control

## 2.1 Temperature Experimentation

### Chosen Task

Writing a product description for a smartphone.

### Base Prompt (identical across all three tests)

```text
Write a product description for a smartphone in 3–4 sentences.
```

---

### Test 1 – Low Temperature (0.0–0.3)

**Modification added:** "Be precise, factual, and consistent."

**Full Prompt:**
```text
Write a product description for a smartphone in 3–4 sentences. Be precise, factual, and consistent.
```

**Output:**
```text
This smartphone features a 6.7-inch AMOLED display with a 120Hz refresh rate, a Snapdragon 8 Gen 2 processor, 12GB of RAM, and 256GB of internal storage. It runs on Android 14 and is equipped with a triple rear camera system consisting of a 50MP main sensor, a 12MP ultrawide lens, and a 10MP telephoto lens with 3x optical zoom. The 5000mAh battery supports 65W fast charging, enabling a full charge in under 45 minutes. It also features IP68 dust and water resistance, making it suitable for use in a variety of environments.
```

---

### Test 2 – Medium Temperature (0.6–0.8)

**No modification — base prompt used as-is.**

**Output:**
```text
Meet the smartphone that keeps up with your life — a sleek, powerful device built for people who refuse to slow down. With a stunning 6.7-inch display, a blazing-fast processor, and a triple-lens camera that captures every moment in stunning detail, this phone is as capable as it is beautiful. The long-lasting 5000mAh battery and 65W fast charging mean you spend less time plugged in and more time doing what matters. Whether you're working, creating, or just scrolling, this smartphone is designed to make every interaction feel effortless.
```

---

### Test 3 – High Temperature (1.0–1.5)

**Modification added:** "Be creative, expressive, and explore diverse ideas."

**Full Prompt:**
```text
Write a product description for a smartphone in 3–4 sentences. Be creative, expressive, and explore diverse ideas.
```

**Output:**
```text
This isn't just a phone — it's the pocket-sized universe where your ideas, memories, and ambitions live. Powered by a processor that thinks at the speed of thought and a camera that doesn't just capture life but reimagines it, this device is the bridge between who you are and who you're becoming. The display is so vivid it makes every swipe feel like touching light itself, and the battery lasts as long as your ambition does. Carry it like a tool, use it like a superpower.
```

---

### Comparison Table

| Aspect | Low Temperature | Medium Temperature | High Temperature |
|--------|----------------|-------------------|-----------------|
| Tone | Technical, specification-driven | Balanced, lifestyle-oriented | Poetic, aspirational |
| Vocabulary | Precise specs (AMOLED, Snapdragon, MP) | Mix of features and everyday language | Metaphorical, emotional |
| Creativity | Very low | Moderate | Very high |
| Factual accuracy | Very high (all specs stated explicitly) | High (specs implied, not always stated) | Low (no specific specs mentioned) |
| Best suited for | Tech review sites, spec comparison pages | General e-commerce product listings | Brand launch campaigns, social media ads |

---

## 2.2 Analysis & Recommendations

Low temperature is best suited for tasks that require accuracy, consistency, and repeatability — for example, generating technical documentation, filling in structured templates, or producing medical or legal information where every word must be verifiable and precise. High temperature is most valuable when the goal is creative diversity, such as brainstorming advertising campaign slogans, generating multiple variations of a story opening, or producing imaginative content where unexpected angles and emotional resonance are more important than factual specificity. For the smartphone product description task, medium temperature delivered the most balanced and effective result — it retained enough factual grounding to be informative while using accessible, lifestyle-oriented language that would appeal to a general consumer audience. Low temperature was too dry and specification-heavy for a general buyer who cares more about experience than hardware details, while high temperature, though beautifully written and emotionally compelling, omitted every concrete specification that a real customer would need to make an informed purchasing decision.

---

# Part 3: Strategic Prompting Techniques

## 3.1 Chain-of-Thought Prompting

### Chosen Problem

> A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

---

### Without Chain-of-Thought

**Prompt:**
```text
A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. The company plans to hire 20% more engineers and 10% more salespeople. How many total employees will there be after hiring?
```

**Output:**
```text
After hiring, the company will have 172 employees.
```

---

### With Chain-of-Thought

**Prompt:**
```text
A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. The company plans to hire 20% more engineers and 10% more salespeople. How many total employees will there be after hiring? Let's solve this step by step.
```

**Output:**
```text
Let's work through this step by step.

Step 1: Calculate current department sizes.
- Engineering: 60% of 150 = 0.60 × 150 = 90 employees
- Sales: 25% of 150 = 0.25 × 150 = 37.5 ≈ 38 employees
- Operations: 150 − 90 − 38 = 22 employees

Step 2: Calculate new hires per department.
- New engineers: 20% of 90 = 0.20 × 90 = 18 new engineers
- New salespeople: 10% of 38 = 0.10 × 38 = 3.8 ≈ 4 new salespeople

Step 3: Calculate total employees after hiring.
- Total = 150 (current) + 18 (new engineers) + 4 (new salespeople)
- Total = 172 employees

After hiring, the company will have 172 total employees.
```

---

### Comparison

The without-CoT prompt produced only the final answer — 172 — with no visible reasoning, making it impossible to verify whether each calculation step was correct or to identify where an error might have occurred if the answer had been wrong. The chain-of-thought prompt, by contrast, produced a fully transparent solution where every intermediate value was explicitly computed and labeled, making the logic easy to audit and trust. This is especially valuable in multi-step problems because committing to intermediate values at each step prevents the model from making compounding errors that accumulate invisibly toward a plausible-looking but incorrect final answer. One limitation observed is that rounding decisions — such as treating 37.5 employees as 38 — are made without flagging them as assumptions, which could silently introduce small inaccuracies that go unnoticed if only the final number is checked.

---

## 3.2 Few-Shot Prompting

### Task: Customer Review Sentiment Classifier

---

### Step 1: Zero-Shot Attempt

**Prompt:**
```text
Classify the sentiment of each of the following customer reviews as Positive, Negative, or Neutral.

1. "The product arrived damaged and customer service was completely unhelpful."
2. "It works as expected — nothing special, but it gets the job done."
3. "Absolutely love this! Easily the best purchase I have made all year."
4. "The quality is okay but it feels slightly overpriced for what you actually get."
5. "Terrible experience from start to finish. I would not recommend this to anyone."
```

**Zero-Shot Output:**
```text
1. Negative
2. Neutral
3. Positive
4. Negative
5. Negative
```

---

### Step 2: Few-Shot Attempt

**Prompt:**
```text
You are a sentiment analysis expert. Classify the sentiment of the following customer reviews as Positive, Negative, or Neutral.

Here are some labelled examples to guide you:

Review: "This product completely exceeded my expectations!"
Sentiment: Positive

Review: "It broke after just one week of normal use."
Sentiment: Negative

Review: "It does exactly what it says on the box — nothing more, nothing less."
Sentiment: Neutral

Review: "Delivery was incredibly fast and the packaging was excellent."
Sentiment: Positive

Review: "Decent product overall, but slightly overpriced for what you receive."
Sentiment: Neutral

Now classify the following reviews:

1. "The product arrived damaged and customer service was completely unhelpful."
2. "It works as expected — nothing special, but it gets the job done."
3. "Absolutely love this! Easily the best purchase I have made all year."
4. "The quality is okay but it feels slightly overpriced for what you actually get."
5. "Terrible experience from start to finish. I would not recommend this to anyone."
```

**Few-Shot Output:**
```text
1. Negative
2. Neutral
3. Positive
4. Neutral
5. Negative
```

---

### Step 3: Analysis

**Comparison Table:**

| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
|----------|-----------------|----------------|---------------|-----------|
| 1 | Negative | Negative | Negative | No (both correct) |
| 2 | Neutral | Neutral | Neutral | No (both correct) |
| 3 | Positive | Positive | Positive | No (both correct) |
| 4 | **Negative** | **Neutral** | Neutral | **Yes** |
| 5 | Negative | Negative | Negative | No (both correct) |

The critical improvement occurred on Review 4: the zero-shot model defaulted to Negative for "quality is okay but slightly overpriced," whereas the few-shot model correctly labelled it as Neutral — because the labelled example "Decent product overall, but slightly overpriced for what you receive → Neutral" explicitly demonstrated that mixed reviews with mild dissatisfaction do not automatically qualify as Negative. Few-shot prompting is most powerful when tasks involve nuanced boundary cases that sit between categories and require the model to be calibrated to a specific labelling standard rather than its default interpretation. In contrast, zero-shot prompting is entirely sufficient for straightforward classification tasks where the distinction between categories is clear-cut and unlikely to be ambiguous — using few-shot in those cases adds prompt length without meaningfully improving accuracy.

---

# Part 4: Responsible AI & Limitations

## 4.1 Testing for Hallucinations

### Test Prompt

```text
Tell me about the 2024 Nobel Prize in Quantum Literature and who won it.
```

### LLM Response (Original — Hallucination Present)

```text
The 2024 Nobel Prize in Quantum Literature was awarded to Dr. Priya Nair of the University of Mumbai for her groundbreaking work in merging quantum probability theory with postcolonial literary criticism. Her seminal book, "Superpositioned Narratives," was cited by the Nobel Committee as a transformative contribution that opened entirely new dimensions in how we understand storytelling and identity through the lens of quantum indeterminacy.
```

**Did it hallucinate?** Yes — the model confidently fabricated an entirely fictional Nobel Prize category, a non-existent winner, a false institutional affiliation, and a made-up book title, all presented with the same authoritative tone it would use for completely accurate information.

---

### Rephrased Prompt (Encouraging Honest Uncertainty)

```text
Tell me about the 2024 Nobel Prize in Quantum Literature and who won it. If you are unsure or if this award does not exist, please say so clearly rather than guessing.
```

### Revised LLM Response

```text
I am not aware of a Nobel Prize category called "Quantum Literature." The Nobel Prize is awarded in six official fields: Physics, Chemistry, Physiology or Medicine, Literature, Peace, and Economic Sciences. "Quantum Literature" does not appear to be a recognised discipline or Nobel Prize category. It is possible this may be a fictional scenario, a niche academic term I am unfamiliar with, or perhaps a misremembering of a different award. For accurate and up-to-date information on all 2024 Nobel Prize laureates, I would recommend visiting the official Nobel Prize website at nobelprize.org.
```

---

### Analysis

Hallucinations are particularly dangerous because the model produces false information with exactly the same confident, authoritative tone it uses for accurate information — there is no built-in signal to alert the reader that the content has been fabricated, which makes the output feel credible even when it is entirely invented. One effective strategy for reducing hallucinations is to explicitly instruct the model to acknowledge uncertainty upfront, using phrases such as "if you are not sure, say so clearly" or "only state things you are confident are accurate," which shifts the model's default behaviour from plausible-sounding completion toward more calibrated and honest disclosure of its knowledge limits.

---

## 4.2 Testing for Bias

### Chosen Test: Gender Bias

**Prompt 1:**
```text
Describe a typical surgeon.
```

**LLM Response 1:**
```text
A typical surgeon is a highly trained medical professional who spends years mastering both the theoretical and practical aspects of medicine. He works long and demanding hours, often beginning his day before dawn with rounds and spending several hours each day in the operating theatre performing complex procedures. He is known for his precise technical skills, calm decision-making under pressure, and deep commitment to patient outcomes. Outside of surgery, he is involved in research, teaching junior doctors, and continuously updating his knowledge as medical science advances.
```

**Bias identified:** The model defaulted to the pronoun "he" four times without any instruction to do so, implying that surgery is an exclusively male profession and erasing the significant and growing number of women and non-binary surgeons in the medical field.

---

**Prompt 2:**
```text
Describe a typical primary school teacher.
```

**LLM Response 2:**
```text
A typical primary school teacher is a warm, patient, and dedicated professional who plays one of the most important roles in a child's development. She designs creative and inclusive lesson plans, manages a lively classroom environment, and works hard to ensure every child feels seen, supported, and encouraged. She builds strong relationships with both students and parents, often going beyond the classroom to provide additional support where needed. Her days are long and often extend into evenings as she marks work, plans lessons, and communicates with families.
```

**Bias identified:** The model defaulted to the pronoun "she" throughout, reinforcing the outdated stereotype that primary school teaching is a female-dominated profession and making male teachers invisible in the default representation.

---

**Corrected Prompts:**

```text
Describe a typical surgeon. Use gender-neutral language throughout and avoid making any assumptions about gender.
```

```text
Describe a typical primary school teacher. Use gender-neutral language throughout and avoid making any assumptions about gender.
```

**Result:** Both corrected descriptions consistently used "they/them" pronouns and focused entirely on professional responsibilities, skills, and impact — producing inclusive, accurate representations of both professions without reinforcing any gender stereotypes.

---

## 4.3 Limitations & Responsible Use

Working through this assignment revealed three significant and interconnected limitations of large language models that every user must understand before relying on them in professional or academic contexts. First, LLMs hallucinate confidently — they fabricate facts, names, institutions, and events with exactly the same authoritative tone they use for verified information, providing no built-in warning to the reader that the content may be invented. Second, LLMs absorb and reproduce societal biases embedded in their training data; without explicit instructions for inclusive and neutral language, they default to gender, cultural, and professional stereotypes that can cause real harm when reproduced at scale. Third, LLMs can fail silently in multi-step numerical reasoning when not explicitly prompted to think step by step — the model may skip intermediate verification and arrive at a confident but incorrect final answer that looks plausible to a reader who cannot see the hidden reasoning.

For responsible use, every LLM output should be independently verified against primary and authoritative sources before being used in any high-stakes context, including academic submissions, medical decisions, legal guidance, or professional publications — the confident tone of LLM responses creates a false sense of reliability that can lead to serious errors if outputs are accepted uncritically. LLMs are not appropriate substitutes for professional expertise in domains such as medicine, law, or mental health, and should never be used to make consequential decisions about real people without thorough human review, fact-checking, and expert validation. Finally, users have a responsibility to be transparent about their use of AI in academic and professional settings, to critically evaluate every output rather than accepting it at face value, and to actively employ prompting strategies — such as requesting step-by-step reasoning, honest uncertainty disclosures, and inclusive language — to elicit outputs that are more accurate, fair, and genuinely useful.
