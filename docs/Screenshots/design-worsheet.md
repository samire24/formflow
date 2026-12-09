# Phase 0 Design Worksheet: FormFlow

## 1. What the brief is asking for
FormFlow is a small SaaS product with an investor demo in two weeks. The founder
wants to keep shipping new features every day until the demo. He was recently
burned by a contractor who "deployed" by SSH-ing into the server and copying files
over by hand. Nothing was recorded, nothing could be repeated, and nobody could say
which version of the code was actually live.

What he wants now is a deployment process he can trust. In practice that means
four things:

1. Ship Safely and Often: The team should be able to push changes to production
   many times, right up to demo day. Deploying should be routine and low-stress,
   not a risky manual job.

2. At any moment, anyone on the team (not just the
   person who deployed) should be able to say exactly which version is running in
   production, and be certain of it. Guessing or "I think it's the latest" isn't
   good enough.

3. Should be able to undo when something breaks:  If a deploy breaks something, especially
   the day before the demo, there has to be a fast, dependable way to go back to the
   last version that was known to work. 

4. The founder doesn't want to pay for a full second copy of
   production that is a staging environment right now.

The deploy process has to be automated, repeatable and traceable. Every release
needs a clear identity, and going back to a previous release should be as easy as
going forward.

## 2.1 Tier boundaries
FormFlow runs as three containers on one Azure virtual machine (VM). I picture it as a buka. The serving counter is the only part a customer ever sees. The kitchen is behind the counter and cooks whatever the counter asks for. The storeroom is behind the kitchen, and only the cooks go in there. A customer never walks into the kitchen, and nobody goes from the counter straight to the storeroom. My three containers follow the same layout.

