# Tetragon on RHEL 10: A Junior's First Impression

> **"From Rocket Emojis 🚀 to System Lockouts 🔒: An 8-hour crash course on eBPF limits, race conditions, and OS security trade-offs."**

## 💡 Inspiration
I am a Junior Network Engineer based in Taiwan with only **10 days of Linux experience**. To be honest, the "Kernel" used to scare me. I thought if I touched it, I would break the production server.

As a non-CS major, physical hackathons felt intimidating, so this online event was my perfect chance to step out of my comfort zone. I chose the "Hard Mode": instead of using the standard Docker quickstart on Ubuntu, I challenged myself to deploy **Cilium Tetragon** on the bleeding-edge **Red Hat Enterprise Linux (RHEL) 10 Beta**.

My goal was simple: **Can a beginner build a Kernel-Level Firewall in 8 hours?**

## ⚙️ What it does
This project is a field report on attempting to transition from **Observability** to **Enforcement** using eBPF.

1.  **Observability (The CCTV):** Successfully monitors sensitive file access (`/etc/passwd`) using `kprobes` on the `sys_openat` syscall.
2.  **Enforcement (The Guard):** Attempts to block access using `Sigkill` (process termination) and `Syscall Override` (error injection).
3.  **The Stress Test:** Validates the effectiveness of these policies against **"Race Conditions"** and **"Enterprise Security Constraints."**

## 🔧 How I built it
* **Environment:** Red Hat Enterprise Linux 10 Beta (VM).
* **Core Tool:** Cilium Tetragon v1.6.0 (Standalone Binary, no K8s).
* **Mechanism:** Custom YAML `TracingPolicies` hooking into kernel functions.
* **Workflow:**
    * **Step 1:** Defined a policy to `Post` events when `/etc/passwd` is accessed.
    * **Step 2:** Escalated the policy to `Sigkill` the process.
    * **Step 3:** Attempted to use `Override` to return `EACCES` (-13 Permission Denied) directly from the kernel.

## 🚧 Challenges I ran into
My journey wasn't smooth. I hit three major walls:

1.  **The Race Condition (The Leak):** My first `Sigkill` policy failed to protect data confidentiality. For very fast processes like `cat`, the file content printed out on the screen *before* the "Killed" message appeared. I learned that reactive defense has a physical speed limit.
2.  **The Lockout (Collateral Damage):** When the policy worked, it worked *too* well. It killed `ls`, `sudo`, and `ps` because they all read `/etc/passwd` to verify user IDs. I effectively **locked myself out** of the server and had to hard-reboot to recover.
3.  **The Wall (Kernel Lockdown):** When I tried the advanced `Syscall Override` for a perfect block, I got a `Helper not available` error. I discovered that RHEL 10's **Secure Boot** enables **Kernel Lockdown [Integrity]**, which actively forbids eBPF programs from modifying syscalls to prevent Rootkits.

## 🏆 Accomplishments that I'm proud of
I didn't build a perfect firewall, but I successfully validated the **trade-offs of eBPF enforcement** in a hardened Enterprise environment. I went from fearing the kernel to interacting with it directly in less than a day.

## 🧠 What I learned
* **Security is a Trade-off:** `Sigkill` is fast but messy (race conditions); `Override` is clean but often blocked by the OS (lockdown).
* **Context Matters:** You can't just block a file path; you need to filter by binary or user, otherwise you kill innocent tools like `ls`.
* **Linux Internals:** I learned *why* `ls` reads `/etc/passwd` (the "phone book" concept) the hard way—by killing it.

---

## 🛠️ How to Reproduce My Experiment

If you want to experience the "Lockout" or the "Lockdown" yourself, here are the steps:

### 1. Install Tetragon (Standalone)
```bash
# Download and install Tetragon binary
export TETRAGON_VERSION="v1.6.0"
curl -LO "[https://github.com/cilium/tetragon/releases/download/$](https://github.com/cilium/tetragon/releases/download/$){TETRAGON_VERSION}/tetragon-${TETRAGON_VERSION}-amd64.tar.gz"
tar -xvf tetragon-${TETRAGON_VERSION}-amd64.tar.gz
cd tetragon-${TETRAGON_VERSION}-amd64
./install.sh

# Start the Server
sudo /usr/local/bin/tetragon