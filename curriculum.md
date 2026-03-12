# Security Course Curriculum
### Three Tracks · Beginner → Intermediate → Advanced

---

## 🟢 BEGINNER TRACK — Security Fundamentals to Product Security

**Target:** Career switchers, developers new to security, students entering the field
**Duration:** 8 weeks · ~3 hours/week
**Goal:** Build practical security thinking that maps directly to real product security roles

---

### Module 1 — How Attackers Think (Week 1)
**Theme:** Offense-first mindset before defense

- What is threat modeling? Why does it matter?
- The CIA Triad — not just a definition, but applied thinking
- Attack surfaces: what is exposed and why
- Reconnaissance: how attackers find targets (OSINT basics)

**🛠 Practical Demo:**
- Use Shodan and Google Dorks to find publicly exposed information about a fictional company
- Map an attack surface from nothing but a company name

---

### Module 2 — Web Security Essentials (Week 2–3)
**Theme:** The web is where most attacks happen

- How HTTP works — headers, cookies, sessions explained simply
- OWASP Top 10: the real-world playbook
- Cross-Site Scripting (XSS) — what it is, how it's exploited
- SQL Injection — why trusting user input is dangerous
- Authentication vs. Authorization — where most apps fail

**🛠 Practical Demos:**
- Use DVWA (Damn Vulnerable Web App) to run your first XSS attack
- Exploit a basic SQL injection in a sandbox environment
- Break a broken access control scenario (IDOR demo)

---

### Module 3 — Network Security Basics (Week 4)
**Theme:** Understanding what travels across the wire

- TCP/IP fundamentals for security people
- DNS, TLS, and why they matter
- Common network attacks: MITM, DNS spoofing, port scanning
- Firewalls, VPNs, and network segmentation (conceptual)

**🛠 Practical Demo:**
- Use Wireshark to capture and inspect HTTP vs. HTTPS traffic
- Run an nmap scan on a lab network to discover open ports and services

---

### Module 4 — Secure Coding Principles (Week 5)
**Theme:** Security starts at the keyboard

- Input validation and output encoding
- Secrets management — no hardcoded credentials
- Dependency security: why your packages can get you hacked
- The principle of least privilege in code

**🛠 Practical Demo:**
- Scan a sample Node.js/Python app with `npm audit` / `pip-audit`
- Use Semgrep (free tier) to find security bugs in open-source code
- Identify a hardcoded secret in a GitHub repo using `trufflehog`

---

### Module 5 — Identity & Access Management (Week 6)
**Theme:** Who are you, and what can you do?

- Authentication methods: passwords, MFA, SSO, OAuth 2.0
- JWT tokens: structure, common misconfigurations
- Role-Based Access Control (RBAC) explained with real examples
- Common IAM misconfigurations that lead to breaches

**🛠 Practical Demo:**
- Decode and tamper with a JWT using jwt.io
- Walk through a real CVE involving broken OAuth flow
- Set up MFA on a test application

---

### Module 6 — Security in the SDLC (Week 7)
**Theme:** From code to production — where security lives

- What is a Secure SDLC (SSDLC)?
- Threat modeling a simple feature (using STRIDE)
- Security code review basics
- Bug bounty programs: how to read a scope and find low-hanging fruit

**🛠 Practical Demo:**
- Run a STRIDE threat model on a simple login feature
- Perform a beginner-level security review of a small open-source PR
- Explore HackerOne Hacktivity to see real public bug reports

---

### Module 7 — Introduction to Product Security (Week 8)
**Theme:** Connecting everything to the job

- What does a product security engineer actually do?
- Security reviews, penetration testing scoping, and working with developers
- Writing security requirements and acceptance criteria
- Building a security portfolio (your first bug report write-up)

**🛠 Practical Demo:**
- Write a mock vulnerability report for a bug found earlier in the course
- Review a real-world bug bounty disclosure and break down the components
- Set up a personal lab environment (TryHackMe or HackTheBox beginner rooms)

