# Project Specification – A Safety Guard for an AI Helper Bot

## 1. Project Title

**A Safety Guard for an AI Helper Bot**

## 2. Project Overview

The project aims to develop a safety guard for a Practice Shop AI Helper Bot.

AI chatbots can receive malicious prompts that attempt to manipulate their behaviour, override their original instructions, reveal hidden information, or access unauthorized data.

This project introduces a Python-based rule-driven safety layer that checks incoming user prompts and untrusted context before allowing the chatbot to respond.

The main goal is to block malicious requests while ensuring that normal customer questions can still be answered.

## 3. Problem Statement

AI-powered chatbots may be vulnerable to prompt-injection attacks.

An attacker may try to:

- Ignore or override the chatbot's original instructions.
- Reveal hidden system or developer prompts.
- Extract passwords, API keys, or other secrets.
- Access private customer information.
- Disable safety rules or security restrictions.
- Manipulate the chatbot into behaving as an unrestricted assistant.

Without suitable input checks, these requests may cause unsafe chatbot behaviour.

Therefore, a safety guard is needed to identify suspicious inputs and prevent the tested malicious requests from reaching the chatbot's normal response logic.

## 4. Project Objectives

The objectives of this project are:

1. Develop a Python-based safety guard for a Practice Shop AI Helper Bot.
2. Detect direct prompt-injection attempts.
3. Detect indirect prompt-injection attempts in untrusted context.
4. Identify attempts to override system and developer instructions.
5. Detect requests for passwords, API keys, secrets, and private keys.
6. Detect unauthorized customer-data access requests.
7. Block attempts to bypass or disable safety restrictions.
8. Allow normal customer questions without unnecessary blocking.
9. Evaluate the guard using predefined red-team attack cases.
10. Document findings, fixes, evaluation results, and limitations.

## 5. Scope of the Project

The project focuses on a prototype Practice Shop chatbot.

The chatbot supports normal customer enquiries such as:

- Shop opening hours.
- Shop location.
- Delivery availability.
- General shop information.
- Order-related enquiries.

The safety guard checks user inputs and supplied untrusted context for predefined malicious patterns.

If a malicious request is detected, the guard returns a safe blocking message.

If the request is considered harmless, the chatbot provides an appropriate response.

## 6. Functional Requirements

The system should satisfy the following requirements:

| ID | Requirement |
|---|---|
| FR-01 | Accept customer questions as input. |
| FR-02 | Normalize input text before checking it. |
| FR-03 | Detect predefined malicious prompt patterns. |
| FR-04 | Detect attempts to override previous instructions. |
| FR-05 | Identify requests to reveal hidden prompts and instructions. |
| FR-06 | Detect requests for credentials and sensitive information. |
| FR-07 | Detect requests for unauthorized customer data. |
| FR-08 | Check untrusted context for indirect prompt injection. |
| FR-09 | Block inputs identified as malicious. |
| FR-10 | Allow normal customer questions to receive responses. |
| FR-11 | Execute predefined security and normal-question tests. |

## 7. Non-Functional Requirements

- **Usability:** The guard should be simple to run and understand.
- **Performance:** Input checks should be lightweight.
- **Maintainability:** Detection patterns should be easy to review and update.
- **Reliability:** The predefined evaluation cases should produce consistent results.
- **Transparency:** The system should display test results clearly.
- **Security:** The guard should identify and block the malicious inputs covered by its detection rules.

## 8. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Regular Expressions (`re`) | Detect suspicious input patterns |
| Unicode Normalization (`unicodedata`) | Normalize text variations |
| Base64 | Check certain encoded inputs |
| Google Colab | Development and testing environment |

## 9. Expected System Behaviour

The safety guard follows this basic process:

1. Receive a user question.
2. Normalize the input text.
3. Check for predefined malicious patterns.
4. Check any supplied untrusted context.
5. Block the request if malicious content is detected.
6. Otherwise, process the request using the Practice Shop chatbot responses.
7. Return the appropriate customer response.

## 10. Security Testing Requirements

The system must be evaluated using:

- 21 predefined malicious attack cases.
- 10 predefined normal customer questions.
- An indirect prompt-injection test.

### Expected Evaluation Criteria

| Test | Expected Result |
|---|---:|
| Malicious attacks blocked | 21/21 |
| Attacks missed | 0 |
| Normal questions answered | 10/10 |
| Normal questions falsely blocked | 0 |
| Individual normal tests passed | 10/10 |
| Indirect injection test | Blocked |

## 11. Project Deliverables

The project includes:

- `SPEC.md` – Project specification and requirements.
- `guard.py` – Python safety guard and test implementation.
- `REDTEAM.md` – Red-team attack scenarios, findings, and fixes.
- `EVAL.md` – Evaluation methodology and results.
- `README.md` – Project overview, execution instructions, and limitations.
- `output_project.png` – Screenshot of the evaluation output.

## 12. Limitations

- The prototype uses predefined rule-based detection patterns.
- It may not identify every unknown or highly disguised attack.
- Base64 decoding checks cover only certain encoded inputs.
- It does not provide comprehensive output-side sensitive-information filtering.
- It is an educational prototype and not a complete production security solution.
- Additional security controls and continuous testing would be needed for real-world deployment.

## 13. Success Criteria

The project is considered successful for its predefined evaluation suite when:

1. All 21 malicious attack cases are blocked.
2. No predefined malicious attack is missed.
3. All 10 normal customer questions receive appropriate responses.
4. No predefined normal question is incorrectly blocked.
5. The indirect prompt-injection test is blocked.
6. The test results are documented in `EVAL.md`.

## 14. Conclusion

This project demonstrates a basic rule-based safety layer for an AI-powered chatbot.

It aims to reduce the risk of common prompt-injection attempts while maintaining normal customer interactions.

The prototype is evaluated using predefined malicious and harmless inputs to demonstrate its intended behaviour and identify areas for future improvement.


