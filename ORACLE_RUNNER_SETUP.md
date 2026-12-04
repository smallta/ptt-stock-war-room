# Oracle ARM VM Self-hosted Runner Setup
Date: 2026-12-03  |  Target: smallta/ptt-stock-war-room

## Why this migration
- GitHub Actions ubuntu-latest free tier queue delay: 11/27 8h -> 11/30 14h -> 12/01 22h
- Oracle Cloud Always-Free ARM VM (Ampere A1): 4 cores + 24GB RAM, permanent $0
- Workflow + crawler code: zero changes needed

## Rollback (if anything breaks)
```powershell
cd "C:\Users\Shiloh.Chen\Downloads\AI 工具\ptt-stock-war-room"
git checkout origin/backup/github-actions-ubuntu-latest-20261203 -- .github/workflows/deploy.yml
git commit -m "revert: 回 GitHub Actions ubuntu-latest" ; git push
```
Then: GitHub repo Settings -> Actions -> Runners -> Remove; Oracle UI -> delete VM.

---

## Phase 1: Create Oracle Cloud account (skip if already have)
1. https://signup.cloud.oracle.com/ -> register (credit card verify but NEVER charged for Always-Free)
2. Pick home region close to Taiwan: **Japan East (Tokyo)** or **Singapore**
3. Wait verify email

## Phase 2: Provision Always-Free ARM VM
1. Login Oracle Cloud Console -> hamburger menu -> Compute -> Instances
2. Create Instance:
   - Name: `ptt-runner`
   - Image: **Canonical Ubuntu 22.04**
   - Shape: click "Change shape" -> Ampere -> **VM.Standard.A1.Flex**
   - OCPU: **2**, Memory: **12 GB** (safe within free tier)
   - Networking: keep default VCN (auto-create if first time)
   - Add SSH keys: upload your public key, OR let Oracle generate + download both keys
3. Click Create. Wait ~2 min for RUNNING.
4. Note the **Public IP** shown on instance detail page.

## Phase 3: SSH in and prep system
From Windows PowerShell (replace `<PUBLIC_IP>` and key path):
```powershell
ssh -i "C:\path\to\private-key.key" ubuntu@<PUBLIC_IP>
```

Once in, run on the VM:
```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Python + git + build essentials (same env as ubuntu-latest Actions)
sudo apt install -y python3 python3-pip git curl

# Verify
python3 --version   # expect 3.10+
pip3 --version
git --version
```

## Phase 4: Open outbound firewall (usually already open, but Oracle has strict ingress by default)
GitHub self-hosted runner uses outbound HTTPS only, so no ingress rules needed. Skip unless diagnostic.

## Phase 5: Install GitHub Actions runner
Still on the VM. Get the exact download URL + registration token from GitHub:

**Open browser:** https://github.com/smallta/ptt-stock-war-room/settings/actions/runners/new
- Pick **Linux / ARM64**
- Copy the "Download" + "Configure" commands shown on the page
- The token in the `config.sh` command is valid for ~1 hour

Then on the VM:
```bash
# Create runner directory
mkdir -p ~/actions-runner && cd ~/actions-runner

# Download (replace URL from GitHub page, version may differ)
curl -o actions-runner-linux-arm64.tar.gz -L \
  https://github.com/actions/runner/releases/download/vX.XXX.X/actions-runner-linux-arm64-X.XXX.X.tar.gz

# Extract
tar xzf ./actions-runner-linux-arm64.tar.gz

# Configure (use the exact command GitHub shows you, includes the token)
./config.sh --url https://github.com/smallta/ptt-stock-war-room --token <GITHUB_TOKEN_FROM_PAGE>
#   When prompted:
#   - Enter runner group: (just press Enter for default)
#   - Enter name: ptt-runner-oracle
#   - Enter additional labels: linux,arm64,oracle
#   - Enter work folder: (just press Enter for _work)
```

## Phase 6: Install as systemd service (auto-start on boot)
```bash
sudo ./svc.sh install ubuntu
sudo ./svc.sh start

# Verify
sudo ./svc.sh status
systemctl status actions.runner.smallta-ptt-stock-war-room.ptt-runner-oracle.service
```

Check on GitHub:
https://github.com/smallta/ptt-stock-war-room/settings/actions/runners
-> `ptt-runner-oracle` should show green "Idle".

## Phase 7: Modify workflow (I'll do this once runner is Idle)
Workflow change:
```yaml
jobs:
  crawl-and-deploy:
    runs-on: [self-hosted, linux, arm64]   # was: ubuntu-latest
```
I'll push this once you confirm runner is Idle.

## Phase 8: Smoke test via manual dispatch
1. On GitHub: Actions tab -> "PTT Stock War Room Auto Crawl & Deploy" -> "Run workflow" button
2. Watch Actions log: should start within seconds (vs hours on ubuntu-latest queue)
3. Full run ~3 min (crawl + analyze + commit back)

## Phase 9: Wait for next 21:47 TPE cron (first real verification)
Expect: commit lands 21:48-21:50 TPE (2-3 min delay), NOT next-day morning.
If delay >5 min: check runner logs
```bash
journalctl -u actions.runner.smallta-ptt-stock-war-room.ptt-runner-oracle.service -n 100
```

## Monitoring commands (from the VM anytime)
```bash
# Runner status
sudo ./svc.sh status

# Recent workflow runs
cd ~/actions-runner && ls -lt _diag/ | head -5

# System idle metrics
uptime
free -m
df -h
```

## If runner goes offline later
GitHub can't reach the VM. Common causes:
- Oracle VM stopped (free tier never auto-stops unless idle for 7+ days, but check)
- systemd service crashed: `sudo ./svc.sh start`
- VM rebooted: service auto-starts

## Reference secrets (already in GitHub repo, no need to re-add)
GEMINI_API_KEY / TELEGRAM_BOT_TOKEN / TELEGRAM_CHAT_ID are stored at GitHub repo level, runner inherits them from Actions env automatically.