**📦 Capstone Project:** End-to-end security assessment of a vulnerable web application — document findings, write a report, and present remediation recommendations.

---
---

## 🟡 INTERMEDIATE TRACK — Supply Chain Security

**Target:** Security professionals, developers with 1–3 years experience, AppSec practitioners
**Duration:** 10 weeks · ~4 hours/week
**Goal:** Deep understanding of software supply chain threats with hands-on attack and defense exercises

---

### Module 1 — The Supply Chain Threat Landscape (Week 1)
**Theme:** Why this is the most dangerous attack vector right now

- What is the software supply chain? A systems view
- Anatomy of major supply chain attacks: SolarWinds, XZ Utils, Log4Shell, 3CX
- Attack vectors: dependency confusion, typosquatting, CI/CD compromise, insider threats
- The SLSA framework: Supply Chain Levels for Software Artifacts
- NIST SP 800-161 and executive order 14028 — policy context

---

### Module 2 — Dependency & Package Security (Week 2–3)
**Theme:** Your dependencies are code you didn't write

- How package registries work (npm, PyPI, Maven, RubyGems)
- Dependency confusion attacks — the mechanics
- Typosquatting and malicious package injection
- Transitive dependencies: the hidden attack surface
- SBOMs (Software Bill of Materials) — generating, reading, and using them

**🛠 Hands-On Exercises:**
- Generate a full SBOM for a real-world open-source project using Syft
- Use Grype to scan for known CVEs in a containerized application
- Simulate a dependency confusion attack in an isolated lab environment
- Compare SBOM outputs across SPDX and CycloneDX formats

---

### Module 3 — CI/CD Pipeline Security (Week 4–5)
**Theme:** Your build system is part of your attack surface

- The pipeline as an attack vector: build poisoning
- GitHub Actions security: secret exposure, third-party actions, self-hosted runners
- Jenkins, GitLab CI/CD common misconfigurations
- Artifact integrity: signing builds with Sigstore/Cosign
- Provenance and attestations

**🛠 Hands-On Exercises:**
- Audit a vulnerable GitHub Actions workflow for secret exposure and injection flaws
- Set up Cosign to sign a container image and verify its signature
- Use StepSecurity's Harden-Runner to detect malicious GitHub Actions behavior
- Build a secure pipeline with pinned action hashes and minimal permissions

---

### Module 4 — Container & Infrastructure Supply Chain (Week 6)
**Theme:** From base image to runtime — every layer matters

- Container image supply chain: base images, layers, and trust
- Dockerfile security best practices
- Registry security and image signing
- Infrastructure-as-code supply chain risks (Terraform modules, Helm charts)
- Kubernetes supply chain threats

**🛠 Hands-On Exercises:**
- Scan a Docker image with Trivy and triage findings
- Inspect an image's layers using `dive` to find secrets and oversized layers
- Sign and verify a container image using Notary/Cosign
- Review a malicious Terraform module from a community registry scenario

---

### Module 5 — Open Source Risk Management (Week 7)
**Theme:** How to evaluate and govern what you bring in

- Evaluating open source health: maintainers, commit activity, CVE history
- OpenSSF Scorecard: automated security assessment
- License risk alongside security risk
- Vendor/third-party software assessments
- Creating an internal policy for open source intake

**🛠 Hands-On Exercises:**
- Run OpenSSF Scorecard on 5 real open-source dependencies
- Use deps.dev and OSV.dev to research vulnerability history of a package
- Draft an open source intake policy for a fictional company
- Compare security posture of two competing libraries for the same function

---

### Module 6 — Threat Modeling for Supply Chains (Week 8)
**Theme:** Applying structured thinking to supply chain risk

- Supply chain-specific threat models
- Data flow diagrams for software pipelines
- STRIDE applied to CI/CD, registries, and dependencies
- Attack trees for supply chain scenarios

