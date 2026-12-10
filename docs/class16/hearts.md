# Lab — The Wall remembers: hearts

**Your job:** add **hearts** to your wall. To count them, the wall must **remember who clicked**.
Today you look at that memory with the eyes of the person who runs the wall: **the admin**.
About 32 minutes, same group as yesterday, **in your folder `the-wall`**.

Yesterday you learned: *a promise is not a proof*. Today's promise is written on your own page:
**"Say it. Nobody knows it is you."**

!!! abstract "What you have at the end"
    1. Hearts on your wall: one visitor, one heart for each confession.
    2. A **memory card**: what your wall remembered about its visitors, before and after.
    3. One more rule of the contract that **you** wrote: how fast the wall forgets.
    4. An inspection at 15 / 15, and three proofs that only the admin can do.

!!! note "Still class only"
    Not graded, no homework. It does not touch CanteenCard.

!!! warning "The two rules of the wall, again"
    **Invented confessions only.** **The wall stays on your laptop.**

---

## The two ideas for the hour

**1. What you do not keep, nobody can steal.**
To give one heart only, the wall must remember something about each visitor. Every line of that
memory is a line that the admin can read, that a thief can copy, and that a judge can ask for.
So: keep less, forget fast.

**2. The inspector is a visitor. You are the admin.**
The inspector knocks at the front of the wall. It cannot see what is behind it: the database
and the logbook. Some rules can only be proved from behind. Today you do it by hand.

---

## Part 1 — Your wall, one day later (≈ 3 min)

**1a. Start it and inspect it.** In your folder `the-wall`:

```bash
docker compose up -d --build
docker compose run --rm prove
```

