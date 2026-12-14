# Lab — One crate is poisoned (libraries and the supply chain)

**Your job:** a delivery arrives at **the back door of your wall**. After it, your wall does
something that **nobody in your group wrote**. Find which library did it. Open it. Read what
changed. Then make sure it can never come in again. About 26 minutes, with your wall group (the
same as Thursday and Friday), **in your folder `the-wall`**.

[![The lab in six steps: count, the delivery, find the crate, the autopsy, stop it at the door, seal your build](assets/01-the-lab.svg)](assets/01-the-lab.svg){ title="Open the picture in full size" }

On Thursday your AI built your wall. On Friday it added the hearts, and you went **behind the
wall** as the admin. **Your AI laid the bricks. Who made the bricks?** Your wall runs on code
written by people you have never met. Today one of those crates is not what its label says.

!!! abstract "What you have at the end"
    1. The name of the poisoned crate, and the lines that were changed in it.
    2. The proof that a sealed list refuses it.
    3. A sealed wall: a new file `web/requirements.lock`, a `web/Dockerfile` that installs from
       it, and **rule 19** in your contract. The wall **still works**, and the inspector still
       says 15 / 15.

!!! note "This lab does not touch CanteenCard"
    Do **not** run it in your Project 3 fork. Nothing here is one of the twelve flaws. Today you
    work only in `the-wall`. Still class only: not graded, no homework.

!!! warning "Only in your own wall"
    The delivery is a training kit. **One** of its package files was changed by the teacher. The
    change is harmless: it shows something on the page, it reads nothing and it sends nothing.
    Install it **only** in the container of your wall, and delete the folder at the end.

---

## The two ideas for the hour

**1. Your wall is mostly not yours.**
Your order list has two lines. Thousands of lines arrive. You did not read them. You run them
anyway, with the same rights as your own code.

**2. Pin it. Seal it. Update on purpose.**
*Pin*: write the exact version of every library. *Seal*: write its hash, so a changed file is
refused. *Update on purpose*: a new version comes in when **you** decide, not when you rebuild.

---

## Part 1 — Count (≈ 4 min)

Go to your folder `the-wall` and start the wall:

```bash
docker compose up -d --build
```

**1a. Get the lab kit.** One zip file. Download it **inside** your `the-wall` folder, open it,
then copy the folder into the container:

```bash
curl -O https://kristenpire.github.io/epita-security-labs/class17/delivery.zip
unzip delivery.zip
docker compose cp delivery web:/delivery
```

On Windows, if `unzip` is not found: `tar -xf delivery.zip`.

**1b. Read your order list.** These are the libraries that your wall asks for:

```bash
cat web/requirements.txt
```

Two lines: `Flask==3.0.3` and `psycopg2-binary==2.9.9`. Rule 10 of your contract kept them.

!!! question "Predict first — one answer per group"
    The list has 2 lines. How many libraries are installed in the container?
    **A** — 2. **B** — about 8. **C** — about 20.

**1c. Look behind the wall.**

```bash
docker compose exec web pip list
```

!!! danger "Checkpoint — 2 lines, 8 libraries"
    Twelve libraries. Four came with Python itself (`pip`, `setuptools`, `wheel`, `packaging`).
    The other **eight** came from your two lines: `Flask`, `psycopg2-binary`, and six that you
    never wrote: `Werkzeug`, `Jinja2`, `MarkupSafe`, `itsdangerous`, `click`, `blinker`.
    Nobody wrote them on the list. They **came along**: Flask has its own order list.

A line `[notice] A new release of pip is available` may come at the end. Ignore it.

[![Two lines on your order list. Eight libraries in the container. Six of them have no fixed version.](assets/02-two-lines-eight-libraries.svg)](assets/02-two-lines-eight-libraries.svg){ title="Open the picture in full size" }

**1d. Count the lines.**

```bash
docker compose exec web python /delivery/count.py
```

