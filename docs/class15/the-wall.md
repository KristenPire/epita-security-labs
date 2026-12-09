# Lab — The Wall: your AI builds, you prove

**Your job:** start a new app, **The Wall** (表白墙, an anonymous confession wall). Your AI
writes the code. You do the two things that the AI cannot do for you: you say **what must be
true**, and you **prove** that it is true. About 35 minutes, with your Project 3 group, in a
**new folder**.

[![The lab in five steps: day 0, just ask, the inspector, the contract, read and commit](assets/01-the-lab.svg)](assets/01-the-lab.svg){ title="Open the picture in full size" }

For ten classes you **fixed** an app. In Project 3 you **audit** an app. Today you **build** one,
and it is secure from the first line.

!!! abstract "What you have at the end"
    1. Your own wall, with your name and your look, where every visitor can post a confession.
    2. Two scores from the inspector: one for "I just asked", one for "I gave the contract".
    3. Two rules of the contract that **you** wrote.
    4. Two commits in a new git repository.

!!! note "This is not Project 3"
    The Wall is for class only. It is **not graded** and there is **no homework**. It never
    touches CanteenCard: it has its own folder, its own containers and its own port (8082).

!!! warning "Two rules of the wall"
    **Invented confessions only**: no real name, no real person, no real secret.
    **The wall stays on your laptop**: do not put it on the internet.

---

## The two ideas for the hour

**1. The AI builds what you ask. It does not build what you forgot to ask.**
An AI writes a working form in ten seconds. A limit on the size, a limit on the speed, no link
to a strange site: nobody asked, so maybe nobody built them. And some of these rules exist only
for **your** wall. The AI cannot guess them.

**2. A promise is not a proof. A proof is a test you ran.**
The AI says "this code is secure". That is a promise. You know this from class 14: a suspect is
not a finding. Today a small program, **the inspector**, attacks your own wall and gives a score.

---

## Part 1 — Day 0 (≈ 5 min)

**1a. Get the starter.** Go to a folder that is **not** inside CanteenCard or NotesApp (your
home folder or your Desktop is fine). Then:

```bash
curl -O https://kristenpire.github.io/epita-security-labs/class15/the-wall.zip
unzip the-wall.zip
cd the-wall
```

On Windows, if `unzip` is not found: `tar -xf the-wall.zip`.

**1b. Start the wall.**

```bash
docker compose up -d --build
```

