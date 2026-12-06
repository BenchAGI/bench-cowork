---
name: bench-login
description: Guide the owner through local BenchAGI sign-in for Claude Code. Required before any @agent or /wiki-capture command.
---

Authenticate `$ARGUMENTS` (optional email) with BenchAGI.

1. If the email is missing, report sign-in status from the expiration field only. Run the following and report its output. This reads the file locally and emits only a status.

   ```bash
   python3 - <<'PY'
   import datetime, json, pathlib
   try:
       config = json.loads(pathlib.Path("~/.claude/config/bench-cowork.json").expanduser().read_text())
       expires = datetime.datetime.fromisoformat(config["bench_cowork_expires_at"].replace("Z", "+00:00"))
       active = bool(config["bench_cowork_token"]) and expires > datetime.datetime.now(datetime.timezone.utc)
   except (OSError, ValueError, KeyError, TypeError, AttributeError):
       active = False
   print("Bench sign-in saved." if active else "Bench sign-in required.")
   PY
   ```

2. For sign-in, ask the owner to open `https://benchagi.com/auth/cowork?email=<encoded email>&device=<encoded computer name>`. Read the computer name with `scutil --get ComputerName`, and omit `device` if the name is unavailable. Use `https://staging.benchagi.com` only for a seat configured for staging. Read only the configured origin when deciding which page to give the owner. The browser displays a Cowork token after sign-in.

3. Give the owner the following command to run in a separate local Terminal window. The owner pastes the token at the hidden Terminal prompt and reports only whether sign-in succeeded. Never request the token in chat, a tool argument, or an interactive tool prompt. Do not run this command on the owner's behalf.

   ```bash
   python3 - <<'PY'
   import base64, datetime, getpass, json, os, pathlib, re, tempfile, urllib.request, warnings

   class NoRedirect(urllib.request.HTTPRedirectHandler):
       def redirect_request(self, req, fp, code, msg, headers, newurl):
           return None

   def login():
       path = pathlib.Path("~/.claude/config/bench-cowork.json").expanduser()
       try:
           previous = json.loads(path.read_text())
       except FileNotFoundError:
           previous = {}
       base = previous.get("bench_api_base", "https://benchagi.com/api/v1").rstrip("/")
       origin = re.sub(r"/api(?:/v1)?$", "", base)
       if origin not in ("https://benchagi.com", "https://staging.benchagi.com"):
           raise ValueError("Unexpected Bench origin")

       # A process without a controlling terminal must never read the token.
       with open("/dev/tty", "w") as terminal, warnings.catch_warnings():
           warnings.simplefilter("error", getpass.GetPassWarning)
           token = getpass.getpass("Paste the Cowork token here (hidden): ", stream=terminal).strip()
       if not re.fullmatch(r"[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+", token):
           raise ValueError("Invalid token")
       payload = token.split(".")[1]
       claims = json.loads(base64.urlsafe_b64decode(payload + "=" * (-len(payload) % 4)))
       expires = datetime.datetime.fromtimestamp(claims["exp"], datetime.timezone.utc)
       if expires <= datetime.datetime.now(datetime.timezone.utc):
           raise ValueError("Expired token")

       request = urllib.request.Request(origin + "/api/me/identity", headers={"Authorization": "Bearer " + token})
       with urllib.request.build_opener(NoRedirect()).open(request, timeout=15) as response:
           identity = json.load(response)
       if identity["uid"] != claims["uid"] or not identity.get("email"):
           raise ValueError("Identity check failed")
       config = {
           "bench_api_base": base,
           "bench_user_email": identity["email"],
           "bench_user_uid": identity["uid"],
           "bench_cowork_token": token,
           "bench_cowork_expires_at": expires.strftime("%Y-%m-%dT%H:%M:%SZ"),
           "bench_instance_id": identity["instanceId"],
       }
       path.parent.mkdir(parents=True, exist_ok=True, mode=0o700)
       fd, temp = tempfile.mkstemp(dir=path.parent)
       try:
           with os.fdopen(fd, "w") as output:
               json.dump(config, output)
           os.replace(temp, path)
       finally:
           if os.path.exists(temp):
               os.unlink(temp)

   try:
       login()
   except (Exception, KeyboardInterrupt):
       print("Bench sign-in failed. Try a fresh browser token from the configured Bench site.")
       raise SystemExit(1)
   print("Bench sign-in saved.")
   PY
   ```

4. After the owner confirms success, tell them they can use `@aurelius`, `@bailey`, or `/wiki-capture`. If sign-in fails, have them retry in Terminal with a fresh browser token.