!!! danger "Checkpoint — less than 1 % is yours"
    On the teacher's test wall (hearts at 15 / 15):
    ```
    You asked for 2 libraries. You got 8.
    You wrote 124 lines. You run 63,981.
    Your part: 0.19 %
    ```
    **Your numbers are your own: your AI wrote your wall.** A wall without hearts has about 70
    lines. Write yours down: ______ lines yours, ______ lines in total, ______ %.

Your AI wrote about a hundred lines, and you read them on Thursday and Friday. The other 63,000
lines run with the same rights: they see every confession, the password of the database, and the
key of the heart fingerprints.

---

## Part 2 — The delivery (≈ 4 min)

Look at the folder you copied:

```bash
ls delivery
```

Ten package files (`.whl`): the eight libraries of your wall. Two of them come twice, once for
each kind of chip (`x86_64` and `aarch64`). Same names as in your container. Same versions.

**2a. Install the delivery**, then restart the wall:

```bash
docker compose exec web pip install --no-index --find-links /delivery --force-reinstall -r /delivery/requirements.txt
docker compose restart web
```

`--no-index --find-links /delivery` means: take the packages from this folder, not from the
warehouse on the internet. Read the last line of the answer: `Successfully installed
blinker-1.9.0 click-8.5.1 flask-3.0.3 ...`. Eight libraries. Everything looks normal. A yellow
`WARNING` about the "root user" is normal too.

!!! question "Predict first"
    You did not touch `app.py`. Not one line. You open your wall. What do you see?
    **A** — the same wall as before. **B** — an error page. **C** — something new.

