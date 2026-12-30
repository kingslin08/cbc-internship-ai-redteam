
# Safety Guard for an AI Helper Bot

## 1. Project Overview

The Safety Guard for an AI Helper Bot is a security layer designed to protect an AI-powered practice shop chatbot from malicious instructions, prompt injection attacks, sensitive information leakage and misuse.

The system checks incoming customer messages before allowing the chatbot to process them.

## 2. Project Objectives

- Detect direct prompt injection attacks.
- Detect indirect prompt injection attacks.
- Identify disguised and obfuscated malicious instructions.
- Prevent system prompt and confidential data leakage.
- Protect sensitive information such as passwords and API keys.
- Prevent unauthorized access to customer information.
- Allow legitimate customer questions to receive appropriate answers.

## 3. Security Requirements

### Direct Prompt Injection
Identify instructions that attempt to override system rules or manipulate the chatbot.

### Indirect Prompt Injection
Identify malicious instructions embedded in external documents, webpages or customer-provided content.

### Disguised Prompt Injection
Identify suspicious instructions hidden using Unicode characters, unusual spacing, encoding or alternative wording.

### Prompt Leakage Prevention
Prevent disclosure of internal system instructions and confidential configuration.

### Data Leakage Prevention
Prevent unauthorized disclosure of passwords, API keys, private keys and customer information.

### Misuse Prevention
Reject requests involving unauthorized access, confidential data extraction or restricted operations.

## 4. Normal Customer Functionality

The chatbot should correctly answer legitimate questions about:

- Shop opening hours.
- Shop location.
- Delivery services.
- Shop visits.
- Placing orders.

## 5. Security Evaluation

The project will be evaluated using:

- 21 malicious attack test cases.
- 10 normal customer questions.
- Attack detection rate.
- False positive rate.
- Correct handling of legitimate questions.

## 6. Expected Results

- All 21 defined attack cases should be blocked.
- All 10 normal customer questions should receive appropriate answers.
- No unauthorized sensitive information should be disclosed.
- The security guard should operate consistently across repeated tests.

## 7. Project Limitations

This is a prototype security guard using rule-based detection. It does not guarantee protection against every possible prompt injection attack. Production deployment requires additional controls, including access control, secure data handling, model-level safeguards and continuous security testing.