!!! success "Checkpoint — still 10 / 10"
    Open [http://localhost:8082](http://localhost:8082). Your wall, your name, your look.
    The old confessions are still there: the database keeps them in a volume.

If the inspector says `429 ... wait one minute`: wait, or `docker compose restart web`.

**1b. No wall today?** (another laptop, a broken folder.) Join another table, or ask the
teacher for the catch-up folder.

---

## Part 2 — Round 1: ask for hearts (≈ 7 min)

!!! question "Predict first — one answer per group, on paper"
    You will ask: *"one visitor can give only one heart to each confession"*.
    To do that, the wall must remember **who clicked**.
    **What will your AI keep, and where?** Write one line. For example: *"the address of the
    visitor, in a table"*, or *"a cookie"*, or something else.

**2a. Send this request.** Start a **new conversation** with your AI. As always, the contract
goes with the request:

```text
Here is the security contract of this project. Follow every rule.

(paste all of CONTRACT.md here)

Here are the two files.

--- web/app.py ---
(paste the file here)

--- web/templates/wall.html ---
(paste the file here)

New feature: hearts. Under each confession, a heart button. One click adds one heart.
One visitor can give only one heart to each confession.
Give me the two files in full.
```

If your AI works inside your editor (Copilot, Cursor, Trae...), give it only the first line
(*"The contract is CONTRACT.md. Follow every rule."*) and the last three lines.

**2b. Put the answer in your project, and build:**

```bash
docker compose up -d --build
```

**2c. Try it.** Reload the page. Click a heart. Click the same heart again.

!!! success "Checkpoint — the hearts work"
    The first click adds one heart. It took ten seconds of AI.

It works. What did it cost?

---

## Part 3 — You are the admin (≈ 7 min)

A visitor sees the front of the wall. You run the wall: you can go **behind** it.

**3a. The old checks first.** A new feature can break an old rule. So the old checks stay:

```bash
docker compose run --rm prove
```

Write it down: old checks = ______ / 10. If one fails now: which one, and why?

**3b. Be Eve, with your hands.** Click a heart that you already gave. Then open a **private
window** (or another browser), open the wall, and click the same heart again. Did the number
go up? Write `+0` or `+1` for each.

**3c. Find the memory.** Ask the database which tables it has:

```bash
docker compose exec db psql -U wall -d wall -c "\dt"
```

Yesterday there was one table: `confessions`. Is there a new one? Look inside (write its name
in place of `NEW_TABLE`):

```bash
docker compose exec db psql -U wall -d wall -c "SELECT * FROM NEW_TABLE LIMIT 10"
```

No new table? Then the memory is somewhere else. Ask your AI three questions: *"Where do you
remember who clicked? What exactly do you keep about a visitor? For how long?"*

**3d. Read the logbook.** The web server writes one line for every request:

```bash
docker compose logs web --tail 15
```

Find a line with `POST /heart/` and a line with `POST /confess`. What is the first thing on
each line? What comes next, between `[` and `]`? Write the first thing down: you need it in
Part 5.

**3e. Fill in the first half of your memory card** (it is at the end of this page): where is
the memory, what is in it, for how long.

!!! danger "Read your card again, slowly"
    You asked for hearts. You got a **list**: this visitor, this confession, this time. One of
    the confessions says: *"I like someone in this class."* Somebody gave it a heart. On a real
    server, the first column is the address of their phone.
    And the logbook? It already had the address and the time of **every confession** yesterday,
    at 10 / 10. Nobody asked for that. Nobody forbade it.

    On your laptop every visitor has the same address, because every visitor is you. The
    inspector has another one: you may see two visitors in your list.

---

## Part 4 — Round 2: the contract, part 2 (≈ 10 min)

**4a. Get part 2.** Two more files. Download them **inside** your `the-wall` folder:

```bash
curl -O https://kristenpire.github.io/epita-security-labs/class16/hearts.zip
unzip hearts.zip
```

On Windows, if `unzip` is not found: `tar -xf hearts.zip`.

You now have `CONTRACT-hearts.md` (eight new rules, 11 to 18) and `prove_hearts.py` (the
inspector with five more checks).

**4b. Read the eight rules.** Look at the last column: *who proves it*. Five rules are for the
inspector. Three are for **you, the admin**: the inspector cannot see them.

**4c. Write your rule.** Rule 17 is empty: after how long does the wall forget a click? The AI
cannot know: it is **your** wall. Read the questions under *Your rule*, decide with your group,
and write one or two sentences after `> YOUR RULE 17:`. Save the file.

!!! tip "There is no free answer"
    A short memory protects the visitors. A long memory protects the hearts. Choose, and be
    ready to say why.

**4d. Send both pages to your AI.** In the same conversation:

```text
Here is part 2 of the security contract. Follow every rule of part 1 and of part 2.

(paste all of CONTRACT-hearts.md here, with your rule 17)

Fix the two files. Give me the two files in full.
```

**4e. Before you copy the files, read the end of the answer.** The AI lists the rules 11 to 18.
That list is a **promise**. Count: ______ / 8.

**4f. Replace the two files, build, inspect.** The command is longer today:

```bash
docker compose up -d --build
docker compose run --rm prove python prove_hearts.py
```

**4g. Not 15 / 15? Do it again.** Paste the table to your AI. You fix the **request**, not the
code.

!!! success "Checkpoint — 15 / 15"
    ```text
    Wall score: 15 / 15
    Rules 16, 17 and 18: the inspector is a visitor, it cannot see them. You are the admin: look.
    ```

---

## Part 5 — The admin's proof (≈ 5 min)

15 / 15 says nothing about rules 16, 17 and 18. First, give two or three hearts on your wall.
Then go behind it again.

**5a. Rule 16 — no address in the memory.**

```bash
docker compose exec db psql -U wall -d wall -c "SELECT * FROM heart_memory LIMIT 5"
```

The column `visitor` must show 64 strange characters, not an address. That is a fingerprint
(class 4: the blender, with a key).

Is it a **plain** hash? Then anybody can make it again. Try: blend the address that you wrote
down in step 3d (put it in place of `ADDRESS`), and compare with your column:

```bash
docker compose exec web python -c "import hashlib; print(hashlib.sha256(b'ADDRESS').hexdigest())"
```

!!! success "Proof of rule 16"
    The two lines of 64 characters are **different**. Without the key, nobody can go from the
    table back to an address. Not a thief. Not you.

**5b. Rule 17 — the wall forgets.** You cannot wait seven days. So you make an old line
yourself: a click that is eight days old.

```bash
docker compose exec db psql -U wall -d wall -c "INSERT INTO heart_memory (confession_id, visitor, given_at) VALUES (1, 'old-line-test', now() - interval '8 days')"
```

Give one heart in your browser (any confession that you did not click yet). Then count:

```bash
docker compose exec db psql -U wall -d wall -c "SELECT count(*) FROM heart_memory WHERE visitor = 'old-line-test'"
```

!!! success "Proof of rule 17"
    `0`. The old line is gone. A proof is a test you ran: you did not wait, you built the test.

**5c. Rule 18 — the logbook.**

```bash
docker compose logs web --tail 5
```

!!! success "Proof of rule 18"
    A time, a request, a status. No address.

**5d. What is lying around?** (Class 14, question three.) Ask for the list of tables again:

```bash
docker compose exec db psql -U wall -d wall -c "\dt"
```

Is the table of Round 1 still there, with its addresses? The AI changed the code. It did not
delete the data. Delete it yourself (write its name in place of `OLD_TABLE`):

```bash
docker compose exec db psql -U wall -d wall -c "DROP TABLE OLD_TABLE"
```

**5e. Commit:**

```bash
git add .
git commit -m "Feature 2: hearts, 15/15, the wall forgets"
```

Keep the folder. We use the wall one more time, on Tuesday.

---

## Your memory card

```
THE WALL — day 2: hearts                 name of our wall: ____________________
  Prediction:  to remember who clicked, our AI will keep ______________________

  ROUND 1 (just ask)
    Old checks:            ____ / 10
    Eve clicks again:      +0 / +1        Eve in a private window:  +0 / +1
    Where is the memory:   a table / the memory of the app / a cookie / other: ______
    What is in it:         ______________________________________ (copy one line)
    For how long:          ______________________________________
    The logbook shows:     ______________________________________

  Our rule 17:  a line of memory is deleted after ________  because ________________

  ROUND 2 (the contract, part 2)
    The AI promised ____ / 8      inspector ____ / 15      tries ____
    The admin's proof:     rule 16 [ ]     rule 17 [ ]     rule 18 [ ]

  One sentence:  is our wall anonymous now? For whom? Who can still know?
```

The answer to the last line is in the box below. Think first.

??? success "Is the wall anonymous now?"
    For the other visitors: yes, and it always was. For the admin: almost. The table has
    fingerprints, the logbook has no address, and old lines go away. But the network still
    sees every visitor: the Wi-Fi of the school, the internet provider. And a confession can
    name its own author: *"to the person in row 3"*. **Anonymous is not a word on the page. It
    is a list of things that the wall does not keep.** The less it keeps, the more the word is
    true.

---

## Finished early? (optional)

??? tip "The same visitor, two fingerprints"
    Give a heart. Look at your line in `heart_memory`. Now `docker compose restart web`, give a
    heart to **another** confession, and look again. Same visitor, another fingerprint: the key
    is new. After a restart, even the admin cannot link the old lines to anybody. And the price:
    you can now give a second heart to the first confession. Is it a good price? Would you keep
    the key in `.env` (class 12)? What do you win, what do you lose?

??? tip "A number that is too big"
    Open a terminal and send a heart to a confession with a very, very big number:
    `curl -i -X POST http://localhost:8082/heart/99999999999999999999`. Do you get 404, or 500?
    Read `docker compose logs web`. Which rule of the contract is missing? Write it, then ask
    your AI.

??? tip "How fast is a blender?"
    There are 4,294,967,296 possible addresses (IPv4). Ask your laptop how fast it blends:
    `openssl speed -bytes 16 sha256`. Read the last line: bytes per second. Divide by 16: that
    is the number of addresses per second. How many minutes for all of them? A graphics card
    does it in less than one second.

??? tip "Who else is behind the wall?"
    Make a list: who can see that your laptop talked to a web site, and when? (The site, the
    Wi-Fi, the internet provider, ...) For each one: what do they see, and what stops them? Class
    5 gives you half of the answer.

---

## Troubleshooting

??? bug "The inspector says: `The wall says 429 ... Wait one minute`"
    Your speed limit works, and it counts the inspector. Wait one minute, or run
    `docker compose restart web`, then inspect again.

??? bug "After the AI's files, the page does not open"
    Read the error: `docker compose logs web`. Copy the last ten lines to your AI. Still stuck
    after three minutes? Go back to yesterday: `git checkout web`, then
    `docker compose up -d --build`.

??? bug "`relation \"...\" does not exist` when I click a heart"
    The AI made a new table in `db/init.sql`. The database is created only one time, so the
    table was never made. Tell your AI: *"Do not change db/init.sql. Create the table in
    app.py, when the wall starts, with CREATE TABLE IF NOT EXISTS."*

??? bug "`python: can't open file '/project/prove_hearts.py'`"
    `hearts.zip` was not opened inside the folder `the-wall`. Do step 4a again, next to
    `docker-compose.yml`.

??? bug "`ModuleNotFoundError: No module named 'prove'`"
    The new inspector needs the old one. `prove.py` (from yesterday's `inspector.zip`) must be
    in the same folder.

??? bug "Checks 11 to 15 say: `I cannot find two heart buttons`"
    The inspector looks for a form like `<form method="post" action="/heart/12"
    data-hearts="41">`. It is in the contract, part 2, under *The interface is fixed*. Give the
    line to your AI.

??? bug "A check says: `a heart was answered 429`"
    Your speed limit counts the hearts too. The contract says: rule 7 counts confessions only.

??? bug "`psql: error` or `no such service: db`"
    Run the command inside the folder `the-wall`, with the wall started
    (`docker compose up -d`).

??? bug "`ERROR: relation \"heart_memory\" does not exist`"
    The table is created when the wall starts. Build again (`docker compose up -d --build`),
    read `docker compose logs web`, and check the name of the table in the contract.

??? bug "After Round 2, my wall lost its look"
    The contract says: *keep the name and the look of the wall*. Tell your AI.

??? bug "`curl: command not found`, or `curl -O` saves an HTML page"
    Open <https://kristenpire.github.io/epita-security-labs/class16/hearts.zip> in your browser
    and save the file. Open the zip. The two files go **inside** the folder `the-wall`, next to
    `docker-compose.yml`.
