# Deploying a Java project to a DigitalOcean Droplet with GitHub Actions

This is an alternative to the Dokku guide (see the repo root `README.md`). Instead of Dokku's
git-push workflow, we use a **plain Ubuntu droplet** and a **GitHub Actions** workflow that builds
the project with Maven, ships the resulting JAR to the droplet over SSH, and runs it as a Docker
container. PostgreSQL runs separately on the droplet via Docker Compose.

This document follows the **actual setup we did** for the `DocHub` project. Where we cut a corner to
get a dev box running quickly, there's a **🔒 Production note** explaining what to do differently for
a real deployment.

How it differs from the Dokku setup:

|                  | Dokku guide                      | This guide                                                                 |
| ---------------- | -------------------------------- | -------------------------------------------------------------------------- |
| Droplet image    | Marketplace "Dokku on Ubuntu"    | Plain **Ubuntu 24.04 LTS**                                                 |
| Deploy trigger   | `git push dokku master`          | **Manual** `workflow_dispatch` (pick DEV/STAGING) in the Actions tab       |
| Build            | Dokku builds from the Dockerfile | **Maven build in CI**, JAR + Dockerfile copied to the droplet, built there |
| Container engine | Dokku (manages Docker for you)   | **Docker**, installed and driven by you                                    |
| Database         | `dokku postgres:create/link`     | **Docker Compose** `postgres:17-alpine` container                          |

> **Each step ends with a "✅ Test" block** — run it before moving on. Most later problems trace back
> to a skipped test here.

---

## 1. Create the droplet (plain Ubuntu)

- Log in to DigitalOcean and select the project the droplet should live in (we used **DocHub**).
  ![Project](img/newtree.png)
- Click the green **Create** button → **Droplets**.
  ![Create menu](img/droplet-create-menu.png)
- Choose a **datacenter region** close to you (we used **Frankfurt / FRA1**), then under **Choose an
  image** pick the **OS → Ubuntu → 24.04 (LTS) x64**.
  > Do **not** pick a Marketplace image — we want a clean Ubuntu box.
  > ![Region and image](img/droplet-region-image.png)
- Choose a plan. The cheapest **Basic / Regular** plan ($6/mo, 1 vCPU / 1 GB / 25 GB) is fine for a
  dev box. (Note: 1 GB RAM is tight for a JVM + Postgres — see the production note below.)
  ![Plan](img/droplet-plan.png)
- Under **Authentication**, choose **SSH Key** and select your key (avoid password auth).
  ![SSH key](img/droplet-ssh-key.png)
- Give the droplet a name, confirm the project, and click **Create Droplet**.
  ![Name and project](img/droplet-name-project.png)

After a minute the droplet shows **Active** with a public IP (ours was `104.248.249.237`).
![Active droplet with IP](img/droplet-active-ip.png)

🔒 **Production note:** 1 GB RAM is fine for testing but will swap or OOM under load with a JVM and
Postgres on the same box. For production use at least a 2 GB plan, and strongly consider running the
database as a **DigitalOcean Managed Database** rather than a container on the same droplet (automatic
backups, failover, no competing for RAM).

#### ✅ Test

```bash
ssh root@<droplet-ip>
```

You should land in a `root@...:~#` shell.

---

## 2. Prepare the droplet (Docker)

SSH in as `root`. Install Docker using the **official apt repository** (more current than Ubuntu's
bundled package). These steps follow Docker's official guide:
**https://docs.docker.com/engine/install/ubuntu/**

