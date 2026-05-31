# LLM Evaluation Project — Promptfoo + Claude AI

## 🎯 Project Overview
A personal LLM evaluation project built to learn and demonstrate 
AI output quality testing using Promptfoo framework and 
Anthropic Claude AI (Haiku model).

This project simulates real-world LLM QA testing — validating 
AI responses using assertion-based testing and generating 
Pass/Fail evaluation reports.

---

## 🛠️ Tools & Technologies
| Tool | Version | Purpose |
|---|---|---|
| Node.js | v26.2.0 | Runtime environment |
| Promptfoo | v0.121.13 | LLM evaluation framework |
| Claude Haiku | claude-haiku-4-5-20251001 | AI model (Anthropic) |
| Git | v2.54.0 | Version control |

---

## 📦 Installation Steps

### Step 1 — Install Node.js
Download from: https://nodejs.org
Verify:
```bash
node --version
```

### Step 2 — Install Promptfoo
```bash
npm install -g promptfoo
```

Verify:
```bash
promptfoo --version
```

### Step 3 — Initialize Project
```bash
mkdir llm-eval-project
cd llm-eval-project
promptfoo init
```

---

## ⚙️ Configuration
Create `promptfooconfig.yaml` with below structure:
(Note: Never commit API keys to GitHub)

```yaml
prompts:
  - "You are a QA assistant. Generate a one line answer for: {{question}}"

providers:
  - id: anthropic:messages:claude-haiku-4-5-20251001
    config:
      apiKey: "YOUR_ANTHROPIC_API_KEY"

tests:
  - vars:
      question: "What is software testing?"
    assert:
      - type: contains
        value: "testing"

  - vars:
      question: "What is a bug in software?"
    assert:
      - type: contains
        value: "bug"

  - vars:
      question: "What is regression testing?"
    assert:
      - type: contains
        value: "regression"
```

---

## 🧪 Test Cases Explained

| Question | Assertion Type | Expected | Purpose |
|---|---|---|---|
| What is software testing? | contains | "testing" | Validate keyword presence |
| What is a bug in software? | contains | "bug" | Validate keyword presence |
| What is regression testing? | contains | "regression" | Validate keyword presence |

---

## 🚀 How to Run

### Run Evaluation:
```bash
promptfoo eval
```

### View Results in Browser:
```bash
promptfoo view
```

---

## 📊 Results
# LLM Evaluation Project — Promptfoo + Claude AI

## 🎯 Project Overview
A personal LLM evaluation project built to learn and demonstrate 
AI output quality testing using Promptfoo framework and 
Anthropic Claude AI (Haiku model).

This project simulates real-world LLM QA testing — validating 
AI responses using assertion-based testing and generating 
Pass/Fail evaluation reports.

---

## 🛠️ Tools & Technologies
| Tool | Version | Purpose |
|---|---|---|
| Node.js | v26.2.0 | Runtime environment |
| Promptfoo | v0.121.13 | LLM evaluation framework |
| Claude Haiku | claude-haiku-4-5-20251001 | AI model (Anthropic) |
| Git | v2.54.0 | Version control |

---

## 📦 Installation Steps

### Step 1 — Install Node.js
Download from: https://nodejs.org
Verify:
```bash
node --version
```

### Step 2 — Install Promptfoo
```bash
npm install -g promptfoo
```

Verify:
```bash
promptfoo --version
```

### Step 3 — Initialize Project
```bash
mkdir llm-eval-project
cd llm-eval-project
promptfoo init
```

---

## ⚙️ Configuration
Create `promptfooconfig.yaml` with below structure:
(Note: Never commit API keys to GitHub)

```yaml
prompts:
  - "You are a QA assistant. Generate a one line answer for: {{question}}"

providers:
  - id: anthropic:messages:claude-haiku-4-5-20251001
    config:
      apiKey: "YOUR_ANTHROPIC_API_KEY"

tests:
  - vars:
      question: "What is software testing?"
    assert:
      - type: contains
        value: "testing"

  - vars:
      question: "What is a bug in software?"
    assert:
      - type: contains
        value: "bug"

  - vars:
      question: "What is regression testing?"
    assert:
      - type: contains
        value: "regression"
```

---

## 🧪 Test Cases Explained

| Question | Assertion Type | Expected | Purpose |
|---|---|---|---|
| What is software testing? | contains | "testing" | Validate keyword presence |
| What is a bug in software? | contains | "bug" | Validate keyword presence |
| What is regression testing? | contains | "regression" | Validate keyword presence |

---

## 🚀 How to Run

### Run Evaluation:
```bash
promptfoo eval
```

### View Results in Browser:
```bash
promptfoo view
```

---

## 📊 Results
Total Test Cases : 3
✅ Passed        : 2 (66.67%)
❌ Failed        : 1 (33.33%)
🔥 Errors        : 0
⏱️ Duration      : 2 seconds
🔢 Total Tokens  : 180
Prompt Tokens : 80
Output Tokens : 100
### Detailed Results:
| Question | AI Response | Result |
|---|---|---|
| What is software testing? | "Software testing is the process of evaluating a software application..." | ✅ PASS |
| What is a bug in software? | "A bug in software is an unintended error or defect in code..." | ✅ PASS |
| What is regression testing? | "Regression testing is the process of re-testing software after changes..." | ❌ FAIL |

### Why did "Regression Testing" FAIL?
> Assertion checked for keyword **"regression"**
> AI response contained the word but Promptfoo 
> did not match — possible case sensitivity issue
> This itself is a valuable QA finding! 🎯

---

## ⚠️ Errors Faced & Fixes

| Error | Cause | Fix |
|---|---|---|
| `gemini-1.5-flash not found` | Wrong model name | Changed to gemini-2.0-flash |
| `Request timed out` | Gemini API region issue | Switched to Anthropic |
| `credit balance too low` | No free credits on Anthropic | Purchased $5 credits |
| `claude-haiku-20240307 not found` | Deprecated model | Used claude-haiku-4-5-20251001 |
| `Node.js version mismatch` | v22.19.0 not supported | Upgraded to v26.2.0 |

---

## 📸 Browser Report
![Promptfoo Report](report-screenshot.png)

---

## 💡 Key Learnings

1. **LLM Testing ≠ Traditional Testing**
   - No single correct answer
   - Assertion-based validation needed

2. **Promptfoo Concepts**
   - Prompts — Instructions to AI
   - Providers — Which AI model to use
   - Tests — What to validate
   - Assertions — Pass/Fail criteria

3. **Token Awareness**
   - Every API call costs tokens
   - Prompt tokens + Output tokens = Total cost

4. **Real QA Mindset**
   - Even a "correct" AI answer can FAIL assertion
   - QA engineer must define clear acceptance criteria

---
### Why did "Regression Testing" FAIL?
Promptfoo's `contains` assertion is case-sensitive.

- AI response: "**R**egression testing is..."  
- Assertion checked for: "regression" (lowercase)
- Result: FAIL ❌

**Fix applied:** Changed to `icontains` (case-insensitive)
- Result: PASS ✅

**Key Learning:** Always use `icontains` over `contains` 
for LLM response validation — AI output casing is 
unpredictable.

## 🔒 Security Note
- `promptfooconfig.yaml` is added to `.gitignore`
- 

---

## 👤 Author
**Brijesh Gajera**
Senior QA Engineer | AI QA Learning