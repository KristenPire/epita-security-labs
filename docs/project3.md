# Project 3 — Audit CanteenCard

The final project. You get a **new app** with **hidden flaws**. Your group finds them, proves them
and fixes them. Then each of you answers a **paper quiz** on the code, alone.

- **Groups of 3.**
- **Launched in class on Thursday 3 December.**
- **Hand in by Tuesday 15 December, 23:59.**
- **Paper quiz: Wednesday 16 December**, at the start of class.
- **Worth 40% of your course grade**: paper quiz 25, project 15.

!!! abstract "AI is allowed. The paper quiz is the real test."
    You may use AI for this project. You will anyway, and that is fine.

    So the group project is the smaller part of the grade (15). The bigger part (25) is a **paper
    quiz**: alone, no laptop, no phone, no notes. Most questions show **code from CanteenCard**.
    Some questions are on **classes 3, 4 and 6**.

    If you read the code, ran the attacks and wrote the fixes **yourself**, the quiz is easy.
    If a tool or a teammate did everything, the quiz is very hard. Use AI to learn faster, not to
    learn less.

## The app

**CanteenCard** is the campus canteen card.

- A **student** has money on a card, sends money to a friend with a short message, and reads receipts.
- A **cashier** adds money to a card at the desk.
- An **admin** manages the users and has two small server tools.

It is built like NotesApp: Python, Flask, PostgreSQL, Docker Compose. You already know how to run
it and how to read it. But it is a different app, and this time **nobody tells you where the flaws are**.

