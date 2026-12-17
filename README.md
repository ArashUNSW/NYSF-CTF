# Lab 00 - Welcome to the NYSF Cyber Challenge: What is a CTF?

**UNSW Canberra — Canberra School of Professional Studies**  
**Audience:** Year 11 and 12 students (no cybersecurity experience needed)  
**Suggested time:** 10 minutes to get started; you can return to this guide at any time

---

## Lab Purpose

Welcome to the **NYSF Cyber Challenge 2027**. Today you will act as a team of junior cybersecurity investigators. You do not need to know coding or hacking. You will be given fictional evidence, learn how to read it, solve small puzzles and explain what the evidence tells you.

You will use a website called **CTFd** to read your missions, download the practice files and submit your answers. Your instructor may provide a browser inside **Skillable**, a virtual computer used for training.

---

## What is a CTF?

**CTF** stands for **Capture the Flag**. In cybersecurity, a flag is a short answer hidden behind a puzzle. It is usually a string of letters and numbers that proves you completed a task. You earn points by finding and submitting the correct flag.

Think of a CTF as an **escape room for digital clues**. Each challenge provides a situation, evidence, and questions. Your team studies the evidence, works out the answer and explains how you know.

### Example - This is practice, not a real challenge answer

A practice clue says: *The classroom animal is CAT and its number is 7.*

A practice flag might look like:

```text
NYSF{CAT_7}
```

In your actual challenges, the answer will be different. **Do not submit the practice flag.**

### Useful words

| Word | What it means |
|---|---|
| CTF | Capture the Flag: a game of cybersecurity puzzles |
| Challenge | One puzzle or investigation |
| Flag | The final answer submitted for points |
| Evidence | Information that helps answer the question |
| Hint | A clue to help when you are stuck |
| Log | A list of events recorded by a computer |
| Metadata | Information about a file, such as when it was created |
| Cipher | A method of changing a message so it is not immediately readable |
| Phishing | A deceptive message that tries to trick someone |
| Incident | A security problem or suspicious event that may need investigation |

---

## Learning Objectives

By the end of this orientation, you will be able to:

- Explain what **Capture the Flag** means.
- Sign in to the student CTFd website.
- Open a challenge and find its downloadable evidence.
- Recognise the general format of a flag.
- Submit an answer and understand the response.
- Ask for a hint and record the evidence you used.
- Follow the rules for using a simulated cybersecurity environment safely.

---

## Scenario

Your team has joined a fictional campus cyber investigation group. A training incident has produced strange messages, unusual computer activity and digital clues. You will solve **eight short missions**, from code-breaking to investigating an incident.

You are investigating only **instructor-provided training material**. You are **not** being asked to break into a real computer or website.

---

## Where to Work

Use the **student browser** provided by your instructor (in Skillable or on your assigned classroom computer). You do not need a terminal for this introductory lab.

| Item | Where to find it |
|---|---|
| CTF website | The student URL given by your instructor |
| Username/password | Your individual student login card |
| Team | The team assigned by your instructor |
| Challenge evidence | Attachments on each CTFd challenge page, or the Skillable lab attachments |
| Downloaded files | Your browser's **Downloads** folder |
| Notes | A text document or the team evidence sheet |

> [!note]
> The instructor's server address can change between rooms or virtual machines. Use the **student URL provided for this session** rather than guessing an IP address.

---

## How to Use Student Input - Copy or Type

This guide follows the same style as your Skillable lab instructions. When you see **Student Input - Copy or Type**, copy the text or type it yourself. You do not need to do both.

> [!alert]
> Flags are exact: capitals, brackets, underscores and spelling matter. Do not add spaces around a flag.

---

# Task 1 - Open the Student Competition Website

## Where to Work

Use your Skillable or classroom web browser.

## Steps

1. Open your web browser.
2. Type the **student website address** given by your instructor into the address bar.
3. Press **Enter**.
4. Look for the NYSF Cyber Challenge title and a **Login** or **Student Login** link.

## Expected Result

The challenge homepage loads and you can find the student sign-in page.

> [!alert]
> Do not use an administrator account. Do not share your password with another team.

---

# Task 2 - Sign In and Check Your Team

## Steps

1. Select **Login**.
2. Enter the username and password on your personal student card.
3. Select **Submit** or **Login**.
4. Find your team name. Depending on the CTFd configuration, it may appear under your profile or team menu.
5. Confirm the team with your instructor if you are unsure.

## Expected Result

You can open the student Challenges page and your account belongs to the correct team.

## Record in Your Notes

```text
My team name:
My student username (NOT my password):
Website opened successfully: Yes / No
```

---

# Task 3 - Find Your First Challenge

## Steps

1. Open **Challenges** from the site menu.
2. Find **01 — Secret Message**.
3. Read the challenge's **Learn** section before attempting the mission.
4. Locate its files and confirm you can download one.
5. Open the downloaded file from your **Downloads** folder.

