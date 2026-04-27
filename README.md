# prompt-engineering-showcase
# Prompt Engineering: Before & After

A hands-on study comparing 3 prompting techniques across 5 real examples.

**Techniques covered:** Chain-of-Thought (CoT) · Few-shot prompting · Role prompting

---

## Summary Table

| # | Bad Prompt | Core Flaw | Best Technique |
|---|-----------|-----------|----------------|
| 1 | "Write me an essay" | No topic, length, audience, tone, or format | CoT |
| 2 | "Explain machine learning" | No indication of audience level | Few-shot |
| 3 | "Fix my code" | No code provided | Role |
| 4 | "Give me a workout plan" | No fitness level, goals, equipment, injuries, or time | CoT |
| 5 | "Summarize this article" | No article attached | Few-shot |

---

## The 3 Techniques Explained

### Chain-of-Thought (CoT)
Asks the model to reason step-by-step before giving a final answer. Best for: logic, math, planning, debugging.

### Few-shot prompting
Provides 2–3 examples of input → output before the real task. Best for: formatting, style, classification.

### Role prompting
Assigns Claude a persona or domain expert role. Best for: tone, depth, audience-appropriate language.

---

## Prompt 1: "Write me an essay"

**Domain:** Writing / vague task

### ❌ Bad prompt
```
Write me an essay
```
<img width="1118" height="354" alt="image" src="https://github.com/user-attachments/assets/82aaee15-1f46-420d-92d9-6391b7fa1331" />

**Why it fails:** No topic, length, audience, tone, or format. Claude has zero constraints.

### ✅ CoT rewrite
```
Before writing, think step by step:
1. What is the essay's central argument?
2. Who is the target audience?
3. What 3 main points support the argument?
4. What counterargument should I address?

Then write a 500-word persuasive essay arguing that cities should ban single-use plastics.
```
> CoT forces structure before content — Claude reasons through the argument, then writes.

### ✅ Few-shot rewrite
```
Here are examples of good essay openings:

Topic: Social media harms teens
Opening: "In 2023, 46% of teenagers reported feeling overwhelmed by social media. But unlike previous public health crises, this one was designed."

Topic: Remote work improves productivity  
Opening: "When offices emptied in 2020, economists expected a collapse in output. They were wrong."

Now write a compelling opening paragraph for an essay arguing that cities should ban single-use plastics.
```

<img width="1128" height="691" alt="image" src="https://github.com/user-attachments/assets/62a124c9-cc30-4769-af46-b388b02657d6" />

> Few-shot shows Claude the exact style and structure you want before asking.

### ✅ Role prompting rewrite
```
You are an experienced debate coach who has trained national championship teams. Your essays are known for their precise thesis statements and anticipating counterarguments.

Write a 500-word persuasive essay arguing that cities should ban single-use plastics. Include a clear thesis, 3 supporting arguments, and one acknowledged counterargument.
```
> Role prompting activates domain expertise and implies quality standards.

---

## Prompt 2: "Explain machine learning"

**Domain:** Technical education / wrong audience level

### ❌ Bad prompt
```
Explain machine learning
```
<img width="946" height="656" alt="image" src="https://github.com/user-attachments/assets/a9d6f0db-e566-4cbd-a700-10336ff878b3" />

**Why it fails:** No indication of audience level. Claude doesn't know if you're a 10-year-old or a PhD.

### ✅ CoT rewrite
```
Explain machine learning. Think through this step by step:
1. What is the simplest real-world analogy for ML?
2. What are the 3 core concepts a beginner must understand first?
3. What common misconceptions should I address?

Then give the explanation to someone with zero technical background.
```
> CoT anchors Claude's reasoning to the audience before generating content.

### ✅ Few-shot rewrite
```
Here are examples of great beginner tech explanations:

Concept: The internet
Explanation: "Imagine the internet as a giant postal system. Every website has an address. When you type a URL, you're sending a letter asking for a page, and the website mails it back to your screen."

Concept: Algorithms
Explanation: "An algorithm is just a recipe. It's a list of steps a computer follows to solve a problem — like a recipe tells you how to bake a cake."

Now explain machine learning in the same accessible style.
```

<img width="1014" height="686" alt="image" src="https://github.com/user-attachments/assets/7b90eeca-adda-4219-abc9-38e14380134d" />

> The examples lock in the tone, analogy style, and depth Claude should match.

### ✅ Role prompting rewrite
```
You are a science communicator who writes for a general audience (think: Kurzgesagt or Veritasium). You never use jargon without immediately explaining it, and you always use a concrete real-world example first.

Explain machine learning in under 200 words.
```

<img width="914" height="676" alt="image" src="https://github.com/user-attachments/assets/fcdd55e3-1e20-4e77-a81c-ec85813273b9" />

> The role implies an entire communication philosophy — jargon rules, example-first approach.

---

## Prompt 3: "Fix my code"

**Domain:** Debugging / missing context

### ❌ Bad prompt
```
Fix my code
```

<img width="928" height="309" alt="image" src="https://github.com/user-attachments/assets/204578ba-f40a-4026-b2d8-725b578b90b3" />

**Why it fails:** No code provided. No language. No error message. No expected behavior.

### ✅ CoT rewrite
```
Here is my Python function and the error I'm getting:

```python
def calculate_average(numbers):
    return sum(numbers) / len(numbers)
