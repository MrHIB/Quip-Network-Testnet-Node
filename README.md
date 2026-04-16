# 🖥️ Quip Network Testnet Node — Full Setup Guide

> A beginner-friendly guide to running a Quip Network testnet node on a VPS using Termius (SSH).

---

## 📋 Requirements

| Requirement | Details |
|------------|---------|
| VPS OS | Ubuntu 22.04 or 24.04 |
| RAM | Minimum 4GB |
| CPU | Minimum 2 cores |
| Storage | Minimum 20GB SSD |
| SSH Client | [Termius](https://termius.com) or any SSH client |
| Wallet | Any EVM wallet address (e.g. MetaMask) |

---

## 🚀 Step-by-Step Setup

### Step 1 — Connect to your VPS
Open Termius, connect via SSH to your VPS IP address using your credentials.

---

### Step 2 — Update the server
```bash
apt update && apt upgrade -y
```

---

### Step 3 — Install Docker
```bash
apt install docker.io docker-compose -y
```

---

### Step 4 — Clone the official Quip node repo
```bash
git clone https://gitlab.com/quip.network/nodes.quip.network.git
cd nodes.quip.network
```

---

### Step 5 — Set up the config file
```bash
cp data/config.cpu.toml data/config.toml
nano data/config.toml
```

Edit these two lines:
```toml
node_name = "YourName-0xYourWalletAddress"
secret = "any_random_unique_string"
```

> 💡 Use your real EVM wallet **address** (starting with `0x`) — NOT your private key. Your funds are safe.

Save and exit: `Ctrl+X` → `Y` → `Enter`

---

### Step 6 — Set up the environment file
```bash
cp env.example .env
nano .env
```

Add your email:
```
CERT_EMAIL=your@email.com
```

Save and exit: `Ctrl+X` → `Y` → `Enter`

---

### Step 7 — Start the node
```bash
docker-compose --profile cpu up -d
```

You should see:
```
Creating quip-cpu ... done
```

---

### Step 8 — Enable auto-updates
```bash
./cron.sh --install
```

---

### Step 9 — Check your node logs
```bash
docker-compose logs -f
```

Press `Ctrl+C` to stop watching logs. The node keeps running in the background.

---

## ✅ Healthy Node Log Example

When your node is working correctly, you'll see logs like:
```
INFO - Accepted block 98-c4c414c1 from gpu-1.carback
INFO - Accepted block 99-4dc92619 from gpu-1.carback
INFO - Applied 5 difficulty decay steps
INFO - Accepted block 100-7d43cc0c from gpu-1.carback
```

---

## ⚠️ Troubleshooting

### Node shows `Not connected to network, retrying in 60 seconds...`
Open port 20049 on your VPS firewall:
```bash
ufw allow 20049/udp
ufw allow 20049/tcp
```
Also open port `20049` in your hosting provider's firewall/security group panel.

### Repo already exists error when cloning
```bash
cd nodes.quip.network
```
Just navigate into the existing folder — no need to clone again.

---

## 🛠️ Useful Commands

```bash
# Check logs anytime
docker-compose logs -f --tail=20

# Stop the node
docker-compose down

# Restart the node
docker-compose --profile cpu up -d

# Check running containers
docker ps
```

---

## ❓ FAQ

**Can I use my main wallet address?**  
Yes! The config only uses your public wallet **address** as an identifier for rewards — never your private key. Your funds are completely safe.

**Does the node run 24/7?**  
Yes, once started with `-d` flag it runs in the background. The auto-update cron job also keeps it updated automatically.

**What port does the node use?**  
Port `20049` (UDP/TCP) by default.

---

## 🔗 Official Links

- 📖 [Quip Docs](https://quip.gitbook.io/docs/nodes/run-a-node-testnet)
- 🐙 [Node Repo (GitLab)](https://gitlab.com/quip.network/nodes.quip.network)
- 🌐 [Quip Network Website](https://quip.network)

---

## 📝 License

This guide is open source — feel free to share and improve it.

Follow me on X https://x.com/HIB_BTC