```
              Internet (users, the founder, investors)
                              |
                port 80 (the only open door)
                              |
        +---------------------v---------------------+
        |  frontend  (the serving counter)          |
        |  nginx:1.27-alpine                        |
        |  serves index.html and version.txt,       |
        |  passes /api/ on to backend:5000          |
        +---------------------+---------------------+
                              |   frontend_net
        +---------------------v---------------------+
        |  backend  (the kitchen)                   |
        |  Python 3.12, Flask under Gunicorn        |
        |  port 5000, not published                 |
        +---------------------+---------------------+
                              |   backend_net (internal: no internet)
        +---------------------v---------------------+
        |  db  (the storeroom)                      |
        |  postgres:16-alpine                       |
        |  port 5432, not published                 |
        |  data kept in the db_data volume          |
        +-------------------------------------------+
        | Container | What is inside | Who can reach it | Why it is separate |
|---|---|---|---|
| frontend | Nginx 1.27, the FormFlow page (`index.html`), a `version.txt` file holding the image tag, and a rule that forwards every `/api/` request to `backend:5000`. | Anyone on the internet, but only through port 80. | It is the only part that has to face the public. It holds no data and no secrets, so the part people can reach is also the part with the least to lose. |
| backend | The Flask API in `app.py`, run by Gunicorn with two workers as a non-root user called `appuser`. It has the routes `/api/health`, `/api/version` and `/api/submissions`. | Only the frontend, over `frontend_net`. It has no published port, so nothing outside the VM can call it directly. | The backend holds the business rules and is the only container that knows the database password. Keeping it inside means every request has to come through the counter first. |
| db | PostgreSQL 16 and the `submissions` table, stored in the named volume `db_data`. | Only the backend, over `backend_net`. | The data is the most valuable part of the system, so only the code that needs it can reach it. Because the data lives in a volume, I can replace the frontend and backend during a deploy or a rollback without touching it. |

**The two networks.** `docker-compose.prod.yml` creates two networks. `frontend_net` connects the frontend and the backend. `backend_net` connects the backend and the database. The backend is the only container on both, so it is the only bridge between the counter and the storeroom. The frontend and the database share no network, so the frontend cannot reach the database even by name. I also marked `backend_net` as `internal: true`. This means Docker gives that network no route to the internet, so the database cannot be reached from outside and cannot send anything out either.

**The one open door.** In `docker-compose.prod.yml`, only the frontend has a `ports` entry, `"${HTTP_PORT:-80}:80"`. On the VM, `HTTP_PORT` is not changed, so it is port 80. The backend and the database have no `ports` entry at all, so Docker never opens them to the outside. The VM also accepts SSH on port 22, but that is a staff entrance used for deploys, not a door into the app, and it only accepts my deploy key.

**How I proved it (Phase 2).** From my own computer, I opened the VM's address on port 80 and the FormFlow page loaded. I then tried to connect to the VM on port 5000 and on port 5432, and both connections failed. On the VM, `docker ps` showed a published port (`0.0.0.0:80->80/tcp`) only for the frontend. Together these results show that the backend and the database have no public door.


## 2.2 Versioning and tagging strategy
**The tag format.** Every image I build is tagged like this:

`YOUR_DOCKER_ID/formflow-backend:sha-a1b2c3d`

The part after `sha-` is the first seven characters of the Git commit that the image was built from. The pipeline works it out with `TAG="sha-${GITHUB_SHA::7}"`. The frontend image gets the same tag (`YOUR_DOCKER_ID/formflow-frontend:sha-a1b2c3d`), so one tag always means one matching pair of images from one commit. I made these tags by hand in steps 1.11 to 1.13 to learn the format, and the pipeline now makes them for me.

**The rules behind the tags.**

1. One commit makes one tag. The tag comes straight from the commit hash, so two different commits can never share a tag.
2. A tag is never pushed twice. Before pushing, `push-images.sh` asks Docker Hub whether the image already exists (`docker manifest inspect`). If it does, the script does not push it again. Because old tags are never overwritten, any old tag is still safe to roll back to.
3. I never use `latest`. The `latest` tag moves every time something is pushed, so it cannot tell me what is actually running. That is the problem the founder had with the previous contractor. `push-images.sh`, the deploy job and `deploy.sh` each refuse any tag that does not match `sha-` plus seven hexadecimal characters. For the same reason, the database image is pinned to `postgres:16-alpine` and the frontend base image to `nginx:1.27-alpine`.

**How I know which tag is live.** There are four places I can check, and all four should show the same tag.

1. **The page footer.** The tag is passed into the frontend image as the build argument `APP_VERSION`. The Dockerfile writes it into `version.txt`, and the footer reads it from there. Anyone on the team can see it in a browser without logging in to anything.
2. **The `/api/version` address.** The backend receives the same tag as `APP_VERSION` when it is built and returns it as `{"version": "sha-a1b2c3d"}`. This tells me which backend is running, separately from the frontend. If the footer and `/api/version` disagree, the two tiers are out of step.
3. **`docker ps` on the VM.** The IMAGE column shows the full image name and tag of each running container. This is what Docker is actually running, so it is the most direct check.
4. **The deploy history log on the VM.** `/opt/formflow/deploy-history.log` gets one line for every deploy and rollback, for example:
   `2026-12-08T10:00:00Z DEPLOY sha-a1b2c3d OK by=azureuser run=123456789`
   Each line shows the time in UTC, the action, the tag, the result, the user and the GitHub run number. The log tells me what was live before as well as what is live now, which I need for a rollback.

**How a release flows.** Everything happens in the GitHub Actions workflow, which runs when I push to `main`. Only one release can run at a time, because the workflow uses a `concurrency` group.

*Job 1: build, test and push*

1. The pipeline checks that all seven secrets exist. It prints their names only, never their values.
2. It works out the tag and checks that the Docker Hub username has the right shape.
3. It builds both images and starts a throwaway copy of the whole app on the GitHub runner, using a random database password made just for that run.
4. It runs smoke tests against the throwaway copy, including a check that it reports the new tag.
5. It deletes the throwaway copy and its data.
6. Only if every test passed, it pushes both images to Docker Hub with `push-images.sh`, then checks that both are really there.

*Job 2: deploy*

1. The pipeline checks the tag's shape again.
2. It opens an SSH connection to the VM. It checks the VM's host fingerprint first, so it will not connect to the wrong machine.
3. It copies `docker-compose.prod.yml` and the deploy scripts to `/opt/formflow/` on the VM. It never copies the `.env` file.
4. It checks that the database password in GitHub matches the one in the VM's `.env` file.
5. It runs `deploy.sh` with the new tag. The script:
   - pulls both images first. If the pull fails, it stops and nothing changes.
   - saves the current tag in `previous_tag`.
   - writes the new tag into `.env` and starts the containers.
   - waits up to 60 seconds for `/api/health` to answer and for `/api/version` to return the new tag.
   - writes the result to the deploy history log.
6. It checks the public address from outside the VM, to prove that real users can see the new version.
7. It shows the last eight lines of the deploy history log in the run summary.

**Rollback.** Every old image is still on Docker Hub under its own tag, so a rollback only switches back to an earlier tag. Nothing has to be rebuilt. There are three ways it can happen.

1. **Automatic, on the VM.** If the new version is not healthy within 60 seconds, `deploy.sh` writes `FAILED` in the log and redeploys the tag saved in `previous_tag`. That redeploy is logged as `ROLLBACK`.
2. **Automatic, from the pipeline.** If the VM reports success but the public check from outside fails, the workflow runs `rollback.sh` on the VM.
3. **By hand.** If something is wrong that the health checks did not catch, I roll back myself with these steps:
   1. Connect to the VM over SSH and go to `/opt/formflow`.
   2. Run `tail deploy-history.log` and find the last `DEPLOY ... OK` line before the broken release. That tag is my last known-good version.
   3. Run `./rollback.sh sha-xxxxxxx` with that tag.
   4. Wait for the script to pull the old images, put the old tag back in `.env`, restart the containers, run the health check and write a `ROLLBACK` line to the log.
   5. Check all four places (the footer, `/api/version`, `docker ps` and the log) and confirm that they all show the old tag.
   6. Fix the problem in a new commit, which gets a new tag. I never push the old tag again.

A rollback replaces the frontend and backend containers only. The `db_data` volume stays as it is. This is safe because the backend only creates its table with `CREATE TABLE IF NOT EXISTS`, so older code can still read the data. To keep it safe, I will only make additive database changes until after the demo.


## 2.3 Secrets handling plan
The pipeline uses seven GitHub Actions secrets. The Docker Hub username is not really secret, but I store it as one so that it is not written into any file.

| Secret (GitHub name) | What uses it | On my computer | In GitHub | On the VM |
|---|---|---|---|---|
| Database password (`DB_PASSWORD`) | Postgres sets it on first start, and the backend uses it to connect. The pipeline uses the GitHub copy to check that the VM's copy matches. | In my local `.env` file, which is listed in `.gitignore`. | Repository secret `DB_PASSWORD`. | In `/opt/formflow/.env`, readable only by my user (`chmod 600`). |
| Docker Hub username (`DOCKERHUB_USERNAME`) | Job 1 uses it to log in and to name the images. The VM uses it to know which images to pull. | In my local `.env` as `DOCKERHUB_USER`. | Repository secret `DOCKERHUB_USERNAME`. | In `/opt/formflow/.env` as `DOCKERHUB_USER`. |
| Docker Hub access token (`DOCKERHUB_TOKEN`) | Job 1 uses it to push images to Docker Hub. | Held by Docker's credential store after `docker login`. It is not in any project file. | Repository secret `DOCKERHUB_TOKEN`. | Not stored. The images are public, so the VM pulls them without logging in. |
| VM address (`VM_HOST`) | Job 2 uses it to connect to the VM and to check the public address. | I only use it when I SSH in by hand. It is not in any project file. | Repository secret `VM_HOST`. | Not needed. |
| VM login name (`VM_USER`) | Job 2 uses it to log in to the VM. | I only use it when I SSH in by hand. | Repository secret `VM_USER`. | It is the user account that owns `/opt/formflow`. |
| Deploy key (`VM_SSH_PRIVATE_KEY`) | Job 2 uses the private half to log in to the VM. | The private key file in `~/.ssh/`, outside the project folder. | Repository secret `VM_SSH_PRIVATE_KEY`. | Only the public half, in `~/.ssh/authorized_keys`. |
| Host fingerprint (`VM_HOST_FINGERPRINT`) | Job 2 uses it to confirm that it is talking to my real VM and not an impostor. | In `~/.ssh/known_hosts`, added when I first connected. | Repository secret `VM_HOST_FINGERPRINT`. | It comes from the VM's own host key, which the VM created itself. |

No secret is written in any Dockerfile, in either compose file, in any script or in any committed file. The compose file only refers to values by name, for example `${DB_PASSWORD:?DB_PASSWORD is not set in .env}`, and stops with a clear error if a value is missing. The real values come from a `.env` file that Git ignores. The only committed file of this kind is `.env.example`, which lists the names without real values.

The pipeline adds three more protections:

- The deploy job never copies the `.env` file to the VM.
- The database password is sent to the VM through standard input, so it does not appear on the command line.
- The test run in Job 1 uses a random password that exists only for that run and is hidden in the logs with `::add-mask::`.


## Notes where the build differs from this worksheet

- The backend is Python (Flask under Gunicorn) on port 5000, so the internal API port is 5000.
- `backend_net` is marked `internal: true`, so the database has no internet route at all, not just no published port.
- The public port is written as `${HTTP_PORT:-80}`, so it is 80 on the VM, while the CI test copy uses 8080 to avoid clashing with anything on the runner.
- Job 1 tests a throwaway copy of the whole app before pushing, so a broken build never reaches Docker Hub.
- `DB_PASSWORD` and `DOCKERHUB_USERNAME` are also GitHub secrets (seven in total), so the pipeline can check that the VM's `.env` matches.
- Rollback is automatic in two places (inside `deploy.sh` and after the public check), as well as by hand.
- Nginx finds the backend through Docker's DNS (`resolver 127.0.0.11 valid=10s`), so it keeps working after the backend container is replaced.