```bash
# Set up Docker's apt repository
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

# Install Docker Engine + Compose plugin
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

![Docker apt install](img/docker-apt-install.png)

> **Use `docker compose` (a space), not `docker-compose`.** The old hyphenated `docker-compose`
> binary is **not** installed by `docker-compose-plugin` — trying it gives
> `Command 'docker-compose' not found`. The plugin form is `docker compose`.

#### ✅ Test

```bash
sudo systemctl status docker     # Active: active (running)
sudo docker run --rm hello-world # prints "Hello from Docker!"
```

### 2b. 🔒 Create a non-root `deploy` user (recommended — we skipped this)

**In this walkthrough we deployed as `root`, which is the simplest path but not good practice.**
GitHub Actions logging in as `root` means a leaked deploy key gives full control of the box. For
anything beyond a throwaway dev droplet, create a dedicated unprivileged user that can run Docker and
point the deployment at it instead:

```bash
adduser --disabled-password --gecos "" deploy
usermod -aG docker deploy        # lets deploy run docker without sudo
```

Then in steps 4–6 use `deploy` instead of `root` everywhere (`REMOTE_USER`, the `authorized_keys`
path becomes `/home/deploy/.ssh/authorized_keys`, etc.).

#### ✅ Test (only if you created the user)

```bash
su - deploy -c "docker ps"       # empty table, no "permission denied"
```

---

## 3. Run PostgreSQL with Docker Compose

Create a folder for the database and a Compose file:

```bash
mkdir -p /etc/database
nano /etc/database/docker-compose.yml
```

Paste the following (ready-to-copy version in [`files/docker-compose.yml`](files/docker-compose.yml)) —
replace the password with a strong value generated with `openssl rand -base64 32`:

```yaml
services:
  postgres:
    image: postgres:17-alpine
    container_name: dochub-db # see the naming warning below
    restart: unless-stopped
    environment:
      POSTGRES_USER: dochub
      POSTGRES_PASSWORD: CHANGE_ME_STRONG_PASSWORD
      POSTGRES_DB: dochub
    ports:
      - "127.0.0.1:5433:5432" # localhost only — not exposed to the internet
    volumes:
      - db:/var/lib/postgresql/data # named volume so data survives restarts
volumes:
  db:
```

Start it (run from the folder so Compose finds the file — don't pass the path as an argument):

```bash
cd /etc/database
docker compose up -d
```

![docker compose up and docker ps](img/postgres-compose-up.png)

Notes from things that bit us:

- **Don't** run `docker compose up /etc/database/docker-compose.yml -d` — Compose reads
  `no such service: ...`. Either `cd` into the folder and run `docker compose up -d`, or use
  `docker compose -f /etc/database/docker-compose.yml up -d`.
- **Remove any `version:` key** from the Compose file — it's obsolete and prints a warning.
- To remove a container, the command is `docker rm <id>` (not `docker remove`/`docker delete`).

> ⚠️ **Container-name collision (a real bug to avoid).** In our first pass the Postgres container was
> named `dochub` — the _same_ name the deploy workflow uses for the **app** container. Because the
> workflow runs `docker stop dochub && docker rm dochub` before starting the app, **it would tear
> down the database container on every deploy.** Keep the DB container a distinct name (here
> `dochub-db`) so the app deploy can never touch it.

We chose port **5433** on the host (mapping to Postgres' internal 5432) so it doesn't clash with any
other Postgres and is easy to point DataGrip at during development.

> ⚠️ **Why `127.0.0.1:5433` and not `5433:5432`?** Binding to `127.0.0.1` means Postgres is only
> reachable from the droplet itself. Without it, Docker binds to `0.0.0.0`, exposing the port to the
> entire internet protected only by the password. Automated bots scan all ports continuously and will
> find it within minutes — this is how most dev database compromises happen. Always bind to localhost
> for any service that doesn't need to be publicly reachable, and use an SSH tunnel for remote access
> (see step 8).

🔒 **Production note — do NOT publish the DB port.** For production, do one of:

1. **Remove the `ports:` block entirely** and put the app + DB on a shared Docker network so the app
   reaches Postgres by container name — nothing is exposed. (Note: this conflicts with the app using
   `--network host` in step 6; pick one networking model.)
2. Keep it internal and reach it from your laptop only via an **SSH tunnel** (step 8).
3. If you must expose it, **restrict the firewall to your own IP**:
   `sudo ufw allow from <your-ip> to any port 5433 proto tcp` instead of opening it to everyone.

#### ✅ Test

```bash
docker ps                                              # dochub-db "Up", PORTS 127.0.0.1:5433->5432
docker exec -it dochub-db pg_isready -U dochub         # ".../5432 - accepting connections"
docker exec -it dochub-db psql -U dochub -d dochub -c "\l"   # lists databases
```

---

## 4. Open the firewall (UFW)

The droplet needs SSH (22) and the app port (**8081** in our workflow). With the localhost binding
from step 3, the DB port no longer needs to be open to the internet — remote DB access goes through
an SSH tunnel instead (see step 8).

```bash
ufw allow 22/tcp         # SSH ⚠️ DO THIS BEFORE `ufw enable` (see warning) — `ufw allow OpenSSH` is equivalent
ufw allow 8081/tcp       # the app
ufw enable
```

> **SSH runs on TCP port 22** by default. `ufw allow 22/tcp` and `ufw allow OpenSSH` do the same
> thing — the latter is just UFW's named profile for port 22. (If you ever change the SSH port in
> `/etc/ssh/sshd_config`, open that port number here instead.)

![ufw commands](img/ufw.png)

> ⚠️ **Allow `OpenSSH` _before_ you run `ufw enable`.** UFW warns "Command may disrupt existing ssh
> connections" — if you enable the firewall without an SSH rule, your current session keeps working
> but **your next connection is refused and you're locked out of the droplet.** (We enabled UFW
> having only added the app/DB ports; double-check `ufw status` shows `22/tcp` or `OpenSSH` ALLOW
> before you disconnect.)

#### ✅ Test

```bash
ufw status               # 22/OpenSSH and 8081 ALLOW — 5433 should NOT appear
```

Then, from a **second** terminal, confirm you can still open a fresh SSH session before closing this one.

---

## 4b. 🔒 Harden SSH on the server

Once key-based login works, disable password authentication to eliminate brute-force attacks entirely.

Edit `/etc/ssh/sshd_config`:

```bash
nano /etc/ssh/sshd_config
```

Set or update these values:

```
PasswordAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
```

Restart SSH:

```bash
sudo systemctl restart sshd
```

> ⚠️ **Test from a second terminal before closing your current session.** If key auth isn't working
> you'll lock yourself out. Confirm `ssh -i ~/.ssh/dochub_deploy deploy@<droplet-ip>` succeeds first.

#### ✅ Test

```bash
# Should fail — password auth is now off
ssh -o PreferredAuthentications=password deploy@<droplet-ip>
# Permission denied (publickey)

