# FormFlow

FormFlow is a small web application for collecting form submissions. A visitor fills in a name, an email address and a message, and the application stores the entry in a PostgreSQL database. The page also lists the 20 most recent submissions and shows, in its footer, the exact version that is running.

The project is built around one goal: a team can ship changes to production many times a day and still know, with certainty, which version is live and how to return to the last good one. Every release is an immutable, versioned Docker image, every deploy is automated and logged, and rollback takes one command.

Contents
Architecture
Repository layout
Configuration and secrets
Running locally
Deploying to Azure
Versioning and tagging
The CI/CD pipeline
Rollback
Challenges and solutions
Clean up and cost
Screenshots
1. Architecture

FormFlow architecture: three tiers, two networks, one public port

FormFlow runs as three containers on one Azure virtual machine (VM). Each tier has one job and can only be reached by the tier directly in front of it.

Tier	Container	Image	What it does	Who can reach it
1. Frontend (public)	frontend	nginx:1.27-alpine base	Serves index.html and version.txt, and forwards every /api/ request to backend:5000.	Anyone on the internet, through port 80 only.
2. Backend (hidden)	backend	python:3.12-slim base	Runs the Flask API under Gunicorn as the non-root user appuser.	Only the frontend, over frontend_net.
3. Database (hidden)	db	postgres:16-alpine	Stores the submissions table in the named volume db_data.	Only the backend, over backend_net.

Why the tiers are separate. The frontend is the only part that faces the public, and it holds no data and no secrets. The backend holds the business rules and is the only container that knows the database password. The database holds the data, which is the most valuable part of the system, so only the code that needs it can reach it. Because the data lives in a volume, the frontend and backend containers can be replaced during a deploy or a rollback without touching it.

Networks. The compose file creates two networks:

frontend_net connects the frontend and the backend.
backend_net connects the backend and the database. It is marked internal: true, so Docker gives it no route to the internet.

The backend is the only container on both networks. The frontend and the database share no network, so the frontend cannot reach the database even by name.

The one public port. Only the frontend has a ports entry ("${HTTP_PORT:-80}:80"). The backend (port 5000) and the database (port 5432) have no published port. The VM also accepts SSH on port 22, which is used only for deploys and only accepts key-based logins.

API endpoints.

Method and path	Purpose
GET /api/health	Returns 200 if the backend can query the database, otherwise 503.
GET /api/version	Returns the running image tag, for example {"version": "sha-1b30a12"}.
POST /api/submissions	Stores a submission. Requires name, email and message.
GET /api/submissions	Returns the 20 most recent submissions.
2. Repository layout
Path	Purpose
frontend/	The frontend image: Dockerfile, nginx.conf, index.html and .dockerignore.
backend/	The backend image: Dockerfile, app.py, requirements.txt and .dockerignore.
docker-compose.yml	Local and CI use. Builds both images from source.
docker-compose.prod.yml	Production use on the VM. Pulls tagged images from Docker Hub and never builds.
.env.example	Lists every setting by name with placeholder values. Copied to .env, which is never committed.
.github/workflows/	The CI/CD workflow that builds, tests, pushes and deploys.
.github/scripts/	Helper scripts used by the workflow: check-secrets.sh, smoke-test.sh, push-images.sh, ssh-setup.sh and public-check.sh.
deploy/	Scripts that run on the VM: vm-setup.sh, make-env.sh, env-sync.sh, deploy.sh and rollback.sh.
infra/	Azure scripts: provision-vm.sh creates the VM and delete-azure-resources.sh removes everything.
docs/	The architecture picture, the design worksheet and the Screenshots/ folder.
.gitignore	Keeps .env and other local files out of Git.
.gitattributes	Keeps shell scripts with Unix line endings so they run on the VM even when edited on Windows.
3. Configuration and secrets

No secret is written in any Dockerfile, compose file, script or committed file. The compose files refer to values by name only, for example ${DB_PASSWORD:?DB_PASSWORD is not set in .env}, and stop with a clear error if a value is missing.