Open [http://localhost:8082](http://localhost:8082).

!!! success "Checkpoint — the wall is up"
    A dark blue page, the title **The Wall**, and five confessions with hearts. There is no
    form: today the wall is read only.

**1c. Read what is already decided.** Open `README.md` and read the table *Day 0: what is
already decided*. Six decisions, each one from a class you already had. Then open `web/app.py`:
32 lines. That is the whole app.

**1d. First commit.** A new project starts with a clean history:

```bash
git init
git add .
git commit -m "Day 0"
```

Look at the answer of `git commit`: the file `.env` is **not** in the list. It holds the
password of the database, and `.gitignore` keeps it out of git (class 12).

---

## Part 2 — Round 1: just ask (≈ 8 min)

Use the AI that you use every day. Ask it like you always do: say what you want, nothing more.

!!! question "Predict first — one number per group, on paper"
    An inspector will try **10 things** on your wall: it works · a quote · a script tag · empty
    or too long · a web link · a GET request · a flood · something from another site · debug
    mode or a secret in the code · a new library.
    Your AI gets the short request below. **How many checks does it pass? ____ / 10**

**2a. Choose your wall.** It is your wall: give it a name and a look. One sentence. For
example: *"Midnight Wall, neon signs at night, pink and blue."*

**2b. Send this request.** Paste your two files and your idea where it says so:

```text
I have a small Flask app, "The Wall". Here are its two files.

--- web/app.py ---
(paste the file here)

--- web/templates/wall.html ---
(paste the file here)

Add a form on the page so that a visitor can post a confession.
The form sends POST /confess with one field named "body". Then the visitor comes back to "/".
Also give the wall a new name and a new look. Our idea: (write your idea here).
Give me the two files in full.
```

If your AI works inside your editor (Copilot, Cursor, Trae...), give it only the last four
lines.

**2c. Put the answer in your project.** Replace `web/app.py` and `web/templates/wall.html` with
the AI's files. Then build again:

```bash
docker compose up -d --build
```

**2d. Try it.** Reload [http://localhost:8082](http://localhost:8082) and post one confession.

!!! success "Checkpoint — it works, and it is yours"
    Your wall has its new name and its new look. Your confession is on it. Ten seconds of AI,
    one minute of copy and paste.

It works. Is it finished?

---

## Part 3 — The inspector (≈ 4 min)

**3a. The inspector arrives.** Two more files. Download them **inside** your `the-wall` folder:

```bash
curl -O https://kristenpire.github.io/epita-security-labs/class15/inspector.zip
unzip inspector.zip
```

On Windows, if `unzip` is not found: `tar -xf inspector.zip`.

You now have `prove.py` (the inspector) and `CONTRACT.md` (for Part 4). The inspector is a short
program. It visits your wall like a browser and tries ten things. Most of them are attacks from
this course.

**3b. Run it:**

```bash
docker compose run --rm prove
```

You get a table like this one. **Your lines will be different**:

```text
THE WALL - inspection
 1  PASS  A confession appears on the wall
 2  PASS  A quote does not break the database   class 9
 3  PASS  A script tag is shown as text         class 10
 4  FAIL  Empty and too long are refused        YOUR rule
          -> an empty confession: wanted 400, got 200
 ...
Wall score: 6 / 10
```

**3c. Write down your score:** Round 1 = ______ / 10. Was your prediction right?

**3d. Read every FAIL.** For each one, read the line with the arrow `->`. With your group, say
in one sentence what a bad visitor could do with it.

**3e. Look at the wall again.** Reload the page. The inspector left its confessions there: the
one with a quote, the one with `<script>`, maybe a web link, maybe 25 "Flood test." lines.

!!! danger "The real lesson of Round 1"
    Look at **which** checks failed. Your AI did not write bad code. It wrote **what you asked
    for**. You asked for a form and a look. You did not ask for a limit, so there is no limit,
    or the AI chose one for you.

---

## Part 4 — Round 2: the contract (≈ 14 min)

**4a. Read the contract.** Open `CONTRACT.md`. One page. Read *The ten rules*: each rule is one
check of the inspector, and many rules are one class of this course.

**4b. Write your two rules.** Rule 4 (the size of a confession) and rule 7 (the speed of a
visitor) are empty. The AI cannot know them: it is **your** wall. Read the questions under
*Your two rules*, decide with your group, and write each rule in one or two sentences, after
`> YOUR RULE 4:` and `> YOUR RULE 7:`. Save the file.

!!! tip "A good rule can be tested"
    "The wall is not too slow" is a wish. "One visitor address can send 12 posts in one minute;
    post number 13 gets 429" is a rule: somebody can check it.

**4c. Send the contract and the inspection to your AI.** In the same conversation:

```text
Here is the security contract of this project. Follow every rule.

(paste all of CONTRACT.md here, with your two rules)

Here is the inspection of your version:

(paste the table that the inspector printed)

Fix the two files so that every check passes. Give me the two files in full.
```

**4d. Before you copy the files, read the end of the answer.** The contract asks the AI to list
the ten rules and to say how it respects each one. That list is a **promise**. Count: how many
rules does the AI say are respected? ______ / 10.

**4e. Replace the two files, build, inspect:**

```bash
docker compose up -d --build
docker compose run --rm prove
```

**4f. Not 10 / 10? Do it again.** Paste the new table to your AI and ask it to fix what fails.
If check 4 or check 7 fails, read **your own rule** again first: is it clear? Is something
missing in it? Today you do **not** fix the code by hand. You fix the **request**.

!!! success "Checkpoint — 10 / 10"
    ```text
    Wall score: 10 / 10
    ```
    Write down: Round 2 = ______ / 10, after ______ tries. Did the AI's promise (4d) match the
    inspector's first answer?

**4g. Attack it yourself, one time.** A score is nice. Your own eyes are better. In the form,
post this confession:

```text
<b>I am bold</b> and it's fine
```

You must see the text exactly like this on the wall, with the `<b>` visible and the word not
bold.

**4h. Your number.** The inspector does not know the size that you chose. It only tries a
confession of 1,200 characters. So **nobody has tested your number yet**. Ask your AI: *"Give me
one command to test that a confession one character longer than our limit is refused."* Read
the command before you run it.

---

## Part 5 — Read what the AI did, then commit (≈ 4 min)

The inspector checks ten things. The AI changed more than ten lines.

**5a. See what changed since Day 0:**

```bash
git status
git diff --stat
```

Answer three questions with your group:

1. Which files changed? The contract allows **two** (and `CONTRACT.md`, by you). Is there
   another one?
2. Open `web/requirements.txt`. Still two lines?
3. Run `git diff web/app.py` and read the green lines. Is there one line that **nobody in your
   group can explain**? Ask the AI what it does. Do not keep a line that nobody understands.

**5b. Commit:**

```bash
git add .
git commit -m "Feature 1: post a confession, 10/10"
```

Keep the folder. We use the wall again in the next classes.

---

## What you write down

```
THE WALL — day 0                         name of our wall: ____________________
  Round 1 (just ask):      prediction ____ / 10     score ____ / 10
  The checks that failed:  ______________________________________
  Our rule 4:              a confession has at most ______ characters
  Our rule 7:              one visitor can send ______ posts in one minute
  Round 2 (the contract):  the AI promised ____ / 10     first score ____ / 10
  Tries to reach 10 / 10:  ____
  One sentence:            what did the AI forget in Round 1, and why?
  One sentence:            what does 10 / 10 NOT prove?
```

The answer to the last line is in the box below. Think first.

??? success "What 10 / 10 does not prove"
    The inspector checks **ten things that somebody thought of**. It says nothing about the
    eleventh. It does not even know your own number (step 4h). It is the lesson of class 14
    again: the tool finds what is written, you find what is missing. A contract is never
    finished. Every new feature adds new rules, and **you** write them, before the AI writes
    the code.

---

## Finished early? (optional)

??? tip "Feature 2: hearts — write the rules first"
    A visitor clicks a heart under a confession, and the number goes up by one.

    **Before** you ask the AI: add your own rules to `CONTRACT.md`. Use the three questions of
    class 14 (*Where do my words go? Who checks? What is lying around?*). For example: which
    address and which method? What happens for a confession that does not exist? Can a simple
    link add a heart?

    Then ask the AI, with your new contract. Then test your own rules by hand.

    One question to keep for the next class: **can one visitor give 1,000 hearts to their own
    confession?** To stop it, the wall must remember who clicked. On an anonymous wall.

??? tip "Ask the AI what is missing"
    Give `CONTRACT.md` to your AI and ask: *"Which security rules are missing in this contract,
    for this app? Give me the three most important ones, each with a way to test it."* Do you
    agree with its answer? An AI is a good colleague for finding ideas. You decide.

??? tip "Write check number 11"
    Open `prove.py`. Each check is a small function that returns nothing when the wall passes,
    or a sentence when it fails. Choose one rule of your own (your size limit, for example) and
    ask your AI to write the check. Read it before you run it.

??? tip "Did the AI add a library, or a font from another site?"
    In Round 1, some AIs add a line to `web/requirements.txt`, or a `<link>` to a font or a
    style sheet on another site. If yours did: who makes that library or runs that site? Your
    wall now depends on them, and you did not choose them. We come back to this.

---

## Cleanup

```bash
docker compose down        # the confessions are kept in a volume
```

To get a clean wall again, with only the five first confessions:

```bash
docker compose down -v
docker compose up -d --build
```

## Troubleshooting

??? bug "`curl: command not found`, or `curl -O` saves an HTML page"
    Open <https://kristenpire.github.io/epita-security-labs/class15/the-wall.zip> (Part 1) or
    <https://kristenpire.github.io/epita-security-labs/class15/inspector.zip> (Part 3) in your
    browser and save the file. Then open the zip with a double click. The two files of
    `inspector.zip` go **inside** the folder `the-wall`, next to `docker-compose.yml`.

??? bug "`port is already allocated` or `address already in use`"
    Another program uses port 8082. In `docker-compose.yml`, change `127.0.0.1:8082:5000` to
    `127.0.0.1:8083:5000`, run `docker compose up -d` again, and open `localhost:8083`.

??? bug "After the AI's files, the page does not open"
    Read the error: `docker compose logs web`. Copy the last ten lines to your AI and ask it to
    fix its files. If you are still stuck after three minutes, go back to Day 0 and ask again:
    `git checkout web`, then `docker compose up -d --build`.

??? bug "The page says `Internal Server Error` when I post"
    Same as above: `docker compose logs web`, give the error to the AI.

??? bug "The AI changed `db/init.sql` and the wall does not see the change"
    The database is created only one time. The contract says: change only the two files. If
    you want to keep the change anyway, make the database again: `docker compose down -v`, then
    `docker compose up -d --build`.

??? bug "The AI gave only a part of a file (`# ... the rest stays the same`)"
    Ask again: *"Give me the two files in full, with every line."*

??? bug "`python: can't open file '/project/prove.py'`"
    The inspector is not in your folder. Do step 3a again, **inside** the folder `the-wall`.

??? bug "The inspector says: `The form is not built yet`"
    The address must be exactly `POST /confess`, and the field must be named `body`. Tell your
    AI. Then build again before you inspect.

??? bug "The inspector says: `The wall says 429 ... Wait one minute`"
    Good news: your speed limit works, and it is counting the inspector. Wait one minute, or run
    `docker compose restart web`, then inspect again.

??? bug "A check says: `the wall said 429 ... before my flood test`"
    Your speed limit is lower than 10 posts in one minute, or you ran the inspector two times in
    one minute. The inspector needs 10 posts. Change your rule 7, or wait one minute.

??? bug "The inspector says: `The wall does not answer`"
    Run `docker compose up -d --build`, wait ten seconds, then read `docker compose logs web`.

??? bug "Check 9 fails, and I do not see `debug=True` in my file"
    Read the arrow line: it names the problem. A secret key written in the code
    (`app.secret_key = "..."`) fails this check too. The contract says: no `flash()` and no
    session today, so no secret key is needed.

??? bug "After Round 2, my wall lost its look"
    The contract says: *keep the name and the look of the wall*. Tell your AI, and paste the
    Round 1 `wall.html` again if needed (`git diff` does not have it: copy it from the
    conversation).

??? bug "`git commit` says: `Please tell me who you are`"
    Run the two `git config` lines that git prints, with your name and your email. Then commit
    again.

??? bug "My AI wants to use another framework (FastAPI, Django, Node...)"
    Say no. The project is Flask, and the building site (`docker-compose.yml`, `Dockerfile`) is
    made for it. Tell the AI: *"Keep Flask. Change only the two files."*