# Should succeed — key auth still works
ssh -i ~/.ssh/dochub_deploy deploy@<droplet-ip> "echo ok"
```

---

## 5. Create an SSH key for GitHub Actions and install it on the droplet

CI needs its own key to log in to the droplet. Generate a dedicated keypair (no passphrase, so the
workflow can use it non-interactively).

**Windows PowerShell:**

```powershell
ssh-keygen -t rsa -b 4096 -C "github-vps-deploy" -f "$env:USERPROFILE\.ssh\dochub_deploy" -N '""'
```

**Git Bash / Linux / macOS:**

```bash
ssh-keygen -t rsa -b 4096 -C "github-vps-deploy" -f ~/.ssh/dochub_deploy -N ""
```

This produces two files:

| File                | Purpose                                             |
| ------------------- | --------------------------------------------------- |
| `dochub_deploy`     | Private key — never share, goes into GitHub Secrets |
| `dochub_deploy.pub` | Public key — copied to the droplet                  |

Now add the **public** key to the droplet's `authorized_keys`.

> ⚠️ **Use `>>` (append), not `>` (overwrite).** This is the mistake we made: running
> `echo "...key..." > ~/.ssh/authorized_keys` **overwrote the file and wiped every other key that
> was already there** (the personal keys DigitalOcean had installed). `>` replaces the whole file;
> `>>` adds a line. Safer still, use `ssh-copy-id`, which always appends:

```bash
# From your local machine — appends, never overwrites:
ssh-copy-id -i ~/.ssh/dochub_deploy.pub root@<droplet-ip>
```

**Windows PowerShell** (no `ssh-copy-id`):

```powershell
type "$env:USERPROFILE\.ssh\dochub_deploy.pub" | ssh deploy@<droplet-ip> "cat >> ~/.ssh/authorized_keys"
```

If you must do it by hand on the droplet, double-check the redirection:

```bash
echo "ssh-rsa AAAA...== github-vps-deploy" >> ~/.ssh/authorized_keys   # >> not >
```

(For a `deploy` user from step 2b, the path is `/home/deploy/.ssh/authorized_keys`, and that file
must be owned by `deploy` with mode `600`, inside a `700` `.ssh` directory.)

#### ✅ Test

```bash
ssh -i ~/.ssh/dochub_deploy root@<droplet-ip> "docker ps"
```

Must log in **without a password prompt** and print the container list. If that works, CI will too.
Also re-check `cat ~/.ssh/authorized_keys` on the droplet still contains the keys you expect.

---

## 6. Configure GitHub repository secrets and variables

In the repo: **Settings → Secrets and variables → Actions**.

**Secrets** (encrypted — credentials and keys):

![GitHub secret](img/github-secret.png)

| Secret                                                                       | Value                                                                                         |
| ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `SSH_PRIVATE_KEY`                                                            | the **entire** contents of the private key `~/.ssh/dochub_deploy` (incl. the BEGIN/END lines) |
| `DB_USER`                                                                    | `dochub`                                                                                      |
| `DB_PASSWORD`                                                                | the Postgres password from step 3                                                             |
| `ENCRYPTION_KEY`, `SENDGRID_API_KEY`, `S3_DO_KEY_ACCESS`, `S3_DO_KEY_SECRET` | app-specific secrets referenced by the workflow                                               |

To get the private key contents on Windows:

```powershell
type "$env:USERPROFILE\.ssh\dochub_deploy"
```

**Variables** (plain text — non-sensitive config):

![GitHub variables](img/github-variables.png)

| Variable                                                    | Value                                     |
| ----------------------------------------------------------- | ----------------------------------------- |
| `REMOTE_ADDRESS`                                            | droplet IP, e.g. `104.248.249.237`        |
| `REMOTE_USER`                                               | `root` (or `deploy` if you did step 2b)   |
| `APP_URL`, `APP_BASE_URL`, `CORS_ALLOW_ORIGIN`              | app URLs                                  |
| `DB_HOSTNAME`                                               | `jdbc:postgresql://localhost:5433/dochub` |
| `AUTH_JWK_URL`, `S3_DO_ENDPOINT`, `S3_DO_REGION`, `S3_DO_*` | app-specific config                       |

