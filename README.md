## git_push (Termux Automation Tool)

**git_push** is a high-level shell automation script built for mobile-first developers. It serves as a secure bridge between local Termux development environments and remote GitHub repositories, utilizing a sophisticated three-stage escalation strategy.



---

### 🚀 Technical Capabilities

* **Environment-Aware Navigation**: Optimized for the Termux home directory (`~/`) to maintain a secure, isolated development environment.
* **Identity Mapping**: Prompts for Username and Repository at runtime, allowing for dynamic deployment across multiple accounts.
* **Escalation Logic**: 
    1. **Standard**: Clean sync.
    2. **Rebase**: Automated conflict resolution.
    3. **Force**: Final state enforcement.
* **Integrity Enforcement**: Mandatory descriptive commits to ensure version history quality.

---

### 🛠️ Operational Workflow

1. **Path Resolution**: Directs the shell into the private Termux `/home` directory.
2. **Setup**: Automatically initializes Git and rebinds the remote SSH origin if needed.
3. **Commit**: Bundles all local changes with professional intent-based messaging.
4. **Push**: Executes the escalation cycle until deployment is verified.



---

### 🔭 Future Scope & Roadmap

This project is the foundation for a larger mobile-based DevSecOps toolkit. Planned features include:

* **SSH Key Rotation**: Automated generation and rotation of SSH keys for enhanced repository security.
* **Multi-Account Vault**: Encrypted storage for multiple GitHub identities to switch between professional and personal projects.
* **Pre-Push Security Audit**: Integration with Python-based auditors (like my Code Auditor project) to scan code for vulnerabilities/secrets before it is pushed to the cloud.
* **Webhook Integration**: Real-time notifications via Discord or Telegram upon successful deployment.

---

### Setup in Termux

1. Save as `git_push.sh`.
2. `chmod +x git_push.sh`
3. `mv git_push.sh /data/data/com.termux/files/usr/bin/git_push`
4. Run: `git_push`

---

### License
MIT License - 2026 Dhansika (dhansikarcs-cs)
