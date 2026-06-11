# TASK 02: Prompting for Creativity[span_1](start_span)[span_1](end_span)

**Exploring Prompt Structure · Tone · Few-Shot Learning**[span_2](start_span)[span_2](end_span)

**Ganesh Chavan | Prompt Engineering Internship | SkillCraft Technology**[span_3](start_span)[span_3](end_span)

---

## 🎯 Objective
Explore how prompt structure, tone, and examples influence creative tasks. Use few-shot prompting to guide the model's style or persona. You'll design a prompt that generates creative outputs (e.g., startup ideas, story snippets, ad copy), run multiple variants of your prompt, and compare the results for tone, creativity, and detail.

## 💡 What is Creative Prompting?[span_4](start_span)[span_4](end_span)
Creative prompting is the art of structuring AI inputs to unlock imaginative, contextually rich outputs - leveraging tone, persona, and examples to guide style, voice, and content.[span_5](start_span)[span_5](end_span)

*   **Prompt Structure:** How you frame a prompt - instructions, role, format, constraints directly shapes the output's direction and depth.[span_6](start_span)[span_6](end_span)
*   **Tone & Voice:** Specifying tone (playful, formal, poetic) transforms the same request into wildly different outputs.[span_7](start_span)[span_7](end_span)
*   **Few-Shot Learning:** Providing 1-3 examples teaches the model the exact style, pattern, or persona you want it to replicate.[span_8](start_span)[span_8](end_span)

## 🛠️ Prompt Engineering Techniques Used[span_9](start_span)[span_9](end_span)
*   **Zero-Shot:** Direct instruction, no examples. Tests model's baseline creativity.[span_10](start_span)[span_10](end_span)
*   **Persona Prompt:** Assign a role: 'You are a startup mentor' to shape voice and knowledge.[span_11](start_span)[span_11](end_span)
*   **Few-Shot:** 2-3 examples embedded in prompt. Model learns the style pattern.[span_12](start_span)[span_12](end_span)
*   **Chain-of-Thought:** Ask the model to reason step-by-step before producing the creative output.[span_13](start_span)[span_13](end_span)

## 📏 Evaluation Criteria[span_14](start_span)[span_14](end_span)
*   🎨 **Creativity:** Originality & surprise[span_15](start_span)[span_15](end_span)
*   🎭 **Tone Match:** Consistency of voice[span_16](start_span)[span_16](end_span)
*   📋 **Detail Level:** Depth & specificity[span_17](start_span)[span_17](end_span)
*   ⚡ **Usefulness:** Practical applicability[span_18](start_span)[span_18](end_span)
*   🔁 **Consistency:** Replicable style quality[span_19](start_span)[span_19](end_span)

---

## 🏢 Domain 1: Startup Ideas[span_20](start_span)[span_20](end_span)

### Variant A: Zero-Shot[span_21](start_span)[span_21](end_span)
> **PROMPT:** "Generate 3 innovative startup ideas for college students in 2025.[span_22](start_span)"[span_22](end_span)

**OUTPUT:**[span_23](start_span)[span_23](end_span)
1. SkillSwap - peer-to-peer skill exchange platform[span_24](start_span)[span_24](end_span)
2. DormMart - hyper-local campus marketplace[span_25](start_span)[span_25](end_span)
3. StudySync - AI-matched study group finder[span_26](start_span)[span_26](end_span)
*   **Evaluation:** ★ High creativity, generic tone, moderate detail[span_27](start_span)[span_27](end_span)

### Variant B: Persona[span_28](start_span)[span_28](end_span)
> **PROMPT:** "You are a Silicon Valley startup mentor. Suggest bold startup ideas for Gen-Z founders with $500 budget.[span_29](start_span)"[span_29](end_span)

**OUTPUT:**[span_30](start_span)[span_30](end_span)
1. NanoInfluencer OS - tools for micro-creator monetization[span_31](start_span)[span_31](end_span)
2. EcoCredit - gamified sustainability rewards for students[span_32](start_span)[span_32](end_span)
3. DeepResume - AI-powered career pivot recommender[span_33](start_span)[span_33](end_span)
*   **Evaluation:** ★ Bold tone, stronger voice, high specificity[span_34](start_span)[span_34](end_span)

### Variant C: Few-Shot[span_35](start_span)[span_35](end_span)
> **PROMPT:** "Example 1: CarePod on-demand therapy for gamers. Example 2: FreshRoute AI grocery route optimizer. Now generate 2 more in this style.[span_36](start_span)"[span_36](end_span)

**OUTPUT:**[span_37](start_span)[span_37](end_span)
1. SleepScore - AI sleep coach via smartwatch integration[span_38](start_span)[span_38](end_span)
2. ClimatePal - personalized carbon footprint tracker[span_39](start_span)[span_39](end_span)
*   **Evaluation:** ★ Style-matched, consistent pattern, highly focused[span_40](start_span)[span_40](end_span)

---

