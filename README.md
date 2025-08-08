# 🧹 Gensyn Node Cleanup — Step by Step

> **Goal:** To Delete or Clean Gensyn Node from your machine.

---

## ✅ Before You Start

* These steps will delete caches and `/root/rl-swarm`. Make sure you don’t need anything inside there.
* Run each step **manually**, in order.

---

## 1) Inspect current `screen` sessions

```bash
# See the session
screen -ls
```

---

## 2) Quit the `gensyn` screen session (no need to attach)

```bash
# Cleanly kill that session (no need to attach)
screen -S gensyn -X quit || true
```

---

## 3) Safely kill related processes

```bash
# Most direct (safe) kills
pkill -f run_rl_swarm.sh || true
pkill -f swarm_launcher.py || true
pkill -f "python.*/rl-swarm/.venv" || true
```

---

## 4) Deactivate any active virtual environment

```bash
deactivate 2>/dev/null || true
```

---

## 5) Remove the project directory

```bash
rm -rf /root/rl-swarm
```

---

## 6) Clear Hugging Face cache & credentials (if you logged in)

```bash
# Hugging Face cache/creds (if you logged in)
rm -rf ~/.cache/huggingface ~/.huggingface
```

---

## 7) Clear `pip` cache

```bash
# pip cache
rm -rf ~/.cache/pip
```

---

## (Optional) Remove Node.js if installed via `apt`

> Only if you intentionally want Node.js gone from this machine.

```bash
# If you installed Node via apt and want it gone (not required)
# apt remove -y nodejs && apt autoremove -y
```

---

## 🧪 Verify

* Re-run `screen -ls` — ensure no `gensyn` session remains.
* Optionally check that `/root/rl-swarm` is gone and caches were cleared.

---

---

*Created with care by **Satyam Jha***
