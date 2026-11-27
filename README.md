```markdown
<div align="center">

# 🛡️ CipherGuard — Password Strength & Breach-Pattern Analyzer

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Security](https://img.shields.io/badge/Crypto-CSPRNG%20(%60secrets%60)-10B981?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-0F172A?style=for-the-badge)

Evaluate password resilience using **Shannon entropy**, **structural pattern heuristics**, and **local breach-pattern lookups**—plus generate stronger credentials with Python's `secrets` module.

<p>
  <a href="#-features"><b>Features</b></a> •
  <a href="#-quick-start"><b>Quick Start</b></a> •
  <a href="#-interactive-deep-dives"><b>How It Works</b></a> •
  <a href="#-project-architecture"><b>Architecture</b></a>
</p>

<a href="https://github.com/nagamithiran02/password-entropy-analyzer">
  <img src="https://raw.githubusercontent.com/nagamithiran02/password-entropy-analyzer/main/Recording%202026-11-23%20161416.gif" alt="CipherGuard Interactive Demo" width="680" />
</a>

</div>

---

## 🚀 Features

| Capability | What It Does | Why It Matters |
| :--- | :--- | :--- |
| **Shannon Entropy Scoring** | Computes unpredictability via $E = L \times \log_2(R)$ | Quantifies brute-force search space in bits |
| **Pattern Heuristics** | Flags repetition (`aaa`), keyboard walks (`qwerty`, `12345`), and predictable shapes | Catches habits pure length checks miss |
| **Local Blacklist Check** | Runs $O(1)$ set lookups against `common_passwords.txt` | Immediately spots exposed or cliché passwords |
| **Secure Generator** | Builds strong passwords and passphrases using `secrets` | Avoids predictable `random` module output |

---

## ⚡ Quick Start

1. **Enter the project folder**
   ```bash
   cd password-entropy-analyzer

```

2. **Run the CLI or Web App**
```bash
python main.py

```


```bash
streamlit run app.py

```


*(Uses Python 3.x standard libraries—`math`, `string`, `os`, `secrets`—for core engine logic.)*

---

## 🔍 Interactive Deep Dives

* **$L$** = total character length of the candidate password.
* **$R$** = size of the active character pool (lowercase, uppercase, digits, symbols).
* **Takeaway:** Increasing pool diversity ($R$) and length ($L$) expands the keyspace exponentially, making offline guessing far slower.

* **Structural checks** look for repeated sequences and common row/column keyboard walks rather than treating every character as independent.
* **Blacklist matching** checks credentials against `common_passwords.txt` using a hash set for fast $O(1)$ average lookup time.

* Python's standard `random` module is a pseudo-random generator designed for simulation, not security.
* `secrets` draws from the operating system's cryptographic randomness source (CSPRNG), making generated passwords and passphrases far harder to predict.

---

## 🛠️ Project Architecture

```text
password-entropy-analyzer/
│
├── main.py                # Interactive CLI menu and user loops
├── app.py                 # Streamlit interface for visual testing
├── analyzer.py            # Entropy math, pattern heuristics, and blacklist checks
├── generator.py           # CSPRNG password and passphrase generation
├── common_passwords.txt   # Local weak/leaked password list
└── Recording 2026-11-23 161416.gif

```

---

## ⚠️ Scope & Responsible Use

* Built for **educational security analysis, strength estimation, and credential generation** on your own test inputs.
* Entropy scores estimate theoretical keyspace size—real-world cracking resistance also depends on hashing algorithms (such as Argon2id or bcrypt), rate limiting, and breach exposure.

```

If you want to customize any of the collapsible panels—such as adding sample CLI output, entropy rating thresholds, or passphrase examples—tell me which section to expand next.

```
