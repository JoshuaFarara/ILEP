# Running Code Submission: Testing Runbook

How to start the Code Submission service, run a class activity from ILEP, see what students submitted, and shut everything down. Follow the sections in order.

**Synthetic data only.** Take attendance with the fake roster (`44444-Fake 2026-FAKE1001A.csv`) and join with its Eagle IDs. Real rosters stay out of tests until the questions in [policy-compliance.md](policy-compliance.md) are answered.

## 1. How the pieces fit

| Piece | What it is | Where it runs |
|---|---|---|
| **Database** | PostgreSQL in Docker: courses, assignments, student code | `127.0.0.1:5432` |
| **Service** | Spring Boot jar: instructor API, student API, and the student editor web page | `http://localhost:8080` |
| **Sandbox** | One throwaway Docker container per **Run** click (image `ilep-java-runner:25`) | Started by the service |
| **ILEP** | The JavaFX app: takes attendance, syncs the roster, creates and closes assignments | Your desktop (Eclipse) |
| **Student editor** | The browser page students join | Served by the service on port 8080 |

**Order matters:** Docker → database → service → ILEP. ILEP talks to the service, and the service needs the database and Docker.

## 2. One-time setup

### Requirements
- Docker Desktop (Linux containers), JDK 25, Node.js 22+
- JavaFX 25 SDK for ILEP in Eclipse (already set in `.classpath`)

### Use a local clone for the service
Build the service from **`C:\git\ILEP`**, not `H:\git\ILEP`. H: is a network share (`\\gus33\HmDir`), and Gradle can't compile there: files can be cloud placeholders, and the test code fails to compile on the network path. ILEP itself still runs from `H:\git\ILEP` in Eclipse.

```powershell
git clone https://github.com/JoshuaFarara/ILEP.git C:\git\ILEP
```

Keep it current with `git pull` in `C:\git\ILEP` before building.

### Keys
The service needs two secrets. They live in **`%USERPROFILE%\.ilep-code-submission\`**, outside the repository:

| File | Purpose | If you lose it |
|---|---|---|
| `instructor-api-key.txt` | Password ILEP uses to call the instructor API | Generate a new one and paste it into ILEP's Settings |
| `course-secret-encryption-key.txt` | Encrypts each course's secret in the database | Existing join codes stop working until ILEP re-syncs the roster (creating a new assignment does this) |

Never commit these files, paste them into chats, or put them in screenshots.

To create new keys (only if the folder is empty):

```powershell
$keyFolder = Join-Path $env:USERPROFILE '.ilep-code-submission'
New-Item -ItemType Directory -Force $keyFolder | Out-Null
$random = [Security.Cryptography.RandomNumberGenerator]
Set-Content "$keyFolder\instructor-api-key.txt" (-join ($random::GetBytes(24) | ForEach-Object { '{0:x2}' -f $_ }))
Set-Content "$keyFolder\course-secret-encryption-key.txt" ([Convert]::ToBase64String($random::GetBytes(32)))
```

### Build the sandbox image
Repeat this only when `runner-image/` changes.

```powershell
cd C:\git\ILEP\code-submission-service
docker build -t ilep-java-runner:25 runner-image
```

### Build the service jar
Repeat this after any backend or frontend change. It builds the student editor with npm and bundles it into the jar.

```powershell
cd C:\git\ILEP\code-submission-service\backend
./gradlew bootJar
```

The result is `build\libs\code-submission-service-0.1.0.jar`.

### Point ILEP at the service
In ILEP: Class Session → take attendance → Activities → **Code Submission** → **Settings**.
- **Service address:** `http://localhost:8080`
- **Instructor API key:** the contents of `instructor-api-key.txt`

ILEP saves these in `src\appData\code-submission-settings.properties`, which git ignores.

## 3. Start a test session

### Step 1: Docker Desktop
Start Docker Desktop and wait until it reports that the engine is running. Check from PowerShell:

```powershell
docker version --format '{{.Server.Version}}'
```

### Step 2: Database

```powershell
cd C:\git\ILEP\code-submission-service
docker compose up -d
```

### Step 3: Service
Run this in **your own PowerShell window** and leave it open. A server started by Claude Code can be stopped when memory runs low.