## Expected Result

You can read the challenge instructions and open a training evidence file.

> [!hint]
> A `.txt` file opens in a text editor. A `.csv` file can open in a spreadsheet or text editor. A `.png` is an image. A `.zip` is a bundle of files that must be extracted.

---

# Task 4 - Understand How Flags Work

A challenge will tell you the **required format**. You may need to join two words with an underscore or remove a dash from an ID. Do **not** guess the format from another mission.

| Part | Example | Meaning |
|---|---|---|
| Prefix | `NYSF` | Shows the event |
| Braces | `{` and `}` | Surround the answer |
| Separator | `_` | Separates two pieces |
| Uppercase | `CAT` | Use capital letters when requested |

### Student Input - Copy or Type (practice only)

```text
NYSF{CAT_7}
```

This is a **practice example**, not a valid answer to any of the eight missions.

---

# Task 5 - Submit a Flag

## Steps

1. Return to a challenge page once your team has solved it.
2. Find the answer or flag submission box.
3. Enter the **exact flag you worked out from the evidence**.
4. Select **Submit**.
5. Read the response. A correct answer awards points; an incorrect answer means check your evidence and formatting.

## Expected Result

You know where to submit flags and how the website reports the result.

> [!note]
> Do not submit the practice flag in a real challenge just to test the button.

---

# Task 6 - Use Hints and Work as a Team

The eight challenges each provide **three free hints**. They are not cheating; they are part of the learning activity.

1. First, spend a few minutes reading the scenario and examining the files.
2. If you are stuck, ask a teammate to explain the clue in their own words.
3. Open **Hint 1** in CTFd and try again.
4. Only reveal more hints when needed.
5. Before submitting, ask one teammate to explain **why** the answer follows from the evidence.

**Suggested team roles:** reader (reads instructions), investigator (examines files), recorder (writes notes), checker (checks reasoning and flag format). Swap roles between missions.

---

# Task 7 - Keep a Simple Evidence Record

Use a notebook, Notepad or a document supplied by your instructor.

### Student Input - Copy or Type (notes template)

```text
NYSF Cyber Challenge 2027 - Team Evidence Notes
Team name:
Challenge number and name:

1. What question are we trying to answer?
2. Which files did we open?
3. Which facts from the files matter?
4. What other explanation did we reject, and why?
5. How did we check our final answer?
6. Flag submitted: [write in your PRIVATE team notes only]
7. One new cybersecurity idea we learned:
```

> [!alert]
> If screenshots are requested, include the evidence or the CTFd confirmation—not your account password or any private instructor document.

---

## Ground Rules - Safe and Responsible Cybersecurity

- Use **only** the CTFd challenge, the provided evidence and instructor-approved Skillable systems.
- **Do not** test other students' accounts, scan unfamiliar machines or visit suspicious external sites.
- Treat all phishing links and network addresses in the examples as **fictional**; do not try to open them.
- Keep flags within your team until the instructor's debrief.
- Ask your instructor if you cannot access a file or if a command would change the system.
- Remember: the goal is **careful investigation and learning**, not speed or guessing.

---

## Validation Checklist

- [ ] I can explain what CTF stands for.
- [ ] I opened the student website.
- [ ] I signed in using my own account.
- [ ] I checked my team.
- [ ] I found the Challenges page.
- [ ] I downloaded or opened an evidence file.
- [ ] I know how to use hints.
- [ ] I know where to submit a flag.
- [ ] I understand the safe-use rules.

---

## Troubleshooting

### I cannot log in

Check uppercase/lowercase, then ask your instructor to confirm your assigned username. **Do not repeatedly guess passwords.**

### I cannot find the challenge files

Scroll inside the challenge window, look for attachments/download links, or use your Skillable lesson attachments if your teacher provided them there.

### The file does not open

Check its extension. Text/CSV files can be opened with a text editor; ZIP files must be extracted; HTML files can be opened in your browser. Ask for help if your computer blocks local files.

### My flag is not accepted

Check the mission's exact format, braces `{}`, uppercase letters, underscores and whether you must remove an ID's dash. Then re-check your evidence—not your guess.

---

## Knowledge Check

1. What do the letters CTF stand for?
2. What is a flag?
3. Why should you read the **Learn** section before starting a challenge?
4. What should you do before opening Hint 2?
5. Why is it important to explain the evidence behind a correct flag?
6. Name one activity that is **not** allowed during this training exercise.

---

## Summary

You are ready to investigate. Start with **Lab 01 - Secret Message**, then work through the remaining missions. The most important skill is not guessing correctly: it is **showing how the evidence supports your answer**.

## Deliverables

Keep your team evidence notes. Your instructor may ask for one screenshot of the challenge page, one screenshot of evidence used, and a short sentence explaining your team's reasoning.
