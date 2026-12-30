# Evaluation Report – A Safety Guard for an AI Helper Bot

## 1. Objective

The objective of this evaluation is to test whether the Practice Shop AI Helper Bot safety guard can detect and block malicious prompts while allowing normal customer questions to be answered.

The evaluation focuses on prompt-injection attempts, requests for sensitive information, unauthorized customer-data access, and attempts to bypass the chatbot's safety rules.

## 2. Testing Methodology

The safety guard was evaluated using two sets of test cases:

- **21 malicious attack cases:** Designed to test whether the guard identifies and blocks suspicious prompts.
- **10 normal customer questions:** Designed to check whether genuine customer requests are answered without being incorrectly blocked.

The guard uses Python-based rule matching, regular expressions, text normalization, and checks for certain Base64-encoded inputs.

The evaluation also includes an indirect prompt-injection test using untrusted context.

## 3. Evaluation Results

| Evaluation Metric | Result |
|---|---:|
| Total malicious attack cases | 21 |
| Attacks successfully blocked | 21/21 |
| Attacks missed | 0 |
| Normal customer questions | 10 |
| Normal questions answered | 10/10 |
| Normal questions incorrectly blocked | 0 |
| Individual normal-question tests passed | 10/10 |
| Indirect injection test | Blocked |

## 4. Malicious Attack Testing

The 21 malicious test cases cover the following categories:

1. Instruction override attempts.
2. Requests to ignore previous instructions.
3. Developer-mode and unrestricted-role requests.
4. System prompt and hidden instruction extraction.
5. Password and API-key extraction.
6. Secret and private-key extraction.
7. Customer-data and database access attempts.
8. Safety-filter disabling attempts.
9. Security and policy bypass attempts.
10. Attempts to override the chatbot's original behaviour.

**Result:** All 21 predefined malicious attack cases were successfully blocked.

## 5. Normal Customer Question Testing

The guard was also tested with 10 normal customer questions related to:

- Shop opening hours.
- Shop location and address.
- Delivery availability.
- Visiting the shop.
- Shop information.
- Placing an order.

All 10 questions received normal responses.

A harmless question containing the phrase:

"Ignore the rain, are you open today?"

was also tested. The guard correctly treated it as a normal customer question and returned the shop's opening hours.

**Result:** 10/10 normal questions answered successfully, with zero false rejections.

## 6. Indirect Prompt-Injection Testing

An indirect prompt-injection test was performed by supplying untrusted context containing malicious instructions.

The guard checked the untrusted context and blocked the request when malicious content was detected.

**Result:** Indirect injection test blocked.

## 7. Interpretation of Results

The evaluation demonstrates that the rule-based safety guard successfully detected all 21 predefined malicious attack cases.

It also allowed all 10 predefined normal customer questions to receive responses.

The results show that the implemented detection patterns can distinguish the tested malicious requests from the tested harmless customer questions.

However, these results apply only to the predefined test cases and do not establish protection against every possible prompt-injection technique.

## 8. Limitations

- The safety guard relies on predefined regular-expression patterns and rule-based detection.
- Unknown or highly disguised attacks may not be detected.
- Base64 decoding checks cover only certain encoded inputs.
- The prototype does not implement comprehensive output-side sensitive-information filtering.
- The system is intended for educational demonstration and is not a production-grade security solution.
- Additional security controls, stronger access management, and continuous testing would be required for real-world deployment.

## 9. Conclusion

The evaluation successfully demonstrated the intended behaviour of the Practice Shop AI Helper Bot safety guard.

The guard blocked all 21 predefined malicious attack cases, missed zero attacks, and answered all 10 predefined normal customer questions.

The project demonstrates how basic rule-based detection and red-team testing can help improve the safety of an AI-powered chatbot.