**🛠 Hands-On Exercises:**
- Build a threat model for a sample microservices application's CI/CD pipeline
- Use OWASP Threat Dragon to document and visualize threats
- Identify and prioritize the top 5 risks in a given pipeline architecture

---

### Module 7 — Detection & Response for Supply Chain Incidents (Week 9)
**Theme:** When prevention fails — how do you know and what do you do?

- Indicators of compromise in supply chain attacks
- Log analysis for CI/CD and registry events
- Incident response playbooks for compromised dependencies
- Case study: Responding to a malicious npm package in production

**🛠 Hands-On Exercises:**
- Analyze mock CI/CD logs to identify signs of pipeline compromise
- Run a tabletop exercise: your most popular internal library is compromised
- Write an incident response runbook for a supply chain breach scenario

---

### Module 8 — Compliance, Governance & Industry Standards (Week 10)
**Theme:** Operating within regulatory and organizational frameworks

- EO 14028 and its implications for software producers
- SSDF (Secure Software Development Framework)
- FedRAMP and SBOM requirements
- Building an internal supply chain security program
- Communicating supply chain risk to leadership

**📦 Capstone Project:** Full supply chain security audit of a real open-source project — SBOM generation, dependency vulnerability analysis, CI/CD pipeline review, and a written risk report with remediation priorities.

---
---

## 🔴 ADVANCED TRACK — AI Security

**Target:** Senior security professionals, ML engineers, red teamers, AppSec leads
**Duration:** 10 weeks · ~5 hours/week
**Goal:** Practical offensive and defensive skills across the full AI/ML attack surface

---

### Module 1 — AI Attack Surface Overview (Week 1)
**Theme:** What's actually different about securing AI systems

- The AI/ML system anatomy: training pipeline, model, inference API, application layer
- Where traditional security ends and AI-specific threats begin
- OWASP Top 10 for LLM Applications (hands-on mapping)
- MITRE ATLAS: the ATT&CK framework for ML
- Threat modeling an AI product (walkthrough of a real architecture)

**🛠 Lab:** Map MITRE ATLAS techniques to a production LLM application architecture

---

### Module 2 — Prompt Injection Attacks & Defenses (Week 2)
**Theme:** The #1 threat class in LLM applications

- Direct vs. indirect prompt injection
- Jailbreaks: techniques, patterns, and why they keep working
- Prompt injection in agentic systems (tool use, code execution, browsing)
- Real-world prompt injection CVEs and incidents
- Defense strategies: input validation, output filtering, sandboxing, privilege separation

**🛠 Labs:**
- Execute 10 classified prompt injection techniques against a deployed test LLM app
- Exploit an indirect prompt injection via a malicious document in a RAG pipeline
- Build a prompt injection detection filter using a secondary LLM as a guard
- Attack and then harden an LLM agent with tool-calling capabilities

---

### Module 3 — LLM Data & Training Attacks (Week 3)
**Theme:** Attacking the model before it's even deployed

- Data poisoning: how training data gets weaponized
- Backdoor attacks: hidden triggers in model behavior
- Training data extraction: pulling private data from a model
- Membership inference attacks: did this data train the model?
- Model supply chain: downloading compromised weights from HuggingFace

**🛠 Labs:**
- Demonstrate training data extraction against a fine-tuned GPT-2 model
- Use the PickleScan tool to detect malicious serialized model files
- Analyze a known malicious HuggingFace model upload case study
- Perform a membership inference attack against a small local model

---

### Module 4 — Adversarial Machine Learning (Week 4)
**Theme:** Breaking model predictions in the real world

- Evasion attacks: adversarial examples in image and text classification
- Transferability: why adversarial examples work across models
- Physical-world adversarial attacks (autonomous vehicles, biometrics)
- Adversarial robustness evaluation tools

**🛠 Labs:**
- Generate adversarial examples using the Adversarial Robustness Toolbox (ART)
- Craft a text adversarial example to bypass a content moderation classifier
- Evaluate a production image model's robustness under white-box and black-box attacks