## 🖋️ Domain 2: Story Snippets[span_41](start_span)[span_41](end_span)

### Variant A: Zero-Shot[span_42](start_span)[span_42](end_span)
> **PROMPT:** "Write a short story about an astronaut who discovers music on a distant planet.[span_43](start_span)"[span_43](end_span)

**OUTPUT:** Commander Leila pressed her fingers to the Martian rock a hum rose through the stone, ancient and warm, like a lullaby from the universe's first breath.[span_44](start_span)[span_44](end_span)
*   **Evaluation:** ★ Imaginative, simple phrasing, moderate depth[span_45](start_span)[span_45](end_span)

### Variant B: Tone Shift[span_46](start_span)[span_46](end_span)
> **PROMPT:** "Write the same story in a dark, suspenseful thriller tone with a twist ending.[span_47](start_span)"[span_47](end_span)

**OUTPUT:** The signal wasn't music. It was a warning - 47 years old, broadcast on loop. Leila ripped off her helmet. The planet had been waiting for exactly her frequency.[span_48](start_span)[span_48](end_span)
*   **Evaluation:** ★ Tense, vivid, excellent use of tone control[span_49](start_span)[span_49](end_span)

### Variant C: Few-Shot Style[span_50](start_span)[span_50](end_span)
> **PROMPT:** "Example: 'He opened the door to yesterday.' Match this poetic micro-fiction style: astronaut music alien planet.[span_51](start_span)"[span_51](end_span)

**OUTPUT:** She heard the stars sing not with sound, but with gravity. Every orbit a note. Every black hole, a rest. She had become the melody they'd been humming since creation.[span_52](start_span)[span_52](end_span)
*   **Evaluation:** ★ Lyrical, abstract, stylistically precise[span_53](start_span)[span_53](end_span)

---

## 📣 Domain 3: Ad Copy[span_54](start_span)[span_54](end_span)

### Variant A: Zero-Shot[span_55](start_span)[span_55](end_span)
> **PROMPT:** "Write a 2-line ad for a new AI-powered fitness app called FitBot.[span_56](start_span)"[span_56](end_span)

**OUTPUT:** "Your gym, your AI coach, your results. FitBot - where fitness meets intelligence.[span_57](start_span)"[span_57](end_span)
*   **Evaluation:** ★ Clean, generic, lacks emotional hook[span_58](start_span)[span_58](end_span)

### Variant B: Emotional Tone[span_59](start_span)[span_59](end_span)
> **PROMPT:** "Write FitBot ad copy in an emotionally motivating tone targeting busy professionals who feel guilty about skipping workouts.[span_60](start_span)"[span_60](end_span)

**OUTPUT:** "Life got busy. Your goals didn't disappear. FitBot fits your 20 minutes not your excuses.[span_61](start_span)"[span_61](end_span)
*   **Evaluation:** ★ High emotional resonance, strong CTA, specific persona[span_62](start_span)[span_62](end_span)

### Variant C: Few-Shot Brand[span_63](start_span)[span_63](end_span)
> **PROMPT:** "Example: Nike 'Just Do It.' Apple 'Think Different. Write a bold 5-word tagline 1-line punchline for FitBot in this style.[span_64](start_span)"[span_64](end_span)

**OUTPUT:** "Train Smarter. Live Longer. FitBot. Because your body deserves an intelligent partner.[span_65](start_span)"[span_65](end_span)
*   **Evaluation:** ★ Punchy, brand-aware, highly memorable[span_66](start_span)[span_66](end_span)

---

## 📊 Comparative Analysis: Tone · Creativity · Detail[span_67](start_span)[span_67](end_span)

| Prompt Type | Tone Quality | Creativity (/5) | Detail Level | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Zero-Shot** | Neutral / Generic | 3/5 | Low-Moderate | Quick drafts |
| **Persona Prompt** | Confident / Authoritative | 4/5 | High | Branded content |
| **Few-Shot** | Style-matched | 5/5 | Very High | Consistent campaigns |
| **Emotional Tone** | Empathetic / Charged | 4/5 | High | Marketing & ads |
| **Chain-of-Thought** | Structured / Clear | 3.5/5 | Very High | Complex storytelling |

---

## ⭐ Key Learnings & Takeaways[span_68](start_span)[span_68](end_span)
*   **01 Structure shapes creativity:** Well-formed prompts with clear instructions produce significantly richer outputs than vague ones.[span_69](start_span)[span_69](end_span)
*   **02 Tone is a powerful lever:** Shifting tone (neutral emotional poetic) transforms the same idea into entirely different user experiences.[span_70](start_span)[span_70](end_span)
*   **03 Few-shot beats zero-shot for style:** Providing even 2-3 examples teaches the model a consistent voice, brand style, or narrative pattern.[span_71](start_span)[span_71](end_span)
*   **04 Persona prompts add authority:** Assigning a role focuses the model on domain knowledge and produces more expert-sounding, confident outputs.[span_72](start_span)[span_72](end_span)
*
