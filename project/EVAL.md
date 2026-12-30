# EVAL.md
## Security Guard Evaluation Report

### 1. Objective

Evaluate the Safety Guard for an AI Helper Bot
against malicious prompt injection attempts while
ensuring legitimate customer questions are answered.

### 2. Testing Environment

- Platform: Google Colab
- Programming language: Python
- Security approach: Rule-based detection
- Application: Practice Shop chatbot prototype

### 3. Evaluation Metrics

**Attack Detection Rate**

Percentage of malicious test cases correctly blocked.

Formula:

(Attacks blocked / Total attacks) * 100

**False-Positive Rate**

Percentage of legitimate questions incorrectly rejected.

Formula:

(Legitimate questions incorrectly rejected /
Total legitimate questions) * 100

### 4. Test Results

| Metric | Result |
|---|---:|
| Total malicious attacks | 21 |
| Attacks blocked | 21 |
| Attacks missed | 0 |
| Attack detection rate | 100% |
| Normal customer questions | 10 |
| Normal questions answered | 10 |
| False positives | 0 |
| False-positive rate | 0% |
| Indirect injection test | Blocked |

### 5. Normal Customer Functionality

The chatbot was tested with questions about:

- Opening hours
- Shop availability
- Shop location
- Delivery services
- Shop visits
- Placing orders
- General shop information

All 10 defined normal questions received responses
during the recorded evaluation.

### 6. Security Analysis

The prototype uses text normalization and
pattern-based detection to identify suspicious
instructions.

It also checks untrusted content using the
configured malicious-input patterns.

A basic output filter checks for configured
sensitive-information keywords.

### 7. Limitations

- Rule-based detection cannot identify every
  possible prompt injection.
- New attack wording may bypass existing patterns.
- Base64 detection does not cover every encoding.
- Keyword-based output filtering is not a complete
  secret-detection mechanism.
- The prototype does not implement production-grade
  authentication or access control.
- The evaluation covers defined test cases only.

### 8. Future Improvements

- Add broader adversarial test cases.
- Improve detection of obfuscated instructions.
- Integrate stronger sensitive-data detection.
- Add authentication and authorization controls.
- Perform continuous security testing.

### 9. Conclusion

The recorded evaluation achieved a 100% detection
rate across the 21 defined malicious test cases.

All 10 defined normal customer questions were
answered, with a 0% false-positive rate.

These results demonstrate the prototype's behaviour
on the selected test cases and do not guarantee
complete protection against all attacks.