```

<img width="945" height="677" alt="image" src="https://github.com/user-attachments/assets/c83911e1-5fa4-45cf-99ec-9a195ad16826" />

Error: ZeroDivisionError when the list is empty.

Think through this step by step:
1. What is the root cause of the error?
2. What edge cases exist beyond an empty list?
3. What is the most Pythonic way to handle this?

Then show me the fixed code with an explanation.
```
> CoT + concrete context means Claude diagnoses before fixing, not just patching symptoms.

### ✅ Few-shot rewrite
```
Here are examples of how I want bugs fixed:

Bug: `name = input("name: "); print("Hello " + name + 1)`
Fix: `print("Hello " + name + str(1))` — TypeError because you can't concatenate str and int.

Bug: `for i in range(5): print(i)` (prints 0-4 but I want 1-5)
Fix: `for i in range(1, 6): print(i)` — range() is exclusive of the end.

Now fix this: `def avg(nums): return sum(nums)/len(nums)` — crashes on empty list.
```
> Few-shot sets the exact format: show the fix + a one-line explanation of why.

### ✅ Role prompting rewrite
```
You are a senior Python engineer doing a code review. You don't just fix bugs — you explain the root cause, suggest the idiomatic fix, and mention one related edge case to watch out for.

Fix this function: `def avg(nums): return sum(nums)/len(nums)`
It crashes with ZeroDivisionError when nums is empty.
```

<img width="942" height="808" alt="image" src="https://github.com/user-attachments/assets/52e41d96-07a5-4025-a16e-400caac9497a" />

> The role implies depth — not just a fix, but a teaching moment.

---

## Prompt 4: "Give me a workout plan"

**Domain:** Personalization / no constraints

### ❌ Bad prompt
```
Give me a workout plan
```

<img width="934" height="767" alt="image" src="https://github.com/user-attachments/assets/7557d7e9-357c-46fe-92e0-deff48aaea66" />

**Why it fails:** No fitness level, goals, equipment, injuries, or time. The output will be generic and possibly harmful.

### ✅ CoT rewrite
```
Create a workout plan for me. First, reason through these constraints:
- I'm a beginner (6 months of gym experience)
- Goal: build muscle, not lose weight
- Available: 3 days/week, 45 minutes per session
- Equipment: full gym access
- No injuries

Step 1: What training split makes sense for a beginner at 3 days/week?
Step 2: What rep ranges are appropriate for muscle building?
Step 3: Which compound movements should anchor each day?

Then generate the full plan.
```

<img width="932" height="835" alt="image" src="https://github.com/user-attachments/assets/52a76311-0e48-4f0e-b5df-8bebcd38b3ed" />

> CoT ensures the plan is internally consistent — Claude reasons before prescribing.

### ✅ Few-shot rewrite
```
Here are examples of workout plan formats I like:

Day A — Upper body push
- Bench press: 3×8 (rest 90s)
- Overhead press: 3×10 (rest 90s)
- Tricep dips: 2×12 (rest 60s)

Day B — Lower body
- Squat: 3×8 (rest 120s)
- Romanian deadlift: 3×10 (rest 90s)

Now create a 3-day beginner muscle-building plan in this exact format. I have full gym access and 45 min per session.
```
> Few-shot locks in format (sets × reps, rest times) without explaining it in words.

### ✅ Role prompting rewrite
```
You are a certified strength and conditioning coach (CSCS) who specializes in beginner programming. You prioritize compound movements, progressive overload, and injury prevention over complex routines.

Design a 3-day/week workout plan for a beginner with 6 months experience who wants to build muscle. They have full gym access and 45 minutes per session.
```

<img width="940" height="813" alt="image" src="https://github.com/user-attachments/assets/33fd525a-a7c2-4562-987c-f725364e3563" />

> The role's specialization (beginner programming, injury prevention) shapes priorities.

---

## Prompt 5: "Summarize this article"

**Domain:** Summarization / no format or length

### ❌ Bad prompt
```
Summarize this article
```
**Why it fails:** No article attached. No desired length. No target audience. No format (bullets? prose?).

### ✅ CoT rewrite
```
Summarize the article below. Before writing, think through:
1. What is the single main argument or finding?
2. What are the 3 most important supporting points?
3. What is the intended audience of the original article?
4. What can I safely leave out?

Then write a 3-sentence summary for a non-expert reader.

[ARTICLE TEXT HERE]
```
> CoT makes Claude identify what matters before deciding what to include.

### ✅ Few-shot rewrite
```
Here are examples of summaries I like:

Original: 800-word article on rising sea levels
Summary: Sea levels have risen 8-9 inches since 1880, accelerating in the last 25 years. The main drivers are melting ice sheets and ocean thermal expansion. Coastal cities face significant flood risk by 2100 without intervention.

Original: 1200-word piece on remote work productivity
Summary: Remote workers are 13% more productive than office workers, per Stanford research. The gains come from fewer interruptions and saved commute time. However, the benefits diminish without structured check-ins.

Now summarize this article in the same style (3 sentences, factual, no fluff):
[ARTICLE TEXT HERE]
```
> The examples teach length, density, and structure — no instructions needed.

### ✅ Role prompting rewrite
```
You are an editor at a science magazine. Your summaries are known for being concise, accurate, and jargon-free. You always lead with the most important finding, not background context.

Summarize the following article in exactly 3 sentences for a general audience:
[ARTICLE TEXT HERE]
```
> The editor role implies high standards for precision and audience-appropriate language.

---

## Key Takeaways

- **CoT** works best when the task requires reasoning before output
- **Few-shot** works best when format/style matters more than reasoning
- **Role prompting** works best when you want consistent tone and expertise level
- Combining techniques (e.g. role + CoT) is often the most powerful approach

---
*Built as part of the Anthropic Prompt Engineering course project.*