> Secrets vs. variables: anything that would be damaging if leaked (keys, passwords) goes in
> **Secrets**; everything else (hostnames, URLs, bucket names) goes in **Variables**.

#### ✅ Test

Nothing to run yet — just sanity-check `SSH_PRIVATE_KEY` has no stray leading/trailing whitespace.
The deploy step in the workflow fails fast if the key is malformed.

---

## 7. The deployment workflow

In the **project repo**, create `.github/workflows/deploy.yml`. The full, ready-to-copy file is in
[`files/deploy.yml`](files/deploy.yml) (and the Dockerfile it generates is in
[`files/Dockerfile`](files/Dockerfile)). This is the workflow we used: it is triggered **manually**
(`workflow_dispatch`) with a DEV/STAGING choice, builds the multi-module Maven project, finds the
uber-JAR, generates a Dockerfile next to it, copies both to the droplet, then builds and runs the
container there.

```yaml
name: Deploy to Server

on:
  workflow_dispatch:
    inputs:
      environment:
        description: "Deployment Environment"
        required: true
        default: "DEV"
        type: choice
        options:
          - DEV
          - STAGING

env:
  CONTAINER_NAME: dochub # ⚠️ must differ from the DB container name (dochub-db)
  CONTAINER_PORT: 8081

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ github.event.inputs.environment || 'DEV' }}
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: "21"
          distribution: "temurin"

      - name: Cache Maven dependencies
        uses: actions/cache@v4
        with:
          path: ~/.m2
          key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}
          restore-keys: ${{ runner.os }}-m2

      - name: Build with Maven
        run: |
          # The parent pom isn't a module of the root aggregator — install it first
          # so the module poms can resolve com.dochub:parent.
          mvn -f parent/pom.xml clean install -B -Dmaven.test.skip=true
          mvn clean install -B -Dmaven.test.skip=true

      - name: Find JAR file
        id: find-jar
        run: |
          JAR_FILE=$(find dochub-api/target -name "uber-dochub-api-*.jar" | head -n 1)
          if [ -z "$JAR_FILE" ]; then echo "Could not find uber JAR"; exit 1; fi
          echo "jar_path=$JAR_FILE" >> $GITHUB_OUTPUT
          echo "jar_name=$(basename $JAR_FILE)" >> $GITHUB_OUTPUT

      - name: Create Dockerfile
        run: |
          cat > dochub-api/target/Dockerfile << EOF
          FROM eclipse-temurin:21
          WORKDIR /app
          COPY ${{ steps.find-jar.outputs.jar_name }} app.jar
          EXPOSE ${{ env.CONTAINER_PORT }}
          ENTRYPOINT ["java", "-jar", "app.jar"]
          EOF

      - name: Setup SSH
        run: |
          mkdir -p ~/.ssh
          echo "${{ secrets.SSH_PRIVATE_KEY }}" > ~/.ssh/id_rsa
          chmod 600 ~/.ssh/id_rsa
          ssh-keyscan -H ${{ vars.REMOTE_ADDRESS }} >> ~/.ssh/known_hosts

      - name: Upload files to server
        run: |
          ssh ${{ vars.REMOTE_USER }}@${{ vars.REMOTE_ADDRESS }} "mkdir -p ~/dochub-deployment"
          scp ${{ steps.find-jar.outputs.jar_path }} ${{ vars.REMOTE_USER }}@${{ vars.REMOTE_ADDRESS }}:~/dochub-deployment/
          scp dochub-api/target/Dockerfile ${{ vars.REMOTE_USER }}@${{ vars.REMOTE_ADDRESS }}:~/dochub-deployment/

      - name: Build and run Docker container
        run: |
          ssh ${{ vars.REMOTE_USER }}@${{ vars.REMOTE_ADDRESS }} << 'EOF'
            cd ~/dochub-deployment
            docker stop ${{ env.CONTAINER_NAME }} 2>/dev/null || true
            docker rm   ${{ env.CONTAINER_NAME }} 2>/dev/null || true
            docker build -t ${{ env.CONTAINER_NAME }} .
            docker run -d \
              --name ${{ env.CONTAINER_NAME }} \
              --restart unless-stopped \
              --network host \
              -e APP_URL="${{ vars.APP_URL }}" \
              -e APP_BASE_URL="${{ vars.APP_BASE_URL }}" \
              -e CORS_ALLOW_ORIGIN="${{ vars.CORS_ALLOW_ORIGIN }}" \
              -e DB_HOSTNAME="${{ vars.DB_HOSTNAME }}" \
              -e DB_USER="${{ secrets.DB_USER }}" \
              -e DB_PASSWORD="${{ secrets.DB_PASSWORD }}" \
              -e ENCRYPTION_KEY="${{ secrets.ENCRYPTION_KEY }}" \
              -e SENDGRID_API_KEY="${{ secrets.SENDGRID_API_KEY }}" \
              -e AUTH_JWK_URL="${{ vars.AUTH_JWK_URL }}" \
              -e S3_DO_KEY_ACCESS="${{ secrets.S3_DO_KEY_ACCESS }}" \
              -e S3_DO_KEY_SECRET="${{ secrets.S3_DO_KEY_SECRET }}" \
              -e S3_DO_ENDPOINT="${{ vars.S3_DO_ENDPOINT }}" \
              -e S3_DO_REGION="${{ vars.S3_DO_REGION }}" \
              ${{ env.CONTAINER_NAME }}
            rm -f ~/dochub-deployment/*.jar
            docker ps | grep ${{ env.CONTAINER_NAME }}
          EOF

      - name: Show container logs
        if: always()
        run: ssh ${{ vars.REMOTE_USER }}@${{ vars.REMOTE_ADDRESS }} "docker logs --tail 50 ${{ env.CONTAINER_NAME }}"
```