Settings in .env
Name	Used by	Meaning
DOCKERHUB_USER	Compose	The Docker ID that owns the images, for example highrate.
IMAGE_TAG	Compose, deploy.sh	The image tag to run, for example sha-1b30a12. deploy.sh updates it on the VM.
DB_NAME	db, backend	The database name.
DB_USER	db, backend	The database user.
DB_PASSWORD	db, backend	The database password. Secret.
HTTP_PORT	frontend	The public port on the host. Defaults to 80.
Settings set inside the containers
Name	Where it is set	Meaning
APP_VERSION	Build argument for both images	The image tag, baked into the image so it can report its own version.
DB_HOST	docker-compose.prod.yml	Always db, the database service name.
DB_PORT	app.py default	5432 unless overridden.
Settings for deploy.sh on the VM
Name	Default	Meaning
APP_DIR	/opt/formflow	The folder holding the compose file, .env and the log.
HEALTH_BASE	http://localhost	The address used for the health check after a deploy.
WAIT_SECONDS	60	How long a new version has to become healthy before it is rolled back.
RUN_ID	manual	The GitHub run number, written to the deploy history log.
GitHub Actions secrets
Name	Content	Where the value lives
DOCKERHUB_USERNAME	The Docker ID, lowercase.	Docker Hub account. Also in .env as DOCKERHUB_USER.
DOCKERHUB_TOKEN	A Docker Hub access token with Read and Write scope, used only by the pipeline.	Docker Hub, Account settings, Personal access tokens. Not stored on the VM, because the images are public.
VM_HOST	The VM's public IP address only, with no scheme or port.	Printed by provision-vm.sh.
VM_USER	azureuser	The VM's admin user.
VM_SSH_PRIVATE_KEY	The whole private deploy key, including the BEGIN and END lines.	~/.ssh/formflow_deploy on the administrator's computer. The public half is in ~/.ssh/authorized_keys on the VM.
VM_HOST_FINGERPRINT	The VM's ED25519 host key fingerprint, starting with SHA256:.	Read on the VM from /etc/ssh/ssh_host_ed25519_key.pub.
DB_PASSWORD	The production database password.	Typed once into make-env.sh on the VM and stored in /opt/formflow/.env with mode 600.
4. Running locally
Requirements
Docker Desktop (on Windows, with the WSL 2 backend enabled)
Git
macOS

Clone the repository.

bash
git clone https://github.com/samire24/formflow.git
bash
cd formflow

Create the local settings file from the example.

bash
cp .env.example .env

Open .env and set DOCKERHUB_USER, IMAGE_TAG (for example sha-local), DB_NAME, DB_USER, DB_PASSWORD and HTTP_PORT (for example 8080).

bash
open -e .env

Build and start the three containers.

bash
docker compose up --build -d

Check that all three are running and healthy.

bash
docker compose ps

Open http://localhost:8080 in a browser, or the port set in HTTP_PORT. The footer shows the value of IMAGE_TAG.

To build with the current commit as the version, as the pipeline does:

bash
IMAGE_TAG=sha-$(git rev-parse --short=7 HEAD) docker compose up --build -d
Windows (PowerShell)
powershell
git clone https://github.com/samire24/formflow.git
powershell
cd formflow
powershell
Copy-Item .env.example .env
powershell
notepad .env
powershell
docker compose up --build -d
powershell
docker compose ps

Open http://localhost:8080 in a browser, or the port set in HTTP_PORT.

Stopping and resetting

Stop the containers and keep the data.

bash
docker compose down

Stop the containers and delete the local database. This is needed after changing DB_PASSWORD, because PostgreSQL only reads the password when it first creates its volume.

bash
docker compose down -v
5. Deploying to Azure

The commands below run on the administrator's computer unless the step says they run on the VM. On the VM the prompt starts with azureuser@formflow-vm.

5.1 Create the VM
bash
az login
bash
bash infra/provision-vm.sh

The script creates the resource group and the Ubuntu VM, opens port 80 for the application and port 22 for SSH, and prints the VM's public IP address. The steps below write it as VM_IP.

5.2 Create the deploy key and add it to the VM
bash
ssh-keygen -t ed25519 -f ~/.ssh/formflow_deploy -N "" -C "formflow-deploy"
bash
ssh-copy-id -i ~/.ssh/formflow_deploy.pub azureuser@VM_IP

Confirm that the deploy key works on its own.

bash
ssh -i ~/.ssh/formflow_deploy -o IdentitiesOnly=yes azureuser@VM_IP 'echo deploy key works'
5.3 Prepare the VM

Copy the setup script to the VM and run it. It installs Docker and creates /opt/formflow.

bash
scp deploy/vm-setup.sh azureuser@VM_IP:/tmp/vm-setup.sh
bash
ssh azureuser@VM_IP 'bash /tmp/vm-setup.sh'