The code is here: **[github.com/KristenPire/CanteenCard](https://github.com/KristenPire/CanteenCard)**

## Your mission

There are **12 planted flaws** in CanteenCard. Every one is a kind of flaw you have already seen
and fixed in NotesApp, except one. That one is new: no tool finds it, and you need to think about
the rules of money.

For each flaw, your group must:

1. **Find it** — in the code, in the running app, in the Git history or in the container.
2. **Prove it** — run the attack yourself, on your own laptop.
3. **Fix it** — change the code, run the same attack again, and see it fail.

!!! warning "Some code looks dangerous and is safe"
    Not every strange line is a flaw. A tool, or an AI, will sometimes show you code that is fine.
    That is why rule number one of this project is: **a finding is an attack that you ran.**
    If you cannot make the attack work, it is not a finding. Do not put it in your table.

## Step 1 — Get it running (10 minutes)

One member of the group does 1 and 2. Everybody does 3 and 4.

1. Open [github.com/KristenPire/CanteenCard](https://github.com/KristenPire/CanteenCard) and click
   **Fork**. Keep the name `CanteenCard`. Keep the fork **public**.
2. In the fork: **Settings → Collaborators → Add people**. Add your two teammates.
3. Clone the fork and start the app:

    ```bash
    git clone git@github.com:<the-fork-owner>/CanteenCard.git canteencard
    cd canteencard
    docker compose up
    ```

4. Open [http://localhost:8081](http://localhost:8081) and log in:

    | Role | Username | Password |
    |---|---|---|
    | Student | `alice` | `alicepw` |

    You should see alice's card, with a balance of **20.00 €**.

CanteenCard uses ports **8081** and **5433**. NotesApp uses 8080 and 5432, so both can run at the
same time.

There are 12 students, 2 cashiers and 1 admin in the app. You get **one** student account. The
other accounts are part of the audit.

## Step 2 — Audit

### Three questions for every feature

Go through the app page by page, and through the code function by function. For each one, ask:

| Question | What you look for | You saw it in |
|---|---|---|
| **Where do my words go?** | Text that you type and that goes into an SQL query, a shell command or an HTML page | Classes 9, 10 |
| **Who checks?** | Is the user logged in? Is this thing **theirs**? Do they have the right **role**? Did the request come from our own page? How many times can they try? | Classes 6, 7, 8, 11, 13 |
| **What is lying around?** | Secrets in the Git history, a weak secret, a weak password hash, a container with too many rights, files that everybody can write | Classes 5, 7, 12 |

### Tools: a good start, not the audit

Two tools read the project for you. Run them from the `canteencard` folder.

```bash
pip install bandit pip-audit

bandit -r web                          # reads your Python code
pip-audit -r web/requirements.txt      # reads the list of libraries
```

On Windows, use `python -m pip install bandit pip-audit` if `pip` is not found.

`bandit` raises **8 alarms** on CanteenCard. Only **3** of the 12 planted flaws are among them.
Two of the alarms are on code that is safe. The other nine flaws make no alarm at all.

!!! note "The tool finds what is written. You find what is missing."
    A tool looks for dangerous words in the code. It cannot see a check that **is not there**.
    It does not know the rules of your app. It does not read the Git history or the container.
    An AI assistant is a better reader than `bandit`, and it has the same two problems: it
    sometimes points at safe code, and it sometimes misses a real flaw.

### The method: Read, Run, Confirm

1. **Read.** The code, the pages, the tool output. You get a **suspect**.
2. **Run.** Attack your own CanteenCard, on your own laptop. You get a **proof**, or nothing.
3. **Confirm.** Write the finding. Fix it. Run the same attack again: it must **fail**. Then use
   the app as a normal user: it must **still work**.

A suspect is not a finding. A finding is an attack you ran.

## Step 3 — Write `AUDIT.md`

`AUDIT.md` is in the repository. It is your report. Fill in the group table, then one row per flaw:

| Column | What to write |
|---|---|
| **Flaw** | Its name. For example: SQL injection, IDOR, stored XSS. |
| **Where** | The file and the function, or the URL. |
| **How to attack** | The exact steps or the command. Another person must be able to repeat it. |
| **What the attacker gets** | What you could read, change or run. |
| **Severity** | Critical, High, Medium or Low. Be ready to say why. |
| **Fixed?** | The short id of the commit that fixes it, or "no". |

Here is a good row. It is about **NotesApp**, not CanteenCard:

| # | Flaw | Where | How to attack | What the attacker gets | Severity | Fixed? |
|---|---|---|---|---|---|---|
| example | IDOR | `web/app.py`, function `api_notes` | Log in as alice. Open `/api/notes/3`. Note 3 belongs to bob. | Any student reads the grade and the comment of any other student | High | `3f9c2ab` |

To choose the severity, ask two things: **who can do it** (anybody, any student, only the admin)
and **what do they get** (one thing, everybody's data or money, the whole server).

At the end of `AUDIT.md`, write three sentences about **the most severe flaw**: which one, why it
is the worst, and how you fixed it.

## Step 4 — Fix, on `main`

- Work on the `main` branch of your fork. Commit and push often.
- **One commit per flaw.** Put the short commit id in the last column of your table.
- After each fix, rebuild and test: `docker compose up --build`.
- A fix is good when **the attack fails and the app still works**. A fix that breaks the app is
  not a fix.
- If you find a flaw and cannot fix it, still write it in the table, with "no" in the last column.
  A flaw you found and proved counts.

!!! warning "Keep these as they are"
    I test every group's `main` branch with a script. The script needs:

    - the ports **8081** and **5433**,
    - the account **`alice` / `alicepw`**,
    - the same URLs (`/login`, `/wallet`, `/transfer`, `/search`, and the others).

    You may change everything else.

## What you hand in

Everything is in your group's fork, on the `main` branch:

- `AUDIT.md`: the group table, one row per flaw, the three sentences at the end.
- The fixes: one commit per flaw.
- `git push` before **Tuesday 15 December, 23:59**. Your hand-in is the **last commit on `main`**.

You do not send me a link. I can see the list of forks on GitHub, and your `AUDIT.md` tells me who
is in the group.

## Dates

| Date | What |
|---|---|
| **Thu 3 Dec** | Launch in class. Groups are made. Fork and run the app. |
| **Tue 15 Dec, 23:59** | Hand-in. I grade the last commit on `main` before this time. |
| **Wed 16 Dec** | **Paper quiz**, alone, at the start of class. Then the first groups present. |
| **Thu 17 Dec** | The other groups present. Then I show all 12 flaws. |

**The presentation** is short: **4 minutes per group**. Show your most severe flaw: the attack,
then the fix. All three of you speak.

## How it is graded (40% of the course)

| Part | Points | Who | What I look for |
|---|---|---|---|
| **Paper quiz** | **25** | Alone | You can read CanteenCard's code and say what is wrong, what the attacker gets, and how to fix it. And you know classes 3, 4 and 6. |
| **Project** | **15** | Group | See below |

For the project, I look at three things:

- **The audit table.** Real flaws, with an attack that works when I repeat it, and a severity
  that makes sense.
- **The fixes.** For each flaw: the attack fails, and the app still works.
- **The presentation.** Clear, short, and everybody speaks.

## The paper quiz

- **Wednesday 16 December**, at the start of class. Be on time.
- On paper. Alone. **No laptop, no phone, no notes.**
- Multiple choice, 25 questions, 35 minutes. One of them is a gift.
- **15 questions show real code from CanteenCard** and ask, for example: what is the flaw here?
  Which line must change? Is this code safe, and why? What does the attacker get?
- **9 questions are on the course**: class 3 (symmetric encryption), class 4 (hashing, integrity,
  asymmetric encryption) and class 6 (authentication: sessions, JWT, MFA). Read these three decks
  again: [Slides](slides.md).
- The best preparation: do the project yourself. Read every function of `web/app.py` at least
  once. For every row of your table, be able to explain the attack and the fix without your
  teammates.

## Rules

!!! danger "Only your own laptop"
    Attack **only** your own CanteenCard, at `localhost`, on your own laptop. The same command on
    a server that is not yours is a crime. This is the ethics charter you signed in Class 2.

- **AI is allowed.** Other groups' forks are public: looking is not forbidden, copying teaches
  you nothing, and the quiz is alone.
- **Do not put a finding in your table if you did not run the attack yourself.**
- Write in simple English. Short sentences are fine.

## If something goes wrong

- **"Port is already allocated"** — another program uses 8081 or 5433. Stop it, then `docker compose up` again.
- **You broke the database** — reset it: `docker compose down -v`, then `docker compose up`.
- **Your code change does nothing** — you forgot to rebuild: `docker compose up --build`.
- **`python3` is not found (Windows)** — use `python` or `py`.
- **Stuck for more than 15 minutes** — ask in class, or write to me. Say what you tried.
