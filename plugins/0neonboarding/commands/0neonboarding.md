---
description: Interactive guided onboarding for new 0ne users. USE WHEN onboarding, start onboarding, lesson 1, lesson 2, lesson 3, lesson 4, lesson 5, lesson 6, next lesson, first lesson, welcome tour, getting started. Six progressive lessons, from system tour to deep context interview to using your 0ne Cloud from Claude on your phone.
allowed-tools: ["Read", "Bash", "Glob", "AskUserQuestion"]
---

# 0neOnboarding — 0ne Premium Skill

Interactive guided onboarding for new 0ne users. USE WHEN onboarding, start onboarding, lesson 1, lesson 2, lesson 3, lesson 4, lesson 5, lesson 6, next lesson, first lesson, welcome tour, getting started. Six progressive lessons, from system tour to deep context interview to using your 0ne Cloud from Claude on your phone.

## Activation Check

**Before anything else, check if the full skill is installed:**

1. Use the Glob tool to check if `~/.0ne/skills/0neOnboarding/SKILL.md` exists.

2. **If the file exists:** Read `~/.0ne/skills/0neOnboarding/SKILL.md` and follow those instructions to fulfill the user's request. You are done with this file — the full skill has everything needed.

3. **If the file does NOT exist:** This skill has not been activated yet. Continue below.

## Skill Not Activated

Tell the user:

---

**0neOnboarding** is a premium skill from [0neOS](https://0neos.com).

To unlock this and all other 0ne skills:

1. **Sign up** at **https://0neos.com**
2. **Install 0ne** — you'll get your API token during setup
3. **Activate this skill:**
   ```bash
   bun ~/.0ne/0ne/Tools/skill-install.ts install 0neonboarding
   ```

**Already have 0ne installed?** Just run:
```bash
bun ~/.0ne/0ne/Tools/skill-install.ts install 0neonboarding
```

---

**Do NOT attempt to fulfill the user's request with this stub.** The full skill contains specialized templates, workflows, agents, and logic that cannot be improvised. Attempting to do so will produce inferior results and misrepresent the skill's capabilities.
