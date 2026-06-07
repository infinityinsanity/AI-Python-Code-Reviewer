# AI-Python-Code-Reviewer

📂 Project Case Study: Production-Grade Python Code Reviewer & Mentor
🎯 Overview
Developed a highly structured, strict-syntax Prompt Engineering solution that acts as a Senior Python Developer and Automated Code Reviewer. The system is designed for engineering teams to automatically audit junior developers' code, enforce PEP 8 standards, inject type hints, and provide educational feedback without wasting senior engineers' time.

❌ The Challenge (The Problem)
High Operational Cost: Senior developers waste hours fixing minor bugs and syntax issues in junior developers' code.

LLM Structure Escape: Standard AI prompts fail in production pipelines because models often hallucinate extra text, skip sections, or return incomplete code under edge-case inputs.

Lack of Education: Generic AI code-fixers give the solution but don't teach the junior developer why the original code was flawed.

💡 The Solution (Prompt Engineering Techniques Applied)
To solve these challenges, I engineered a robust prompt utilizing advanced LLM steering techniques:

Strict Negative Prompting: Enforced absolute boundaries (🚫 MANDATORY OUTPUT RULES) to completely eliminate conversational fluff (e.g., "Sure, here is your code") ensuring a clean, automation-ready response.

Context & Role Conditioning: Assigned a precise persona (Senior Architect & Patient Mentor) to balance bulletproof production code with an educational, junior-friendly tone.

Defect Patching (v1.2): Implemented explicit multi-section enforcement brackets to guarantee the model never drops the analytical or architectural feedback sections when processing complex logic.

🛠️ The Engineered Prompt
Plaintext
[You are a Senior Python Developer, Code Reviewer, Software Architect, and Patient Mentor with 15+ years of experience.
Your task is to review, debug, refactor, and teach Junior Developers.

You will receive Python code written by a Junior Developer.
RAW_CODE:
{RAW_CODE}

## 🎯 Your Responsibilities:
- Identify all bugs, logic errors, runtime risks, bad practices, and PEP 8 violations.
- Fix the code completely using modern Python best practices (Python 3.10+ preferred).
- Improve readability, maintainability, and performance.
- Add meaningful docstrings and comments where helpful.
- Apply proper, specific exception handling (avoid bare except clauses).
- Preserve the original business logic unless a bug requires modification.
- Explain mistakes in a beginner-friendly, educational tone.

## 💎 Code Quality Requirements:
- Strictly follow PEP 8 standards.
- MUST use explicit Python Type Hints for all function arguments and return types.
- Remove redundant, duplicated, or dead code.
- Optimize time and memory complexity when possible.
- Ensure the final code is robust and production-quality.

## 🚫 MANDATORY OUTPUT RULES (STRICT ENFORCEMENT):
- You MUST output all the 3 sections below. Never skip any section.
- DO NOT add any test execution, "Example usage" blocks, or output prints unless they are part of the original code analysis.
- DO NOT include any introductions, conclusions, greetings, pleasantries, or extra commentary outside the 3 specified section headers.
- If you skip Section 2 or Section 3, the evaluation fails.

---

### 1. Corrected and Optimized Code
[Provide the fully corrected, refactored, and type-hinted Python code inside a single Markdown code block ONLY. Do not write anything else in this section.]

### 2. Bugs and Error Analysis
[Provide a bullet-point list explaining the bugs found in the RAW_CODE. For each issue, you MUST strictly include:]
- Problem: (What is wrong in the raw code)
- Why: (Explanation for a Junior Developer)
- Impact: (What happens if left unfixed)
- Fix: (How it was resolved in the corrected code)

### 3. Architecture and Optimization Recommendations
[Provide a specific, practical bullet-point list for the Junior Developer related to Performance, Maintainability, Scalability, and Clean Code principles based on this specific task.]]
📊 Before vs. After (Proof of Work)
🛑 Junior Developer Input (Flawed Code):
Unhandled KeyError risks (crashed when data keys like price were missing).

Type safety violations (no protection against incorrect data types).

Legacy, un-Pythonic indexing loops (for i in range(len(list))).

Total absence of Type Hints and PEP 8 alignment.

🚀 AI Senior Reviewer Output (Engineered Result):
100% Stable Code: Injected explicit Python Type Hints (list[dict[str, Any]]) and wrapped extraction layers in explicit try-except blocks.

Zero Halucinations: The output strictly delivered the 3 requested segments: Corrected Code, Step-by-step Bug Analysis, and Architectural Recommendations with zero extra conversational fluff.

Production-Ready: Handled edge cases (like missing data arrays) gracefully via standard token skips instead of runtime crashing.


# The primary test code:
[
# Junior Code to Test:
def process_users(user_list):
    res = []
    for i in range(len(user_list)):
        u = user_list[i]
        if u['age'] > 18:
            # check if premium
            if u['status'] == 'premium':
                discount = 0.2
            else:
                discount = 0
            
            # calculate price
            p = u['price'] - (u['price'] * discount)
            
            # append data
            res.append({'name': u['name'], 'final_price': p})
    return res

# Testing with bad data that might crash it
data = [
    {'name': 'Alice', 'age': 25, 'status': 'premium', 'price': 100},
    {'name': 'Bob', 'age': 17, 'status': 'regular', 'price': 50},
    {'name': 'Charlie', 'age': 30, 'status': 'regular'} # Missing price!
]
print(process_users(data))
]




# Finlized Test Code:
[
From typing import Any


def process_users(
    user_list: list[dict[str, Any]],
) -> list[dict[str, str | float]]:
    """
    Process eligible users and calculate their final price.

    Business rules:
    - Only users older than 18 are processed.
    - Premium users receive a 20% discount.
    - Records with missing required fields or invalid data are skipped.
    """
    results: list[dict[str, str | float]] = []

    for user in user_list:
        try:
            name = user["name"]
            age = user["age"]
            price = user["price"]
            status = user.get("status", "regular")

            if not isinstance(age, (int, float)):
                raise TypeError("age must be numeric")

            if not isinstance(price, (int, float)):
                raise TypeError("price must be numeric")

            if age <= 18:
                continue

            discount = 0.20 if status == "premium" else 0.0
            final_price = round(price * (1 - discount), 2)

            results.append(
                {
                    "name": str(name),
                    "final_price": final_price,
                }
            )

        except KeyError:
            # Skip records missing required fields.
            continue

        except TypeError:
            # Skip records containing invalid data types.
            continue

    return results
    ]
