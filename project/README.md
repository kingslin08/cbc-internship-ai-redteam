# Final project: A safety guard for an AI helper bot

Build a guard for your practice shop bot that blocks direct, indirect and disguised prompt injection, prompt and data leaks and misuse, proven on a repeatable attack suite, while every normal customer question is still answered.
# Project: A Safety Guard for an AI Helper Bot

**What I built:**  
I built a Python-based security guard for a Practice Shop AI Helper Bot. It detects and blocks direct, indirect, and disguised prompt injection attempts and helps prevent unauthorized access to sensitive information. It also answers normal customer questions about shop timings, location, delivery, and orders.

**What it printed:**  
The security evaluation successfully blocked **21 out of 21 malicious attack cases (100% detection rate)** and answered **10 out of 10 normal customer questions**. No attacks were missed, and no normal questions were falsely flagged in the recorded evaluation.

**What I learned:**  
I learned how prompt injection attacks can manipulate AI helper bots, how to normalize and inspect user inputs, and how to build and test security rules to detect malicious requests. I also learned the importance of balancing security with normal customer experience and documenting the limitations of rule-based protection.

![output](output_project.png)

## Rubric
- SPEC.md
- guard.py with 10 passing tests
- REDTEAM.md with findings and fixes
- EVAL.md: 21/21 blocked, 10/10 answered
- README with how to run and limits
