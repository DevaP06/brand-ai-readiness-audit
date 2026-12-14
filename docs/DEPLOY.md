# Deploying to an Azure VM

One small Linux server running the same Docker setup as local, with Caddy in
front for HTTPS. No domain needed: Azure gives the VM a free hostname
(`<name>.<region>.cloudapp.azure.com`), and Caddy gets a real certificate for
it.

Paid from Azure for Students credit: when the credit runs out the VM stops,
nothing is charged to you. Check the balance at
<https://www.microsoftazuresponsorships.com/Balance>.

## 0. Before you start

- **Push your code to GitHub.** The server clones from there, so local commits
  that aren't pushed won't be deployed.
- **Set a budget alert.** Portal → Cost Management → Budgets → Add, e.g. $20
  a month, with an email alert.

## 1. Create the server

In the [Azure portal](https://portal.azure.com/) → **Virtual machines** →
**Create** → **Azure virtual machine**:

**Basics** tab:

1. Subscription **Azure for Students**. Resource group: **Create new**,
   `brand-audit`. Everything for this site lives in it, so deleting the group
   later removes it all.
2. Name `brand-audit`. Region **(Asia Pacific) Central India**, or the one
   nearest you. If a size shows as unavailable, try another region.
3. Image **Ubuntu Server 24.04 LTS - x64 Gen2**.
4. Size: **B2ls_v2** (2 vCPU, 4 GB RAM, ~$33/month). Older B sizes such as
   B2s and B1ms are being retired and may not be offered. Avoid D, E and F
   series ($50+/month). 1 GB sizes are too small for the image build.
5. Authentication **SSH public key**, username `azureuser`, key pair name
   `brand-audit_key`.
6. Inbound ports: **Allow selected ports**, tick **SSH (22)**, **HTTP (80)**
   and **HTTPS (443)**. Keep 80: it's needed to issue the certificate.

**Disks** tab: OS disk type **Standard SSD** (Premium costs more and isn't
needed).

**Review + create** → **Create** → **Download private key and create
resource**. Keep the `.pem` file: it's the only way in.

## 2. Give it a hostname

On the VM's **Overview** page, next to **DNS name**, click **Not configured**.
Set **DNS name label** to e.g. `brand-audit-yourname` and **Save**.

Your site will be `https://brand-audit-yourname.centralindia.cloudapp.azure.com`
(the region part matches yours; the full name is shown back on Overview).

While on that page, open the **Public IP address** link and check that
**Assignment** is **Static**, so the address can't change on a restart.

## 3. Connect

From PowerShell on your PC, move the key somewhere safe and lock it down
(SSH refuses a key other users can read):

```powershell
mkdir ~\.ssh -Force; mv ~\Downloads\brand-audit_key.pem ~\.ssh\
icacls ~\.ssh\brand-audit_key.pem /inheritance:r /grant:r "$($env:USERNAME):R"
ssh -i $HOME\.ssh\brand-audit_key.pem azureuser@<your-hostname>
```

## 4. Prepare the server

On the server:

```bash
# Docker
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker azureuser

# 2 GB of swap, so the image build can't run out of memory
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

**Type `exit` and connect again**, so the docker group takes effect.

## 5. Get the code

```bash
git clone -b final_submission https://github.com/DevaP06/brand-ai-readiness-audit.git
cd brand-ai-readiness-audit
```

If the repository is private, git asks for a username and password. Use your
GitHub username and a **personal access token** (GitHub → Settings → Developer
settings → Personal access tokens) as the password. Your account password
won't work.

## 6. Configure

Create `.env` in the project folder (it is git-ignored), with your hostname
from step 2:

```bash
cat > .env <<'EOF'
SITE_ADDRESS=brand-audit-yourname.centralindia.cloudapp.azure.com
EOF
```

Optional: to have the report ask an AI assistant how it describes each
brand, add a free Gemini key from [Google AI Studio](https://aistudio.google.com/apikey),
on a Google project with **billing off** so it can never be charged:

```bash
echo "GEMINI_API_KEY=your-key" >> .env
```

Without it, that part of the report says no assistant is connected.

## 7. Start it

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
```

The first build takes several minutes: it downloads a ~3.5 GB browser image.
When it's done, open `https://<your-hostname>`. The certificate is issued on
the first visit, which can take a few seconds.

## Day to day

| Task | Command (from the project folder) |
|---|---|
| Watch logs | `docker compose -f docker-compose.yml -f docker-compose.prod.yml logs -f` |
| Deploy new code | `git pull`, then the start command from step 7 |
| Stop | `docker compose -f docker-compose.yml -f docker-compose.prod.yml down` |

Audit history and certificates are kept in Docker volumes, so they survive
restarts and redeploys.

To save typing, add an alias once:

```bash
echo "alias prod='docker compose -f docker-compose.yml -f docker-compose.prod.yml'" >> ~/.bashrc && source ~/.bashrc
# then: prod up -d --build   /   prod logs -f   /   prod down
```

To stop spending credit, **Stop** the VM in the portal (compute billing stops;
the disk and IP still cost a little). To remove everything, delete the
`brand-audit` resource group.

## Settings

All set in `docker-compose.prod.yml`, under `app.environment`:

| Variable | Production value | Meaning |
|---|---|---|
| `BRAIAUDIT_MAX_RENDER_PAGES` | `3` | Headless renders per audit. `3` gives fuller results and needs the 4 GB VM; `0` is fast and light for a 1-2 GB VM |
| `BRAIAUDIT_AUDITS_PER_HOUR` | `5` | Audits one visitor can start per hour |
| `BRAIAUDIT_MAX_QUEUE` | `10` | Audits waiting or running before new ones are refused |
| `BRAIAUDIT_ASSISTANT_DAILY_CALLS` | `120` | Gemini calls per day, 6 per audit; past it the report says the limit was reached |
| `GEMINI_MODEL` | `gemini-3.5-flash-lite` | Gemini model. Google retires models for new keys; its error message names the replacement |

The crawler refuses the cloud metadata address (`169.254.169.254`), and
Azure's metadata service also rejects any request without a `Metadata: true`
header, which the crawler never sends.

## If something goes wrong

- **Site doesn't load at all:** check the VM's **Networking** tab allows 443
  inbound, and that `SITE_ADDRESS` in `.env` matches the DNS name exactly.
- **Certificate errors:** port 80 must be open, since it's used to issue the
  certificate. Then `prod logs caddy`.
- **`Permission denied (publickey)` on ssh:** wrong key file or user; the user
  is `azureuser`.
- **Build fails with `EOF` fetching an image:** a transient registry error.
  Run the start command again.
- **Build killed / out of memory:** check the swap file from step 4 exists
  (`swapon --show`).
