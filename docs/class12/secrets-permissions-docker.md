# Lab — Change the locks, take back the keys (secrets, permissions, Docker)

**Your job, in one hour:** find a password that was **deleted in September** — and is still there.
Then find out **who the app really is** inside its container, and what it can reach. Then fix
both: **change the locks** (new secrets, kept out of Git) and **take back the keys** (no root, no
loose files, no Docker socket). About 30 minutes, with your pair.

[![The hour in four steps: find what Git remembers, change the locks, take back the keys, prove it](assets/01-the-hour.svg)](assets/01-the-hour.svg){ title="Open the picture in full size" }

For six classes you closed doors so Eve cannot get in. Today's question is different:
**if one bug gets through anyway, how much does Eve get?** Three flaws, one answer:
**secret in Git history (#12), loose Linux permissions (#6), insecure container (#13).**

!!! abstract "What you hand in — three finds, then the fix"
    1. The old secrets, read from a file that no longer exists (Git history).
    2. Proof of who the app is and what it can reach: `root`, world-writable files, the Docker socket.
    3. Your fixed app: new secrets in `.env` (not in Git), a non-root user, no extra mounts —
       and the app **still works**.

!!! warning "Only your own app — and we only look"
    You work **only** on your own NotesApp clone, on your own machine. In Part 3 you will see that
    the container can reach your laptop's Docker socket. **Proving it is there is enough.** We do
    not use it. Using it on a machine that is not yours is a crime.

---

## The two ideas for the whole hour

**1. You cannot take a secret back. You can only change the lock.**
Git is a notebook where you can only **add** pages. Deleting a file adds a new page that says
"deleted". The old page is still in the notebook — and everyone who cloned the project has a copy
of the whole notebook. So a secret that was committed once is public forever. The only real fix:
make that secret **useless**. Change the lock.

**2. Give every program only the keys it needs.**
One day a bug will get through. When it does, Eve gets exactly the power of the program she broke
into. If the program is `root`, with every file open and a line to Docker, she gets everything.
If the program holds one small key, she gets one small room. This is called **least privilege**.

---

## Part 1 — Find what Git remembers (≈ 6 min)

Go to your NotesApp clone. Look at the history of one file:

```bash
git log --oneline -- web/config.py
```

```
aac1eb6 Move config to environment variables
9f1e9fe Add hard-coded config for database and JWT
```

The file was added, then removed on 9 September. Check that it is really gone:

```bash
ls web/config.py
```

!!! question "Predict first — commit with your pair"
    The file does not exist any more. Can you still read what was inside? Yes or no?

Ask Git for the file **as it was** in the first commit:

```bash
git show 9f1e9fe:web/config.py
```

!!! danger "Checkpoint — the deleted file is still there"
    You can read all three secrets: the database password `notesapp_pg_pw_2024`, the JWT secret
    `s3cr3t`, and the session key `dev-session-key`. Deleting the file did not delete the page.

[![Git as a logbook: the page from 2 September with the three secrets is still bound in, after the page from 9 September that says deleted. git show opens the old page. Every clone is a full copy.](assets/02-logbook.svg)](assets/02-logbook.svg){ title="Open the picture in full size" }

Now a second surprise. The commit message says the config was *moved* out of the code. Search the
project **as it is today**:

```bash
git grep -n "notesapp_pg_pw_2024"
```

!!! danger "Checkpoint — moved, not gone"
    On an untouched NotesApp: **4 lines in 3 files** (`docker-compose.yml` twice, `web/Dockerfile`,
    `web/app.py`). The password was never changed. It was only copied to new places.

[![The same password on four sticky notes in three files: docker-compose.yml lines 7 and 25, web/Dockerfile line 17, web/app.py line 28](assets/03-four-notes.svg)](assets/03-four-notes.svg){ title="Open the picture in full size" }

Last: your own secret. In class 7 you made a strong `JWT_SECRET`. Where is it?

```bash
git grep -n "JWT_SECRET" -- docker-compose.yml
```

!!! danger "Checkpoint — yours too"
    If you see a long random value there, it is committed. If you pushed, it is on GitHub. It is a
    good secret — and it is burned. You will replace it in Part 2.

??? tip "Let a tool search for you: gitleaks (optional)"
    `gitleaks` reads every commit and looks for secrets:

    ```bash
    docker run --rm -v "$PWD:/repo" ghcr.io/gitleaks/gitleaks:latest detect --source /repo -v
    ```

    Predict first: how many leaks will it find? On the original NotesApp it says **`no leaks
    found`**. It misses `s3cr3t` and `notesapp_pg_pw_2024`, because they look like normal words, not
    like random keys. But it **does** find a strong secret like your class 7 `JWT_SECRET`. A scanner
    helps. A clean scan is not proof.

---

## Part 2 — Change the locks (≈ 9 min)

Removing the old secrets from Git history is hard, and it does not reach the copies other people
already have. So we do the thing that always works: **make the old secrets useless.**

Here is where everything will live when you are done:

[![docker-compose.yml in Git holds only the names of the secrets. The .env file on your machine holds the real values and is never committed. docker compose up puts them together inside the running app.](assets/04-names-and-values.svg)](assets/04-names-and-values.svg){ title="Open the picture in full size" }

**2a. Make three new secrets.** Run this three times and keep the three values:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

**2b. Put them in a file that Git never sees.** Create a file named `.env` next to
`docker-compose.yml`:

```
POSTGRES_PASSWORD=paste-value-1
JWT_SECRET=paste-value-2
SECRET_KEY=paste-value-3
```

Check that Git ignores it:

```bash
git check-ignore -v .env
git status --short
```

!!! success "Checkpoint — invisible to Git"
    The first command answers with a line of `.gitignore` (like `.gitignore:13:.env`). The second
    one does **not** list `.env`.

**2c. Make `docker-compose.yml` read the file.** Replace the real values with names. There are
**four** lines to change (one under `db`, three under `web`):

```yaml
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      JWT_SECRET: ${JWT_SECRET}
      SECRET_KEY: ${SECRET_KEY}
```

**2d. No default in the code.** In `web/app.py`, the three secrets must come from the environment
and nowhere else:

```python
DB_PASSWORD = os.environ["POSTGRES_PASSWORD"]
JWT_SECRET = os.environ["JWT_SECRET"]
SECRET_KEY = os.environ["SECRET_KEY"]
```

**2e. Change the lock on the database itself.** The database still has the old password. A new
value in `.env` does not change it. Tell the database (paste your new value 1):

```bash
docker compose exec db psql -U notesapp -d notesapp \
  -c "ALTER USER notesapp PASSWORD 'paste-value-1';"
```

It answers `ALTER ROLE`. Now rebuild:

```bash
docker compose up -d --build
```

**Prove the old key is dead.** Try the password from Git history:

```bash
docker compose exec web python -c "import psycopg2; psycopg2.connect(host='db', dbname='notesapp', user='notesapp', password='notesapp_pg_pw_2024'); print('OLD PASSWORD STILL WORKS')"
```

!!! success "Checkpoint — the old password is refused"
    `FATAL:  password authentication failed for user "notesapp"`. The page is still in the
    notebook. The key on it opens nothing. Log in to the app in your browser: it still works.
    (Everyone was logged out — the session key changed. That is normal.)

[![The old key from the Git page is refused by the database, because the lock was changed with ALTER USER. The new key from .env opens it.](assets/05-old-key-new-lock.svg)](assets/05-old-key-new-lock.svg){ title="Open the picture in full size" }

!!! warning "Other keys from classes 3 and 4"
    If you put an encryption key (class 3) or an HMAC key (class 4) in `docker-compose.yml`, move
    them to `.env` too. **Do not change the value of your class 3 encryption key today**: your old
    comments would become unreadable. In real life you would decrypt everything and encrypt it
    again with a new key.

---

## Part 3 — Take back the keys (≈ 10 min)

**3a. Look first.** Who is the app, inside its container?

```bash
docker compose exec web id
```

!!! question "Predict first"
    In class 9, your injected `; id` printed one line. Do you remember it? You fixed the injection.
    Did that line change?

```
uid=0(root) gid=0(root) groups=0(root)
```

Now look at two files:

```bash
docker compose exec web ls -l /app/config.env /app/backups/
```

```
-rw-rw-rw- 1 root root 50 … /app/config.env
-rwxrwxrwx 1 root root 81 … users_backup.sql
```

Read the ten characters in groups of three:

[![The ten characters of ls -l: file type, then three for the owner, three for the group, three for everyone else. Before: rw-rw-rw-, everyone can read and change config.env. After: rw-r-----, only the owner writes app.log.](assets/06-nine-letters.svg)](assets/06-nine-letters.svg){ title="Open the picture in full size" }

So **every user** in the container can read **and change** these two files. Open them:

```bash
docker compose exec web cat /app/config.env /app/backups/users_backup.sql
```

Last, two things that should not be in a grades app at all:

```bash
docker compose exec web ls -l /var/run/docker.sock
docker compose exec web ls /host
```

!!! danger "Checkpoint — root, open files, and a line to Docker"
    The app is `root`. Two files with passwords are open to everyone. `/host` is your **whole
    project folder**, seen from inside the container. And `docker.sock` is the door of the Docker
    engine on **your laptop**: a program that can talk to it can start any container, with any
    folder of your laptop inside. We stop here. Seeing the file is the proof.

**3b. Fix the image.** In `web/Dockerfile`, delete everything from the comment
`# Create log / config / backup locations.` down to the comment `# No USER directive on purpose…`
and put this in its place:

```dockerfile
# The app gets its own user and one folder it may write to: its log.
RUN useradd --system --no-create-home notesapp \
    && mkdir -p /var/log/notesapp \
    && touch /var/log/notesapp/app.log \
    && chown -R notesapp:notesapp /var/log/notesapp \
    && chmod 0750 /var/log/notesapp \
    && chmod 0640 /var/log/notesapp/app.log

# Everything after this line runs as notesapp, not root.
USER notesapp
```

Three changes in one block: a user that is **not root**; the log is open to **its owner only**
(`rw-r-----`); and `config.env` and the password backup are **not created at all**. A file that
does not exist cannot leak.

**3c. Fix the mounts.** In `docker-compose.yml`, under `web`, delete the whole `volumes:` part:

```yaml
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - .:/host
```

A grades app does not need Docker, and it does not need your project folder. Rebuild:

```bash
docker compose up -d --build
```

??? tip "One more door: the database port (optional)"
    Under `db`, the lines `ports:` / `- "5432:5432"` open the database to your whole network. The
    app does not use that door — it talks to `db` inside Docker's own network. Delete the two lines
    and rebuild: the app still works, and the database has no street door any more.

---

## Part 4 — Prove it (≈ 5 min)

Run the same commands as in Part 3:

```bash
docker compose exec web id
docker compose exec web ls -l /app/config.env /app/backups /var/run/docker.sock /host
docker compose exec web touch /app/newfile
```

!!! success "Checkpoint — one small key"
    - `id` → `uid=999(notesapp) gid=999(notesapp)` (your number can be different; the name matters).
    - `ls` → four times `No such file or directory`.
    - `touch` → `Permission denied`. The app cannot even change its own code.

No secret left in the files Git follows:

```bash
git grep -n -e notesapp_pg_pw_2024 -e s3cr3t -e dev-session-key
git status --short
```

!!! success "Checkpoint — nothing to find"
    `git grep` prints nothing. `git status` shows your changed files, and **no** `.env`.

And the app still does its job. In your browser: log in as **alice** and see the grades; log in as
**prof.turing** and save a grade; log in as **admin** and ping `127.0.0.1`.

!!! success "Checkpoint — still works"
    All three work. The app never needed root, the open files, or the socket.

The whole hour, in one picture:

[![Before: the app is root, with two open password files, a tunnel to the Docker engine and to your project folder. One bug gives Eve everything. After: the app is notesapp, with one log file and no tunnel. One bug gives Eve one small user inside the container.](assets/07-before-after.svg)](assets/07-before-after.svg){ title="Open the picture in full size" }

---

## What you hand in

```
SECRETS + LEAST PRIVILEGE — NotesApp flaws #12, #6, #13 closed

  Find:   git show 9f1e9fe:web/config.py  -> DB password: ____________  (deleted on 9 Sept)
          git grep (today)                -> ____ lines in ____ files   (expect: 4 in 3)
          docker compose exec web id      -> ____                       (expect: uid=0(root))
          /app/config.env                 -> ____                       (expect: -rw-rw-rw-)

  Fix:    3 new secrets in .env (not in Git), ${...} in docker-compose.yml, no default in app.py
          ALTER USER on the database
          Dockerfile: USER notesapp, log 0640, no config.env, no backup
          docker-compose.yml: no docker.sock, no /host

  Closed: old DB password                 -> ____   (expect: password authentication failed)
          id                              -> ____   (expect: uid=…(notesapp))
          config.env, backups, docker.sock, /host -> ____ (expect: No such file, 4 times)

  Still works: alice sees grades [ ]  teacher saves a grade [ ]  admin ping [ ]
```

Commit your fixed `docker-compose.yml`, `web/Dockerfile` and `web/app.py`. **Do not commit `.env`.**
Add a file `.env.example` with the three names and **no values**, so the next developer knows what
to fill in:

```
POSTGRES_PASSWORD=
JWT_SECRET=
SECRET_KEY=
```

!!! tip "The deeper lesson — plan for the day a bug gets through"
    You will never close every door. So decide **now** what Eve finds behind the door: a root
    account, files full of passwords and a line to Docker — or one small user that can write one
    log file. And when a secret leaks, do not hide it. Change it.

---

## Cleanup

```bash
docker compose down     # your data is kept in a volume
```

## Troubleshooting

??? bug "The web container stops: `KeyError: 'POSTGRES_PASSWORD'`"
    Compose did not find your `.env`. It must be in the **same folder** as `docker-compose.yml`, and
    its name is exactly `.env`. Check the three names inside, then `docker compose up -d --build`.

??? bug "Login gives *Internal Server Error* after Part 2"
    Run `docker compose logs web`. If you see `password authentication failed`, the database still
    has a different password than your `.env`. Run the `ALTER USER` command from 2e again, with the
    exact value from `.env`. Then `docker compose restart web`.

??? bug "I am lost with the database password"
    Start from zero: `docker compose down -v` then `docker compose up -d --build`. The database is
    created again with the password from `.env`. You lose the changes in your data (grades, new
    users), not your code.

??? bug "`id` still says root after the fix"
    You did not rebuild. The user is baked into the image: `docker compose up -d --build`.

??? bug "`git status` shows `.env`"
    Your `.gitignore` has no `.env` line. Add one line with `.env`, save, and check again. If you
    already **pushed** `.env`: those secrets are burned. Make new ones — you know how now.

??? bug "The admin ping says *Operation not permitted*"
    Your Docker is old and does not let a normal user send a ping. Update Docker. The fix is still
    right: do not go back to root for one ping.

---

??? note "Reference fix (open only if you are stuck or at the timer)"
    `.env` (never committed):

    ```
    POSTGRES_PASSWORD=<new random value>
    JWT_SECRET=<new random value>
    SECRET_KEY=<new random value>
    ```

    `docker-compose.yml`:

    ```yaml
    services:
      db:
        image: postgres:15
        environment:
          POSTGRES_DB: notesapp
          POSTGRES_USER: notesapp
          POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
        # volumes, ports, healthcheck: unchanged

      web:
        build: ./web
        environment:
          DB_HOST: db
          DB_NAME: notesapp
          DB_USER: notesapp
          POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
          JWT_SECRET: ${JWT_SECRET}
          SECRET_KEY: ${SECRET_KEY}
        ports:
          - "8080:5000"
        depends_on:
          db:
            condition: service_healthy
        # no volumes: no docker.sock, no /host
    ```

    `web/app.py`:

    ```python
    DB_PASSWORD = os.environ["POSTGRES_PASSWORD"]
    JWT_SECRET = os.environ["JWT_SECRET"]
    SECRET_KEY = os.environ["SECRET_KEY"]
    ```

    `web/Dockerfile` (the end of the file):

    ```dockerfile
    COPY . /app

    RUN useradd --system --no-create-home notesapp \
        && mkdir -p /var/log/notesapp \
        && touch /var/log/notesapp/app.log \
        && chown -R notesapp:notesapp /var/log/notesapp \
        && chmod 0750 /var/log/notesapp \
        && chmod 0640 /var/log/notesapp/app.log

    USER notesapp

    EXPOSE 5000

    CMD ["python", "app.py"]
    ```

    The database lock, once:

    ```bash
    docker compose exec db psql -U notesapp -d notesapp \
      -c "ALTER USER notesapp PASSWORD '<the POSTGRES_PASSWORD value from .env>';"
    ```

    Two ideas: a leaked secret is fixed by **changing** it, not by deleting it. And a program gets
    only the keys it needs — so the day it is broken, the attacker gets almost nothing.