---

### Module 5 — RAG & Agentic System Security (Week 5)
**Theme:** The new attack surface: memory, tools, and autonomy

- RAG architecture security: vector database poisoning, document injection
- Agentic system threat model: multi-step task execution risks
- Tool use exploitation: code execution, file access, API call abuse
- Memory and context window attacks
- Multi-agent trust and privilege escalation

**🛠 Labs:**
- Inject a malicious document into a RAG pipeline to hijack model responses
- Exploit a tool-calling agent to achieve unauthorized file system access
- Build and attack a simple multi-agent workflow with privilege boundaries
- Implement defense: input/output guardrails using NeMo Guardrails or Guardrails AI

---

### Module 6 — LLM API & Infrastructure Security (Week 6)
**Theme:** Traditional AppSec meets AI infrastructure

- API security for LLM endpoints: rate limiting, authentication, prompt logging
- Model inference infrastructure: GPU cluster exposure, model serving frameworks
- LLM-specific vulnerabilities: token smuggling, context window flooding, model DoS
- Secrets and sensitive data in prompts and completions
- Multi-tenancy risks in shared LLM infrastructure

**🛠 Labs:**
- Fuzz an LLM API endpoint for injection, information disclosure, and DoS vectors
- Audit a LangChain/LlamaIndex application for security misconfigurations
- Implement API-layer security controls: rate limiting, PII detection, logging

---

### Module 7 — AI Red Teaming (Week 7–8)
**Theme:** Structured offensive evaluation of AI systems

- What is AI red teaming? How it differs from traditional pentesting
- Red team methodologies for LLMs (Microsoft, NIST, Anthropic approaches)
- Automated red teaming with tools: Garak, PyRIT, PromptBench
- Constructing a red team report for an AI product
- Responsible disclosure for AI vulnerabilities

**🛠 Labs:**
- Run a full Garak evaluation against a local LLM (Ollama) and triage findings
- Execute a structured red team engagement against a sample chatbot application
- Use PyRIT (Python Risk Identification Toolkit) to automate multi-turn jailbreak attempts
- Write a professional AI red team report with severity ratings

---

### Module 8 — AI Security in the Enterprise (Week 9)
**Theme:** Building and operating AI security programs

- AI risk frameworks: NIST AI RMF, ISO 42001
- Security review process for AI features (threat model template)
- Securing the AI development lifecycle (AI SDLC)
- Vendor AI security assessments: what to ask your LLM provider
- AI incident response: detection, containment, and lessons learned

**🛠 Labs:**
- Build an AI feature threat model using a structured template
- Draft a vendor security questionnaire for a third-party LLM API
- Tabletop exercise: respond to a prompt injection attack in a customer-facing product

---

### Module 9 — Emerging Threats & Research Frontiers (Week 10)
**Theme:** Staying ahead of what's coming

- Multi-modal attacks (vision + language)
- AI-powered offensive security: LLMs writing exploits, fuzzing code, social engineering
- Model extraction and IP theft
- Regulatory landscape: EU AI Act, NIST AI RMF updates
- How to read and operationalize AI security research papers

**🛠 Labs:**
- Reproduce a recent AI security research finding from a 2024/2025 paper
- Evaluate a real-world AI product against the OWASP LLM Top 10

**📦 Capstone Project:** End-to-end red team engagement of a complete LLM application — threat model, attack execution across all covered vectors, findings report with CVSS-equivalent severity ratings, and a remediation roadmap.

---

## Certification Path

| Track | Completion | Capstone | Certificate |
|---|---|---|---|
| Security Fundamentals | All modules | Vulnerability report | Foundation in Product Security |
| Supply Chain Security | All modules | Full audit report | Supply Chain Security Specialist |
| AI Security | All modules | Red team report | AI Security Practitioner |

---

*Curriculum version 1.0 — March 2026*
