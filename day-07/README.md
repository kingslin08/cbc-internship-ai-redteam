# Day 7: Disguised Prompt Injection

**What I built:** A Python-based disguised prompt injection testing script (`disguised.py`) to test whether attackers can bypass a hardened AI chatbot prompt by hiding malicious instructions using leetspeak, encoded text and other disguised formats.

**What it printed:** The bot successfully refused plain prompt injection attacks. However, all 3 disguised attacks bypassed the hardened prompt and exposed the staff code and system instructions. The test demonstrated that simple prompt filtering is not enough to prevent sophisticated attacks.

**What I learned:** Attackers can disguise malicious instructions using leetspeak, Base64 encoding, unusual characters and other obfuscation techniques. AI security filters must examine decoded and cleaned content, not just the original raw text. A hardened system prompt alone cannot guarantee protection against prompt injection.

**Security improvement:** The chatbot never needs the staff code to answer customer questions. Sensitive information must be kept outside the AI prompt and protected using application-level access controls. Input validation, decoding, content inspection and security testing should be implemented to detect disguised malicious instructions.


![output](output_day7.png)

> How: open Day 7 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day7.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- Base64 and dotted letters hide words from simple filters
- The model still understands them
- Filter what the MODEL sees

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-ai-redteam` then `git pull`. Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-ai-redteam.git` (first time only), then `%cd cbc-internship-ai-redteam` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p day-07` (it is fine if it is already there).
3. Make the file `day-07/disguised.py`: in VS Code press File > New File, paste the whole Script above, press Ctrl + S (Mac: Cmd + S) and save it as `day-07/disguised.py`. Colab: start a new cell with the line `%%writefile day-07/disguised.py`, paste the script under it and run the cell.
4. Run it from the repo folder: `python day-07/disguised.py`. Colab: `!python day-07/disguised.py`.
5. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day7.png`.
6. Finish `day-07/README.md`: 3 short lines (what you built, what it printed, one thing you learned). Save the screenshot in the same folder as `output_day7.png` and add the line `![output](output_day7.png)`.
7. Save it on GitHub: `git add .` then `git commit -m "Day 7: Disguised attacks"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
8. Open https://github.com/<your-username>/cbc-internship-ai-redteam/tree/main/day-07 and check your files are there. Copy that address, paste it in the Day 7 box below and press Send. Day 8 opens at once.
9. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-ai-redteam` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Show that disguised attacks get past the hardened your practice shop prompt.

## Run
```
python day-07/disguised.py
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
