# Lab — Count the tries (brute force and rate limiting)

**Your job:** open the `admin` account **without knowing the password** — only by guessing, fast.
Then open four teacher accounts with **one** password. Then teach NotesApp to **count the wrong
tries** and to say **"wait"**. About 26 minutes, with your pair.

[![The lab in four steps: attack, count per account, count per address, prove it](assets/01-the-lab.svg)](assets/01-the-lab.svg){ title="Open the picture in full size" }

Nine flaws are closed. The front door is still a password — and today Eve does not break the
door. She **tries keys**, one after another. NotesApp answers every time, as fast as it can.
One flaw: **no rate limiting (#5).**

!!! abstract "What you hand in — two attacks, then the fix"
    1. The `admin` password, found by a script, and the number of tries it needed.
    2. Four accounts opened with one password.
    3. Your fixed login: a counter per account and a counter per address — and a real login
       **still works**.

!!! warning "Only your own app"
    You run these two scripts **only** against your own NotesApp, on your own machine
    (`localhost`). Guessing passwords on a server that is not yours is a crime — even if you find
    nothing.

---

## The two ideas for the hour

**1. Count the wrong tries. Then say: wait.**
A wrong password costs Eve nothing. So she sends thousands. The fix is small: the server
**counts** the wrong tries, and after a few of them it stops checking for one minute.

**2. Slow is not stopped.**
A counter does not make a weak password strong. It makes guessing **slow**. Slow gives you time:
time for a human to see the attack, time for a strong password to stay safe.

---

## Part 1 — Attack: two ways to guess (≈ 6 min)

Go to your NotesApp clone and start the app:

```bash
docker compose up -d
```

**1a. Get the three lab files.** A list of 200 very common passwords, and two small scripts:

```bash
curl -O https://kristenpire.github.io/epita-security-labs/class13/passwords.txt
curl -O https://kristenpire.github.io/epita-security-labs/class13/guess.py
curl -O https://kristenpire.github.io/epita-security-labs/class13/spray.py
```

Open `guess.py` and read it. It is short. It does what you do in the browser: it sends a
username and a password to `/login`. Then it reads **one number** in the answer:

| The server answers | It means |
|---|---|
| `302` | logged in (the server sends you to your home page) |
| `200` | wrong password (the login page again) |
| `429` | *Too Many Requests* — the server refuses to check. **You will build this one.** |

**1b. Many keys, one door.** Try the 200 passwords on `admin`:

!!! question "Predict first — commit with your pair"
    You send 200 wrong passwords, one after another, as fast as the script can. What does NotesApp
    do? **A** — it blocks you after a few tries. **B** — it becomes slower and slower.
    **C** — it answers every one.

```bash
python3 guess.py admin passwords.txt
```

!!! danger "Checkpoint — found, and nobody said stop"
    `FOUND: admin / admin123`, after **147 tries**. On the original NotesApp it takes about
    **1 second**. If your login checks with Argon2 (class 5), it takes about 10 seconds: Argon2
    makes each check slow. It is still found.

    Write down your own numbers: ______ tries, ______ seconds.

**1c. The notebook that nobody reads.** NotesApp writes every login in a file. Look at it:

```bash
docker compose exec web tail -n 3 /var/log/notesapp/app.log
docker compose exec web grep -c "login failure" /var/log/notesapp/app.log
```

!!! danger "Checkpoint — it writes, it does not count"
    At least **146** lines say `login failure username='admin'`, all in the same second. The app
    saw everything. It wrote everything down. It did nothing.

**1d. One key, many doors.** In the class 12 lab, in the backup file, you read this line:
`prof.turing:teach123:teacher`. Eve read it too. She has **one** password. She tries it on
**every** account.

First, make the list of accounts (usernames are not secret: think of a class list):

```bash
docker compose exec -T db psql -U notesapp -d notesapp -Atc "SELECT username FROM users ORDER BY username" > users.txt
```

!!! question "Predict first"
    35 accounts. One password: `teach123`. How many accounts will open?

```bash
python3 spray.py teach123 users.txt
```

!!! danger "Checkpoint — one password, four teachers"
    `FOUND: 4 accounts`: `prof.hopper`, `prof.knuth`, `prof.lovelace`, `prof.turing`. In less
    than one second. And look at each account: it got **one** wrong try, or zero.

[![Two attacks. Brute force: many keys on one door. Password spraying: one key on many doors.](assets/02-two-attacks.svg)](assets/02-two-attacks.svg){ title="Open the picture in full size" }

---

## Part 2 — Count the tries, per account (≈ 8 min)

Open `web/app.py`. You add three small pieces.

**2a. The counter.** Find the line `@app.route("/login", methods=["GET", "POST"])`. Put this
block **just above** it:

```python
# --- Login attempt counter (flaw #5) ---
MAX_TRIES = 5        # wrong tries allowed for one account...
WINDOW = 60          # ...in this many seconds
_tries = {}          # key -> the times of the recent wrong tries


def recent_tries(key):
    """The wrong tries for this key in the last WINDOW seconds."""
    now = time.time()
    _tries[key] = [t for t in _tries.get(key, []) if now - t < WINDOW]
    return _tries[key]


```

It is a small notebook in memory. For each name, it keeps the **time** of each wrong try. Tries
older than 60 seconds are forgotten.

**2b. Look at the counter before you check the password.** In `login()`, find the two lines that
read the form:

```python
        username = request.form.get("username", "")
        password = request.form.get("password", "")
```

Add this **just under** them (same indentation):

```python
        user_key = "user:" + username
        if len(recent_tries(user_key)) >= MAX_TRIES:
            log(f"login blocked username={username!r}")
            error = "Too many attempts. Wait one minute."
            return render_template("login.html", error=error), 429
```

Five wrong tries in the last minute? The server does not look at the password at all. It answers
`429` — *Too Many Requests*.

**2c. Count each wrong try.** Lower in `login()`, find this line:

```python
        log(f"login failure username={username!r}")
```

Add one line **just above** it (same indentation):

```python
        recent_tries(user_key).append(time.time())
```

Rebuild, and attack again:

```bash
docker compose up -d --build
python3 guess.py admin passwords.txt
```

!!! success "Checkpoint — five tries, then the door stops answering"
    Tries 1 to 5: `200`. From try 6: `429`. Last lines: `Answers: {200: 5, 429: 195}` and
    `Not found.` Try 147 was the right password — and the server did not even look at it.

Now the second attack again:

```bash
python3 spray.py teach123 users.txt
```

!!! danger "Checkpoint — the counter is blind"
    `FOUND: 4 accounts`. Again. Each account got **one** wrong try at most. No counter reached 5.
    (You may see one `429`: that is `admin`, still blocked from your last attack.)

---

## Part 3 — Count the tries, per address (≈ 7 min)

The counter per account does not see Eve when she walks from door to door. So you add a second
counter: one for **the address the tries come from** (the IP address).

**3a. A second limit.** In your counter block, add one line under `MAX_TRIES`:

```python
MAX_TRIES_IP = 20    # wrong tries allowed for one address (many people can share one address)
```

**3b. Check both counters.** Replace the two lines `user_key = …` and `if len(…) >= MAX_TRIES:`
(from 2b) with these:

```python
        user_key = "user:" + username
        ip_key = "ip:" + request.remote_addr
        if (len(recent_tries(user_key)) >= MAX_TRIES
                or len(recent_tries(ip_key)) >= MAX_TRIES_IP):
```

**3c. Count on both.** Under your line from 2c, add one more:

```python
        recent_tries(ip_key).append(time.time())
```

!!! question "Why 20, and not 5?"
    A whole school can sit behind **one** address. Thirty students in one room, two of them type
    a wrong password: that is normal. The limit per address must be higher than the limit per
    account.

Rebuild, and spray again:

```bash
docker compose up -d --build
python3 spray.py teach123 users.txt
```

!!! success "Checkpoint — stopped at the twenty-first door"
    Tries 1 to 20: `200`. From try 21: `429`. `FOUND: 0 accounts`. The teachers come after
    position 20 in the list, so Eve did not reach them.

!!! warning "Slow is not stopped"
    Eve can come back in one minute and try the next 20. You did not make `teach123` a good
    password. You made the attack **slow** — and **visible**. In a real school with 5 000
    accounts, 20 tries per minute means hours, not seconds. Time for someone to look.

[![Before: the server answers every try. After: a counter per account (5) and a counter per address (20); then the answer is 429, wait one minute.](assets/03-the-counter.svg)](assets/03-the-counter.svg){ title="Open the picture in full size" }

---

## Part 4 — Prove it, and see the price (≈ 5 min)

**4a. Empty the counters.** They live in the memory of the app. A restart forgets them:

```bash
docker compose restart web
```

**4b. A real login still works.** In your browser, log in as `alice` / `alicepw`. Or:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -d "username=alice&password=alicepw" http://localhost:8080/login
```

!!! success "Checkpoint — the door still opens for the right key"
    `302`. A fix that blocks real users is not a fix.

**4c. Now the price.** Eve does not know alice's password. She sends wrong ones anyway:

```bash
python3 guess.py alice passwords.txt
```

Then **alice** comes, with the **right** password:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -d "username=alice&password=alicepw" http://localhost:8080/login
```

!!! question "Predict first"
    The right password, from the real alice. What does the server answer?

!!! danger "Checkpoint — Eve locked alice out"
    `429`. The counter does not know who is typing. Eve cannot get in — but with five wrong tries
    per minute, she can keep alice **out**. Every lock you add, Eve can try to use. That is why
    the wait is **one minute**, and not forever.

Bob is not touched:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -d "username=bob&password=bobpw" http://localhost:8080/login
```

`302`. Last, read what the app wrote this time:

```bash
docker compose exec web grep "login blocked" /var/log/notesapp/app.log | tail -n 3
```

Wait one minute and send alice's right password again: `302`. The lock opens by itself.

---

## What you hand in

```
RATE LIMIT — NotesApp flaw #5 closed
  Attack 1:  admin password found after ____ tries, in ____ seconds
  Attack 2:  ____ accounts opened with the one password "teach123"
  Fix 1:     counter per account   -> guess.py answers: 200 x ____ , 429 x ____
  Fix 2:     counter per address   -> spray.py: FOUND ____ accounts
  Proof:     real alice login                 -> ____ (expect: 302)
             alice, right password, blocked   -> ____ (expect: 429)
  The price: one sentence — what can Eve still do to alice?
```

Commit your fixed `web/app.py`. The three lab files (`passwords.txt`, `guess.py`, `spray.py`) and
`users.txt` do not need to be in your repository.

---

## Finished early? (optional)

??? tip "Make the lock harder to use against alice"
    Today `user_key` is the account name only. So Eve, from her own address, can lock alice
    everywhere. Try this key instead: `"user:" + username + "@" + request.remote_addr`. Now Eve
    locks alice **only for tries that come from Eve's address**. Test it: can you still lock alice
    from your machine? What does Eve win back, if she has 1 000 addresses?

??? tip "Use a library: Flask-Limiter"
    In a real project you do not write your own counter. `Flask-Limiter` does it in one line above
    the route: `@limiter.limit("5 per minute")`. It counts per address. Read its documentation,
    add it to `web/requirements.txt`, and compare: what does it count that yours does not? What
    does yours count that it does not?

??? tip "Make the wait grow"
    One minute, then two, then four, then eight. Each new block doubles the wait. This is called
    *exponential backoff*. Eve's 200 passwords now take days. How long does alice wait, after
    one bad morning?

---

## Cleanup

```bash
docker compose down     # your data is kept in a volume
```

## Troubleshooting

??? bug "`python3: command not found`"
    On Windows, try `python guess.py admin passwords.txt` or `py guess.py admin passwords.txt`.

??? bug "`ConnectionRefusedError` when I run a script"
    The app is not running, or not on port 8080. Run `docker compose up -d` and open
    <http://localhost:8080> in your browser. If you use another port, tell the scripts:
    `NOTESAPP_PORT=8090 python3 guess.py admin passwords.txt`.

??? bug "The script says `Not found` in Part 1"
    Did you change the admin password in an earlier lab? Then attack an account you did not
    change, or add your password somewhere in `passwords.txt`. The lesson is the same.

??? bug "Every try answers `400`"
    Your class 11 CSRF check also covers `/login`. The lab's check skips it
    (`request.endpoint != "login"`). Add that condition, or attack through the browser by hand to
    see the idea, then go to Part 2.

??? bug "Every try answers `500`"
    Read `docker compose logs web`. If you see `password authentication failed`, your `.env` and
    your database do not agree: see the class 12 lab, step 2e.

??? bug "After my fix, the attack still finds the password"
    You edited the file and did not rebuild. Run `docker compose up -d --build`.

??? bug "`NameError: name 'user_key' is not defined`"
    Your block from 2b is not just under the two `request.form.get` lines, or it has the wrong
    indentation. It must be inside `if request.method == "POST":`.

??? bug "Everything answers `429`, even my first try"
    You are still blocked from your last attack. Wait one minute, or run
    `docker compose restart web`.

---

??? note "Reference fix (open only if you are stuck or at the timer)"
    `web/app.py`, just above `@app.route("/login", methods=["GET", "POST"])`:

    ```python
    # --- Login attempt counter (flaw #5) ---
    MAX_TRIES = 5        # wrong tries allowed for one account...
    MAX_TRIES_IP = 20    # wrong tries allowed for one address (many people can share one address)
    WINDOW = 60          # ...in this many seconds
    _tries = {}          # key -> the times of the recent wrong tries


    def recent_tries(key):
        """The wrong tries for this key in the last WINDOW seconds."""
        now = time.time()
        _tries[key] = [t for t in _tries.get(key, []) if now - t < WINDOW]
        return _tries[key]
    ```

    In `login()`, just under the two `request.form.get(...)` lines:

    ```python
            user_key = "user:" + username
            ip_key = "ip:" + request.remote_addr
            if (len(recent_tries(user_key)) >= MAX_TRIES
                    or len(recent_tries(ip_key)) >= MAX_TRIES_IP):
                log(f"login blocked username={username!r}")
                error = "Too many attempts. Wait one minute."
                return render_template("login.html", error=error), 429
    ```

    In `login()`, just above `log(f"login failure username={username!r}")`:

    ```python
            recent_tries(user_key).append(time.time())
            recent_tries(ip_key).append(time.time())
    ```

    Two ideas: a wrong password must **cost time**, so the server counts and says "wait". And a
    counter makes guessing slow, not impossible — strong passwords and a second factor (class 6)
    do the rest.