How the pieces connect:

- **`--network host`** makes the app share the droplet's network stack, so it reaches the Postgres
  container at `localhost:5433` (the host port published in step 3). That's why `DB_HOSTNAME` is the
  full JDBC URL with `localhost:5433`.
- The app container name (`dochub`) **must not** equal the DB container name. We named the DB
  `dochub-db` in step 3 specifically to avoid the `docker stop/rm` in this job killing the database.
- The JAR is deleted from `~/dochub-deployment` after the image is built, so old artifacts don't pile
  up on the small disk.

🔒 **Production note:** building the Docker image _on the droplet_ uses the production box's CPU/RAM
(rough on a 1 GB droplet) and needs the source/JAR on the server. A cleaner pattern is to build and
push the image to a registry (GHCR/Docker Hub) in CI, then have the droplet just `docker pull` and
run — nothing to build server-side. Also consider switching `workflow_dispatch` to `on: push` to
`main` once you trust the pipeline, and gating STAGING/PROD behind GitHub **Environments** with
required reviewers.

#### ✅ Test

Push the workflow file, then in the repo go to **Actions → Deploy to Server → Run workflow**, pick
**DEV**, and watch the run. The "Build and run Docker container" and "Show container logs" steps
should be green.

---

## 8. Verify the deployment