```powershell
cd C:\git\ILEP\code-submission-service\backend
$keyFolder = Join-Path $env:USERPROFILE '.ilep-code-submission'
$env:INSTRUCTOR_API_KEY = (Get-Content "$keyFolder\instructor-api-key.txt").Trim()
$env:COURSE_SECRET_ENCRYPTION_KEY = (Get-Content "$keyFolder\course-secret-encryption-key.txt").Trim()
java -jar build\libs\code-submission-service-0.1.0.jar
```

Ready when the window shows `Started CodeSubmissionApplication`. Check it from a browser: `http://localhost:8080/` should show the **ILEP Code Submission** page.

### Step 4: ILEP
Launch ILEP from Eclipse, from the repository root (`H:\git\ILEP`), so the stylesheet loads.

## 4. Run the activity in ILEP

### Instructor
1. **Take attendance** with the fake roster. Code Submission uses the rosters selected for the class session.
2. **Activities → Code Submission.**
3. Fill in the new-assignment form: title, instructions (include example input and output), starter code, AI rule and note, and an optional due date.
4. Click **Sync roster & create assignment.** ILEP sends random pseudonyms and a one-way hash of each Eagle ID. Names, emails, Eagle IDs and CRNs never leave the computer.
5. Share the **join code** and **link** (Copy code / Copy link).
6. Watch the status table. It refreshes every 10 seconds: Not started → Working → Submitted, with last-saved time and run count.
7. When time is up, click **Close assignment** → OK. Students can no longer edit, run or submit. The final statuses stay on screen. Click **New assignment** for the next one.

**If Close fails** (service stopped, database reset), ILEP shows **Couldn't close "<title>"** with the reason:
- **Keep it** (default): leaves it open and resumes refreshing. Start the service and try Close again.
- **Remove from ILEP**: forgets the assignment on this computer so you can create a new one. It does not close it on the service.

### Student (test in a browser)
1. Open the join link, for example `http://localhost:8080/?joinCode=ABCD-1234`.
2. Enter the join code and an Eagle ID **from the roster used for attendance** (spaces and hyphens are ignored).
3. Read and acknowledge the notice.
4. Write code. It autosaves.
5. Type input in the input box and click **Run**. The program runs in the sandbox: no network, 10-second program time limit, 256 MB memory.
6. Click **Submit** and confirm. Submitting locks the editor; there is one submission per student.

A student session lasts about 3 hours before the student has to join again.

## 5. See what students submitted
ILEP's status table shows status and run counts, but not the code yet. Read the submitted code from the database:

```powershell
docker exec code-submission-service-database-1 psql -U code_submission -d code_submission -c "select a.join_code, a.title, e.student_reference, s.submitted_at, s.current_code from student_work_sessions s join assignments a using (assignment_id) join enrollments e using (enrollment_id) where s.submitted_at is not null order by s.submitted_at desc;"
```

`student_reference` is a pseudonym. ILEP matches it to a name on this computer; the database never has names. Remove `where s.submitted_at is not null` to also see work that was saved but not submitted.

## 6. Shut down safely
Shut down in the **reverse of the start order**: ILEP → service → database → Docker. Each piece depends on the one after it, so stopping them out of order leaves something waiting on a piece that's gone.

### Step 1: Finish the assignment in ILEP (service still running)
1. Make sure students have submitted. The status table shows Submitted for each student.
2. Click **Close assignment** → OK and wait for the final statuses to appear. This needs the service, so do it before Step 3.
3. Optional: read the submitted code now (section 5).

**Continuing tomorrow?** Skip Close. Quitting ILEP and the service with the assignment open is fine: ILEP remembers it, and it reappears when you start everything again in order with the **same keys**.

### Step 2: Quit ILEP
Close the ILEP window normally. Its 10-second refresh stops with it, so nothing keeps calling the service.

### Step 3: Stop the service
Click its PowerShell window and press **Ctrl+C**. Wait for the prompt to return before going on. Prefer Ctrl+C to closing the window with the X, so the service can finish its shutdown.

Check that nothing is left behind. Both commands should print nothing:

```powershell
Get-NetTCPConnection -LocalPort 8080 -State Listen -ErrorAction SilentlyContinue
docker ps --filter "name=code-run-" --format "{{.Names}}"
```

If a `code-run-` sandbox container is still listed, remove it with `docker rm -f <name>`.

### Step 4: Stop the database

```powershell
cd C:\git\ILEP\code-submission-service
docker compose stop
```

`stop` keeps the container and its data. `docker compose down` also keeps the data (it stays in a Docker volume) but removes the container. **`docker compose down -v` deletes all courses and submissions**: use it only to reset test data on purpose, and afterwards use **Remove from ILEP** for any assignment ILEP still remembers.

### Step 5: Quit Docker Desktop
Only after Steps 3 and 4. Quitting Docker first cuts off both the database and the sandbox under a running service.

### What goes wrong out of order

| If you… | Result | Recovery |
|---|---|---|
| Stop the service before closing the assignment | Close fails; ILEP shows **Couldn't close** | Start the service, then Close again (or **Remove from ILEP**) |
| Stop the database or Docker while the service runs | Joins, saves, runs and status refresh fail with errors | Start Docker and the database, then restart the service |
| Restart the service with different keys | Existing join codes stop accepting students | Restart with the saved keys, or create a new assignment to re-sync |
| Stop the service while students are working | Their autosave and Run fail until it's back; ILEP shows "Can't reach…" | Start the service; students may need to join again |
| Reset the database (`down -v`) while ILEP remembers an assignment | ILEP can't close or refresh it | **Remove from ILEP**, then create a new assignment |

## 7. After changing code

| Changed | Do this |
|---|---|
| Backend (`backend/src`) | `./gradlew test` in `backend` (all 42 tests; add `-PexcludeDockerTests` to skip the sandbox tests), then `./gradlew bootJar` and restart the service |
| Student editor (`frontend/`) | `./gradlew bootJar` and restart the service. For live reload while editing, use `npm install` then `npm run dev` in `frontend` and open `http://localhost:5173`, but stop it (Ctrl+C) before running `bootJar` |
| Sandbox image (`runner-image/`) | `docker build -t ilep-java-runner:25 runner-image` |
| ILEP (`src/`) | Rebuild in Eclipse. Tests are `main` classes in `src/tests/` that print PASS/FAIL |

## 8. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Join link shows `{"error":"not_found","message":"Not found."}` | Service started with `./gradlew bootRun`, which has no editor | Run the jar (section 3, step 3) |
| ILEP: "Can't reach the Code Submission service" | Service not running, or wrong address in Settings | Start the service; Settings address is `http://localhost:8080` |
| Close assignment does nothing / dialog **Couldn't close** | Service not running | Start the service and close again, or **Remove from ILEP** |
| Student can't join with an Eagle ID | ID isn't on the roster used for attendance, or the roster changed since the assignment was created | Use an ID from that roster; create a new assignment to re-sync |
| Old join codes stop working after a restart | The service started with a different encryption key | Always load keys from `%USERPROFILE%\.ilep-code-submission`; create a new assignment to re-sync |
| Run says the sandbox is unavailable | Docker Desktop stopped, or the runner image is missing | Start Docker; build the runner image |
| `exec /usr/local/bin/run-submission.sh: no such file or directory` | Script checked out with Windows (CRLF) line endings | `.gitattributes` prevents this; if it happens, re-checkout the script and rebuild the image |
| `bootJar` fails with `EPERM ... node_modules` | `npm run dev` is still running and locks files | Stop it (Ctrl+C), then rebuild |
| Gradle: `Cannot snapshot ... not a regular file` | Building on the H: network drive | Build from `C:\git\ILEP` |
| Port 8080 already in use | An older service is still running | Close its window, or find it with `Get-NetTCPConnection -LocalPort 8080 -State Listen` |

## Quick reference: start order

```
Docker Desktop  →  docker compose up -d  →  java -jar (own window)  →  ILEP
take attendance (fake roster)  →  Code Submission  →  create  →  share link
students join, run, submit  →  close in ILEP  →  read submissions

Shut down (reverse order):
quit ILEP  →  Ctrl+C service  →  docker compose stop  →  quit Docker Desktop
```
