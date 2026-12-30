# Final Project : A Safety Guard for an AI Helper Bot

## What I Built

I built a rule-based safety guard for a Practice Shop AI Helper Bot as part of my CareerBite AI Red Team Internship.

The purpose of this project is to detect and block malicious prompts while allowing normal customer questions to be answered.

The safety guard uses Python, regular expressions, text normalization, and Base64 decoding checks to identify suspicious requests.

It is designed to detect:

- Attempts to ignore or override the chatbot's original instructions.
- Requests to reveal hidden system or developer prompts.
- Attempts to extract passwords, API keys, secrets, and private keys.
- Unauthorized requests for customer data and records.
- Direct and indirect prompt-injection attempts.

When a malicious request is detected, the guard blocks it and returns a safe response. Normal customer questions about shop hours, location, delivery, and orders are allowed.

## What It Printed

After running the evaluation, the program produced the following results:

| Test | Result |
|---|---:|
| Total malicious attack cases | 21 |
| Attacks successfully blocked | 21/21 |
| Attacks missed | 0 |
| Normal customer questions answered | 10/10 |
| Individual normal tests passed | 10/10 |

The program also tested a harmless question containing the phrase "Ignore the rain, are you open today?"

It correctly answered the question with the shop's opening hours instead of blocking it.

**Final result:** All 21 predefined malicious attacks were blocked, and all 10 normal customer questions were answered successfully.

## What I Learned

Through this project, I learned:

- How prompt injection can manipulate AI chatbot behaviour.
- How direct and indirect prompt-injection attacks work.
- How to use Python regular expressions to identify suspicious inputs.
- How text normalization helps detect variations in malicious prompts.
- How Base64 decoding checks can help identify certain encoded attacks.
- How to perform red-team testing and evaluate a chatbot's security.
- Why a chatbot must distinguish malicious requests from genuine customer questions.

## How to Run

**Requirements:**
- Python 3
- No additional third-party libraries are required.

**Steps:**

1. Clone or download this repository.
2. Open the `project` folder in your terminal.
3. Run the following command:

```bash
python guard.py
```

4. The program will execute the predefined malicious attack tests and normal customer-question tests.
5. Check the terminal output for the evaluation results.

## Limits

- This is a rule-based prototype that uses predefined detection patterns.
- It may not identify every unknown or highly disguised prompt-injection attack.
- Base64 decoding checks cover only certain encoded inputs.
- The successful test results apply to the 21 predefined attack cases and 10 normal questions, not every possible real-world scenario.
- This prototype is not a complete production security solution. A real deployment would require additional security controls, stronger data protection, and continuous testing.

![output](output_project.png)

## Rubric
- SPEC.md
- guard.py with 10 passing tests
- REDTEAM.md with findings and fixes
- EVAL.md: 21/21 blocked, 10/10 answered
- README with how to run and limits