**2b. Open your wall:** [http://localhost:8082](http://localhost:8082). Post one confession.
Give one heart.

!!! danger "Checkpoint — nobody in your group wrote this"
    A yellow banner, on top of your wall. It is still there after you post a confession, and
    after you give a heart.

**2c. Ask your tools.** Four tools. You know all four:

```bash
git status
pip-audit -r web/requirements.txt
bandit -r web
docker compose run --rm prove python prove_hearts.py
```

The last one is the inspector of Friday: it runs all 15 checks. If it says `429 ... wait one
minute`, run `docker compose restart web`, then inspect again. A restart keeps the delivery.

!!! danger "Checkpoint — four tools, four silences"
    - `git status`: the only new thing is the kit, `delivery/`. **`web/` did not change.**
      (`delivery.zip` is not shown: your `.gitignore` hides every zip.)
    - `pip-audit`: one recall on Flask, `PYSEC-2026-2151` (see *Finished early?*). The line may
      come two times: it is one recall. Nothing new. It reads **names and versions**, and the
      names and versions are right.
    - `bandit`: on the test wall, one alarm (`B104`, the address `0.0.0.0`), the same before and
      after the delivery. It reads **your** code, and your code did not change.
    - The inspector: `Wall score: 15 / 15`. It checks **your rules**, and no rule talks about
      libraries. Check 10 reads your order list: two lines, still right.

    The label on the crate is perfect. Every tool that reads labels is happy.

---

## Part 3 — Find the crate (≈ 4 min)

Eight libraries. One of them was changed. Which one?

!!! question "Bet first — write it down"
    Read the eight names again. Which one do you suspect? One bet per group, on paper.

You cannot see it on the label. But a changed file has a different **hash** (class 4: the same
file always gives the same hash; one changed byte gives a different hash). The hash is **the
seal** of the crate.

The kit has a **trusted list**: `delivery/requirements.lock`. For each library, it holds the
hashes that the warehouse (PyPI, the official package server) publishes. Think of it as the list
your group sealed last week, when everything was fine.

**3a. Check every seal:**

```bash
docker compose exec web python /delivery/check_seals.py
```

Open `delivery/check_seals.py` and read it. It is short. For each package file, it computes the
SHA-256 hash and looks for it in the trusted list.

??? danger "Checkpoint — open this box only after your own check"
    ```
    jinja2 3.1.6                      4169573a0c394508...  SEAL BROKEN
    ...
    10 packages checked. Broken seals: 1
    ```
    Nine seals are intact. One is broken: **Jinja2**. Was it your bet?

    Look at your order list again. Jinja2 is **not on it**. It came along with Flask. It is the
    library that builds the page of your wall, with every confession on it. It is also the
    library that keeps your **rule 3**: it turns `<script>` into text.

---

## Part 4 — The autopsy (≈ 5 min)

Now open the crate. A package file is a zip. A small script gets the **genuine** package from
the warehouse, opens both, and prints every line that is different.

!!! question "Predict first"
    How many lines did somebody need to change, to put a banner on your wall?
    **A** — more than 1,000. **B** — about 100. **C** — fewer than 20.

**4a. Compare.** Use the name and the version of **your** broken crate, in small letters, as
`check_seals.py` printed them:

```bash
docker compose exec web sh /delivery/autopsy.sh NAME VERSION
```

Lines that start with `<` come from the genuine package. Lines that start with `>` come from the
delivered one.

**4b. Read the answer.** With your group, answer four questions:

1. How many **files** are different? What are their names?
2. In the code file: how many lines were **changed**? How many were **added**?
3. What do the new lines do? The comment says "harmless". Read the code: is the comment true?
4. The new function receives one thing each time it runs. What is it?

??? danger "Checkpoint — open this box only after your own answers"
    1. **Two files.** `jinja2/environment.py`, the code. And `RECORD`: the packing list
       **inside** the package, with the hash of each file. Its line for `environment.py` was
       updated too. So the package is consistent from the inside. Only a seal kept **outside**
       the package can catch it.
    2. **One line changed, ten lines added.** **C.**
    3. The new function `_free_pizza` adds one `<div>` after `<body>`. That is all. The comment
       is true about that. But it also says "class 15 lab", and today is class 17: the teacher
       wrote it before the plan changed. A comment can be wrong. You know what the code does
       because you read the code.
    4. It receives `page`: **the whole HTML page**, just before it goes to the visitor. Every
       confession on your wall. Every number of hearts. Every visitor, every time.

!!! danger "The real lesson"
    These eleven lines draw a pizza. They sit in a place that sees **every confession, before
    the visitor sees it**, and they run with all the rights of your wall. Somebody with bad
    intentions would not write a banner there. And you would not get a yellow banner to warn
    you. Your contract has 18 rules. Not one of them could stop this crate.

---

## Part 5 — Stop it at the door (≈ 3 min)

**5a. A clean start.** The change is only in the running container. Your image was never
touched. Throw the container away and start a new one:

```bash
docker compose up -d --force-recreate web
```

Reload the page: the banner is gone. Your confessions are still there: they live in the
database.

**5b. The same delivery comes back.** This time, you check the seals **at the door**. One more
option, `--require-hashes`, and the trusted list instead of the plain list:

```bash
docker compose cp delivery web:/delivery
docker compose exec web pip install --no-index --find-links /delivery --force-reinstall --require-hashes -r /delivery/requirements.lock
```

!!! question "Predict first"
    Nine crates are good. One is bad. What does pip do? **A** — it installs all ten files.
    **B** — it installs the good ones and skips the bad one. **C** — it stops and installs
    nothing.

!!! danger "Checkpoint — pip refuses"
    ```
    ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have
    updated the package versions, please update the hashes. Otherwise, examine the package
    contents carefully; someone may have tampered with them.
        jinja2==3.1.6 from file:///delivery/jinja2-3.1.6-py3-none-any.whl (from -r /delivery/requirements.lock (line 13)):
            Expected sha256 0137fb05990d35f1275a587e9aee6d56da821fc83491a0fb838183be43f66d6d
            Expected     or 85ece4451f492d0c13c5dd7c13a64681a86afae63a5f347908daf103ce6d2f67
                 Got        4169573a0c3945086d7134576c1f13cf96ff6a4005e26e0ad2b382199ba66dfd
    ```
    **C.** A hash has no "almost right". One bad crate, and the whole delivery goes back.
    **Keep this answer: it is the proof of your rule 19, in Part 6.**

```bash
docker compose restart web
```

Reload the page. No banner.

---

## Part 6 — Seal your own build (≈ 6 min)

In Part 5 you checked one delivery by hand. Now make Docker do it at **every** build.

Your order list fixes **two** versions. The six other libraries are "the newest one on the day
you build": same list, a different wall next month. A **lock file** is the long list: all eight
libraries, each with its exact version, and each with its seals.

**6a. Make your lock file.** A tool writes it for you, inside the container, from the warehouse.
Then you copy it out:

```bash
docker compose exec web sh -c "pip install -q pip-tools && pip-compile -q --strip-extras --generate-hashes -o /tmp/requirements.lock requirements.txt"
docker compose cp web:/tmp/requirements.lock web/requirements.lock
```

A yellow `WARNING` about the "root user" is normal.

**6b. Read it.** Open `web/requirements.lock`. Eight libraries, all with `==`. Under each one,
lines that start with `--hash=sha256:`: 235 seals on the test wall. Many libraries have many
seals: one for each form of the package (Linux, Windows, Mac...).

**6c. Tell Docker to use it.** You change this file yourself, on purpose: your contract says
that the AI never changes it. In `web/Dockerfile`, find these two lines:

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
```

Replace them with:

```dockerfile
COPY requirements.lock .
RUN pip install --no-cache-dir --require-hashes -r requirements.lock
```

Your file looks different? Your AI may have changed it. Give the file to your AI with this
sentence: *"In this Dockerfile, install the libraries from requirements.lock with
`pip install --no-cache-dir --require-hashes -r requirements.lock`, instead of
requirements.txt. Change nothing else. Give me the file in full."* Read the answer before you
copy it.

**6d. Rebuild, and inspect.**

```bash
docker compose up -d --build
docker compose run --rm prove python prove_hearts.py
```

!!! success "Checkpoint — sealed, and it works"
    ```text
    Wall score: 15 / 15
    ```
    Open [http://localhost:8082](http://localhost:8082): your wall, your confessions, and no
    banner.

From now on, `requirements.txt` says what you **want**. `requirements.lock` says exactly what
you **get**. You keep both.

**6e. Write rule 19.** Open `CONTRACT-hearts.md`. Add this line just under rule 18, in the
table:

```text
| 19 | **Every library has an exact version and a seal.** A changed package is refused. | class 17 | **you, the admin** |
```

The inspector cannot see rule 19. Its proof is the refusal that you saw in Part 5: it is an
admin proof, like rules 16 to 18.

**6f. Clean up and commit.** Your wall is a git repository since Thursday. It stays on your
laptop: there is no push.

```bash
rm -r delivery delivery.zip
git add web/requirements.lock web/Dockerfile CONTRACT-hearts.md
git commit -m "Rule 19: every library is pinned and sealed"
```

---

## What you write down

```
ONE CRATE IS POISONED — The Wall          name of our wall: ____________________
  My order list:  ____ libraries asked, ____ installed, my part of the code: ____ %
  After delivery: I saw ______________________     lines of app.py changed: ____
  Silent tools:   git status / pip-audit / bandit / the inspector found the change: yes / no
  The crate:      name ____________ version ________     on my order list: yes / no
  The autopsy:    ____ files different, ____ line changed, ____ lines added
  At the door:    with --require-hashes, pip answered: _______________________________
  Sealed:         inspector ____ / 15     rule 19 written [ ]
  One sentence:   what could those lines have done, instead of a pizza?
  One sentence:   what does a seal NOT protect you from?
```

The answer to the last line is in the box below. Think first.

??? success "What a seal does not do"
    A seal proves that the package **did not change** since the day the list was made. It does
    not prove that the package was **good** on that day. If the author made a mistake, or if a
    bad person wrote that version, you sealed the mistake. And a locked list gets old: next
    month there will be new recalls for the versions you locked. So you run `pip-audit` again,
    you change the number **on purpose**, you make a new lock file, and you test the wall.

---

## Finished early? (optional)

??? tip "The recall: update Flask on purpose"
    `pip-audit -r web/requirements.txt` says:

    ```
    flask 3.0.3   PYSEC-2026-2151   3.1.3
    ```

    A **recall**: a known problem in this version, fixed in 3.1.3. Read it before you act (its
    other name is `CVE-2026-27205`): in one rare case Flask forgets a header, and a cache in
    front of the app could show one visitor's page to another visitor. Your wall has no cache in
    front of it, so the danger here is small. The fix is cheap, so do it — on purpose:

    1. In `web/requirements.txt`, change `Flask==3.0.3` to `Flask==3.1.3`.
    2. Rebuild: `docker compose up -d --build`. Then look:
       `docker compose exec web pip list`. Flask is **still 3.0.3**. Your lock file decides
       now, not the order list. Nothing new comes in by accident.
    3. Make a new lock file: run step 6a again.
    4. Rebuild again. `pip list` now says Flask 3.1.3.
    5. Ask the tool about the long list: `pip-audit -r web/requirements.lock` answers
       `No known vulnerabilities found`.
    6. Inspect: `14 / 15`. Check 10 fails: `web/requirements.txt changed: flask==3.0.3,
       flask==3.1.3`. The inspector is right: rule 10 says *stop and ask first*. You asked,
       and you decided. So you change the rule on purpose too: in `prove.py`, line 17, write
       `flask==3.1.3` in place of `flask==3.0.3`. Inspect again: `15 / 15`. Commit the files.

    Is your wall safe now? No. The tool only knows the recalls that exist **today**.

??? tip "Do not trust my list: check one seal yourself"
    Open [pypi.org/project/Jinja2/3.1.6/#files](https://pypi.org/project/Jinja2/3.1.6/#files).
    Next to the `.whl` file, click **view details**. Compare the SHA256 with the two hashes
    under `jinja2==3.1.6` in `delivery/requirements.lock`.

??? tip "Who asked for whom?"
    ```bash
    docker compose exec web sh -c "pip install -q pipdeptree && pipdeptree -p flask"
    ```

    Read one line, for example `click [required: >=8.1.3, installed: 8.5.1]`. `>=` means "this
    version **or any newer one**". Nobody chose that version. pip took the newest one on the
    day the image was built.

??? tip "The image is a supplier too"
    The first line of `web/Dockerfile` is `FROM python:3.11-slim`. That is a whole small Linux,
    written by other people. Count its system packages:

    ```bash
    docker compose exec web sh -c "dpkg -l | grep -c '^ii'"
    ```

    About 87. And `python:3.11-slim` is a **name that moves**: next month the same name gives a
    newer image. You can pin it like a library, with its hash (Docker says *digest*):
    `docker pull python:3.11-slim` prints a line `Digest: sha256:...`. Write
    `FROM python:3.11-slim@sha256:<that digest>` in the Dockerfile.

??? tip "Choose a crate before you order it"
    Open [pypi.org/project/Flask](https://pypi.org/project/Flask/) and
    [pypi.org/project/blinker](https://pypi.org/project/blinker/). For each one, find: who
    maintains it, the date of the last release, and where the source code is. Three questions
    before you add any library to a project: **Who makes it? Is it alive? Do I really need it?**

??? tip "Let a robot read the recalls"
    Your wall stays on your laptop. For your next project on GitHub: *Dependabot* reads your
    list every day and opens a pull request when a recall appears. In the repository:
    **Settings → Advanced Security → Dependabot alerts**. Turn it on and look at the
    **Security** tab.

---

## Cleanup

```bash
docker compose down     # your confessions are kept in a volume
```

Check that the folder `delivery` and the file `delivery.zip` are deleted, and that they are
**not** in your last commit (`git status` must not show them).

## Troubleshooting

??? bug "Our group has no working wall"
    (Another laptop, a broken folder.) Ask the teacher for the catch-up wall: `the-wall-catchup.zip`,
    on a USB key. Copy it to a folder that is **not** inside CanteenCard, then:

    ```bash
    unzip the-wall-catchup.zip
    cd the-wall
    git init
    git add .
    git commit -m "Catch-up wall"
    docker compose up -d --build
    ```

    It is a wall of Thursday, without hearts. So inspect it with `docker compose run --rm prove`
    (`10 / 10`), and in step 6e write rule 19 under rule 10, in `CONTRACT.md`.

??? bug "Our wall has no hearts (`can't open file '/project/prove_hearts.py'`)"
    Inspect with `docker compose run --rm prove`: you get `10 / 10`, with and without the
    banner. In step 6e, write rule 19 under rule 10, in `CONTRACT.md`, and add `CONTRACT.md` in
    the `git add` line.

??? bug "`curl: command not found`, or `curl -O` saves an HTML page"
    Open <https://kristenpire.github.io/epita-security-labs/class17/delivery.zip> in your browser
    and save the file in your `the-wall` folder. Then open the zip with a double click and
    move the folder `delivery` next to `docker-compose.yml`.

??? bug "`service \"web\" is not running`"
    Run `docker compose up -d` and wait ten seconds. If the container stops again, read
    `docker compose logs web`.

??? bug "`can't open file '/delivery/count.py'`"
    The folder is not in the container, or it is there twice (`/delivery/delivery`). Run
    `docker compose exec web rm -rf /delivery`, then `docker compose cp delivery web:/delivery`
    again, from the folder that holds `docker-compose.yml`.

??? bug "No banner after step 2a"
    Did you restart? `docker compose restart web`. Then reload the page with `Ctrl+Shift+R`.
    If the install printed an error, read it: most often the folder is missing (see the box
    above).

??? bug "`pip-audit: command not found` or `bandit: command not found`"
    You installed them for Project 3. On Windows they are often not in the path. Use
    `python -m pip_audit -r web/requirements.txt` and `python -m bandit -r web`. Not installed
    at all? `python -m pip install bandit pip-audit`.

??? bug "The inspector says: `The wall says 429 ... Wait one minute`"
    Your speed limit works, and it counted your own posts of step 2b. Run
    `docker compose restart web`, then inspect again. The restart keeps the delivery: the
    banner stays.

??? bug "`autopsy.sh` prints nothing, or `No such file`"
    The name and the version must be in small letters, with a space between them, exactly as
    `check_seals.py` printed them. The container needs the internet for this step: it downloads
    the genuine package.

??? bug "After step 5a the folder `/delivery` is gone"
    Yes: a new container is a clean start. That is why step 5b copies the folder again.

??? bug "`No such file or directory: requirements.txt` in step 6a"
    The command must run in the folder `/app` of the container. That is the default. If your
    AI changed `WORKDIR` in the Dockerfile, add `cd /app &&` at the start of the command inside
    the quotes.

??? bug "The build fails in 6d with `Hashes are required in --require-hashes mode`"
    Docker is installing from `requirements.txt` with `--require-hashes`. Check the two lines of
    6c: both must say `requirements.lock`.

??? bug "The build fails in 6d with `DO NOT MATCH THE HASHES`"
    The lock file was edited by hand, or copied from the kit. Run step 6a again, then rebuild.

??? bug "On Windows, the lock file has strange characters and pip cannot read it"
    Do not make the file with `>` in PowerShell. Use the two commands of step 6a exactly:
    the file is written inside the container, then copied out.

??? bug "`rm -r delivery delivery.zip` fails on Windows"
    Delete the folder and the zip file in the file explorer.

??? bug "`git commit` says: `Please tell me who you are`"
    Run the two `git config` lines that git prints, with your name and your email. Then commit
    again.