Copy the production compose file and the deploy scripts.

bash
scp docker-compose.prod.yml deploy/*.sh azureuser@VM_IP:/opt/formflow/
5.4 Create the .env file on the VM

Log in to the VM.

bash
ssh azureuser@VM_IP

On the VM:

bash
cd /opt/formflow
bash
chmod +x *.sh
bash
./make-env.sh

The script asks for the Docker ID and the database password, and saves them in .env with mode 600. The password is typed directly on the VM and is never copied from another computer.

5.5 Read the host fingerprint

On the VM:

bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub

Keep the part that starts with SHA256: for the VM_HOST_FINGERPRINT secret. Then leave the VM.

bash
exit
5.6 Add the GitHub secrets

The GitHub CLI reads values without printing them. Each command prompts for the value, except the deploy key, which is read straight from the file.

bash
gh secret set DOCKERHUB_USERNAME --repo samire24/formflow
bash
gh secret set DOCKERHUB_TOKEN --repo samire24/formflow
bash
gh secret set VM_HOST --repo samire24/formflow
bash
gh secret set VM_USER --repo samire24/formflow
bash
gh secret set VM_SSH_PRIVATE_KEY --repo samire24/formflow < ~/.ssh/formflow_deploy
bash
gh secret set VM_HOST_FINGERPRINT --repo samire24/formflow
bash
gh secret set DB_PASSWORD --repo samire24/formflow

DB_PASSWORD must be exactly the value typed into make-env.sh. The deploy job checks that the two match and stops if they do not.

5.7 Deploy

Every push to main builds, tests and deploys automatically.

bash
git push origin main

A deploy can also be started by hand from the Actions tab, using Run workflow, or from the command line.

bash
gh workflow run "CI/CD" --repo samire24/formflow

Open http://VM_IP in a browser. The footer shows the deployed tag.

6. Versioning and tagging

Every image is tagged with the Git commit it was built from:

highrate/formflow-backend:sha-1b30a12
highrate/formflow-frontend:sha-1b30a12

The tag is sha- followed by the first seven characters of the commit hash. Both images from one commit always share the same tag.

Rules.

One commit makes one tag. The tag comes from the commit hash, so two commits can never share a tag.
A tag is never pushed twice. push-images.sh checks Docker Hub with docker manifest inspect and skips any tag that already exists. Old tags are never overwritten, so every old tag remains a safe rollback target.
latest is never used. The pipeline, push-images.sh and deploy.sh all refuse any tag that does not match sha- plus seven hexadecimal characters. Base images are also pinned (postgres:16-alpine, nginx:1.27-alpine, python:3.12-slim).

Four ways to see which version is live. All four should show the same tag.

Where	How
Page footer	Open the site. The footer reads version.txt, which the frontend image writes at build time.
/api/version	Open http://VM_IP/api/version. The backend returns its APP_VERSION.
docker ps on the VM	The IMAGE column shows the full name and tag of each running container.
Deploy history log	/opt/formflow/deploy-history.log on the VM.

Each line in the deploy history log records the UTC time, the action, the tag, the result, the user and the GitHub run number:

2026-12-09T18:10:42Z DEPLOY sha-1b30a12 OK by=azureuser run=48359205939
7. The CI/CD pipeline

The workflow is in .github/workflows/ and runs on every push to main, or by hand. A concurrency group allows only one release at a time.

Job 1: Build, test, push

Checks that all seven secrets exist, printing names only.
Works out the tag and checks the Docker ID format.
Builds both images.
Starts a throwaway copy of the whole application on the runner, with a random database password created for that run only and hidden in the logs.
Runs smoke tests against the throwaway copy, including a check that it reports the new tag.
Removes the throwaway copy and its data.
Only if every test passed, pushes both images to Docker Hub and confirms that both are there.

Job 2: Deploy to the VM (only on main)

Checks the tag's format again.
Opens an SSH connection to the VM, verifying the host fingerprint first.
Copies docker-compose.prod.yml and the deploy scripts to /opt/formflow. The .env file is never copied.
Checks that the DB_PASSWORD secret matches the VM's .env. The password is sent over standard input, so it never appears on a command line.
Runs deploy.sh with the new tag. The script pulls both images first, saves the current tag in previous_tag, writes the new tag into .env, restarts the containers, and waits up to 60 seconds for /api/health to pass and /api/version to report the new tag.
Checks the public address from outside the VM.
Shows the last eight lines of the deploy history log in the run summary.
8. Rollback

Every old image is still on Docker Hub under its own tag, so a rollback switches back to an earlier tag without rebuilding anything. The database volume is not touched.

Automatic rollback. If a new version does not become healthy within 60 seconds, deploy.sh logs FAILED and redeploys the tag in previous_tag. If the VM reports success but the public check from outside fails, the workflow runs rollback.sh on the VM.

Manual rollback. Log in to the VM.

bash
ssh azureuser@VM_IP
bash
cd /opt/formflow

Find the last version that deployed successfully.

bash
grep ' OK ' deploy-history.log | tail -n 5

Roll back to that tag.

bash
./rollback.sh sha-xxxxxxx

Confirm that all four checks show the old tag.

bash
curl -s http://localhost/api/version
bash
docker ps --format '{{.Names}}  {{.Image}}'
bash
tail -n 3 deploy-history.log

The fix is then made in a new commit, which produces a new tag. The broken tag is never pushed again.

Database safety. The backend creates its table with CREATE TABLE IF NOT EXISTS, so older versions can still read the data after a rollback. Schema changes are kept additive so that this remains true.

9. Challenges and solutions
Challenge	Cause	Solution
docker compose up stopped with "required variable DB_NAME is missing a value".	No .env file existed locally. The :? checks in the compose file stop the build on purpose when a value is missing.	Copied .env.example to .env and filled in every value.
docker compose push failed with "push access denied".	DOCKERHUB_USER still held the placeholder your_docker_id, which is not a real account.	Set DOCKERHUB_USER=highrate and logged in with docker login -u highrate.
The next push failed with "tag does not exist".	The images had been built under the old name. Changing .env does not rename images that already exist.	Rebuilt with docker compose build, then pushed.
SSH failed with "Permission denied (publickey)".	SSH used the local computer's account name, which does not exist on the VM.	Logged in as the VM's admin user: ssh azureuser@VM_IP.
scp from the VM failed with "Permission denied".	The command was typed on the VM instead of the local computer, so the VM tried to log in to itself.	Checked the prompt before each command and ran scp from the local computer.
The deploy job failed with "VM_SSH_PRIVATE_KEY is not a valid private key".	The key was damaged when it was pasted into GitHub through the clipboard.	Confirmed the key file with ssh-keygen -y, then saved the secret straight from the file with gh secret set ... < ~/.ssh/formflow_deploy.
After an automatic rollback, previous_tag pointed to the broken version.	deploy.sh saved the previous tag during rollbacks as well as deploys.	Changed deploy.sh to save previous_tag only when the action is DEPLOY.
10. Clean up and cost

The VM is billed for every hour it is running, whether or not anyone uses the application. The disk and the public IP address are also billed while they exist.

To pause billing for compute while keeping everything, deallocate the VM. Replace the names with the ones used in provision-vm.sh.

bash
az vm deallocate --resource-group RESOURCE_GROUP --name VM_NAME
bash
az vm start --resource-group RESOURCE_GROUP --name VM_NAME

When the project is finished, delete every Azure resource, which stops all charges.

bash
bash infra/delete-azure-resources.sh

Then remove the remaining credentials:

Delete the pipeline token in Docker Hub, under Account settings, Personal access tokens.
Delete the seven repository secrets in GitHub, under Settings, Secrets and variables, Actions.
Delete the local deploy key.
bash
rm ~/.ssh/formflow_deploy ~/.ssh/formflow_deploy.pub
bash
ssh-keygen -R VM_IP


"Where to find each required item"
The brief asks for	It lives here
Documentation of architecture, configs and deploy steps	README.md and your architecture picture in docs
Screenshots of everything	docs/Screenshots, listed in the README
Dockerfiles, docker-compose.yml, workflow	backend/Dockerfile, frontend/Dockerfile, docker-compose.yml, .github/workflows/ci-cd.yml
Completed worksheet with tier boundaries, tagging, secrets plan	docs/design-worksheet.md
Proof of a successful deploy and a completed rollback	Phase 3 and Phase 4 screenshots
Incident report	Your incident report PDF in docs
Public IP works, with port 80 only	The port proof screenshot from Phase 2
All code in one GitHub link	The repository address
Works from a clean clone	The clean clone screenshot