**8a. Hit the app** (port 8081, opened in UFW):

```bash
curl http://<droplet-ip>:8081
```

**8b. On the droplet**, confirm both containers are up:

```bash
ssh root@<droplet-ip>
docker ps                       # dochub (app) AND dochub-db (database) both "Up"
docker logs dochub              # app started, DB connection OK, no stack traces
```

**8c. Connect from a database client.**

Since port 5433 is now bound to `127.0.0.1` and not publicly exposed, all remote DB access goes
through an **SSH tunnel**. This is more secure than opening the port — your credentials travel over
an encrypted SSH connection and the DB is invisible to port scanners.

**DBeaver — built-in SSH tunnel:**

1. New connection → PostgreSQL
2. **Main tab:** Host `localhost`, Port `5433`, Database `dochub`, User and Password from step 3
3. **SSH tab** → enable **Use SSH Tunnel**
   - Host: `<droplet-ip>`, Port: `22`, User: `deploy`
   - Authentication: **Public Key**, Private key file: `~/.ssh/dochub_deploy`
4. **Test tunnel** → **Test connection** — both should pass

**DataGrip — built-in SSH tunnel:**

1. New Data Source → PostgreSQL
2. **General tab:** Host `localhost`, Port `5433`, User, Password, Database
3. **SSH/SSL tab** → enable **Use SSH tunnel**
   - Proxy host: `<droplet-ip>`, Port: `22`, Proxy user: `deploy`
   - Auth type: **Key pair**, Private key: `~/.ssh/dochub_deploy`
4. **Test Connection**

**Manual terminal tunnel** (any client):

```bash
# Linux / macOS / Git Bash — keep this terminal open while connected
ssh -L 5433:localhost:5433 -i ~/.ssh/dochub_deploy deploy@<droplet-ip> -N

# Windows PowerShell
ssh -L 5433:localhost:5433 -i "$env:USERPROFILE\.ssh\dochub_deploy" deploy@<droplet-ip> -N
```

Then point any client at `localhost:5433` as if the DB were local.

---

## Useful commands

Run on the droplet:

- `docker ps` — running containers (app + db)
- `docker logs -f dochub` — tail the app logs
- `docker exec -it dochub-db psql -U dochub -d dochub` — psql shell in the DB
- `cd /etc/database && docker compose restart` — restart Postgres
- `docker restart dochub` — restart the app without redeploying

Disk maintenance (a 25 GB droplet fills up fast with old images):

- `docker image prune -f` — remove dangling images
- `docker system prune -a -f` — remove all unused containers/images/networks
- `df -h` — check free disk

Database backup/restore:

- `docker exec dochub-db pg_dump -U dochub dochub > backup.sql`
- `cat backup.sql | docker exec -i dochub-db psql -U dochub -d dochub`
