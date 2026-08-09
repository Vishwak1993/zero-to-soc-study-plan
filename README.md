# 🛡️ Zero to SOC — The 90-Day Study Plan

![Certs](https://img.shields.io/badge/Certs-Security%2B%20·%20ISC2%20CC%20·%20BTL1-22d3ee)
![Timeline](https://img.shields.io/badge/Timeline-90%20Days-2563eb)
![Cost](https://img.shields.io/badge/Price-Free-10b981)
![PRs](https://img.shields.io/badge/PRs-Welcome-orange)

> **A certification never gets you hired by itself. It gets you the interview. Your home lab closes it.**

The complete, free roadmap from **zero experience → interview-ready SOC analyst** in 12 weeks: three certifications that actually move hiring managers, plus two portfolio projects that prove you can do the job.

📥 **[Download the styled PDF version](./zero-to-soc-90-day-study-plan.pdf)** · 🎥 **[Watch the video](https://youtube.com/shorts/qtslKGi9its?feature=share)** · 📺 **[Subscribe to Zero to SOC](https://www.youtube.com/@ZeroToSOCOfficial)**

---

## 📋 The Plan at a Glance

| Phase | Weeks | Focus | Milestone |
|-------|-------|-------|-----------|
| **1** | 1–6 | CompTIA Security+ (SY0-701) | ✅ Security+ passed |
| **2** | 7–8 | ISC2 Certified in Cybersecurity + start home lab | ✅ CC passed, lab running |
| **3** | 9–12 | Blue Team Level 1 + finish both projects | ✅ BTL1 passed, portfolio live |

**Time budget:** 2–3 hrs on weekdays, 4–5 hrs on weekends (~20 hrs/week). Only have half that? Double the timeline — the order stays the same.

---

## 🎯 Why These Three Certs

Most cybersecurity certifications cost you hundreds without opening a single door. These three actually move hiring:

| # | Cert | Why | Cost | 
|---|------|-----|------|
| 1 | **CompTIA Security+ (SY0-701)** | Clears the automated resume filter that rejects you before a human reads the page. Listed on most entry-level postings. | ~$400 |
| 2 | **ISC2 Certified in Cybersecurity (CC)** | The cheapest real credential — proves fundamentals without a line of code. Exam is often free via ISC2's entry-level program (check current status). | Free–$50 |
| 3 | **Blue Team Level 1 (BTL1)** | Hands-on analyst cert covering alert triage, phishing analysis, SIEM, and incident response. The closest thing to a SOC job simulation. | ~$500 |

> 💸 **Budget tight?** Do Security+ and CC, then replace BTL1 with the free TryHackMe SOC Level 1 path plus stronger projects. Proof of skill matters more than the badge.

---

## 📅 Phase 1 — Security+ (Weeks 1–6)

**Resources**
- [Professor Messer's free SY0-701 course](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/) (YouTube)
- Messer's course notes *or* one study guide (Sybex or Dion) — one book, not three
- Jason Dion or Professor Messer **practice exams** — the highest-ROI spend of the whole plan

**Week-by-week**

| Week | Focus |
|------|-------|
| 1 | **Domain 1 — General Security Concepts.** CIA triad, controls, zero trust, crypto basics. Start an Anki deck for every acronym *as you go*. |
| 2 | **Domain 2 — Threats, Vulnerabilities & Mitigations.** Threat actors, attack types, malware, social engineering. Overlaps most with real SOC work — go slow. |
| 3 | **Domain 3 — Security Architecture.** Network security, cloud, segmentation. New to networking? Add Messer's Network+ videos on ports/protocols — basics only. |
| 4 | **Domain 4 — Security Operations.** Logging, monitoring, IR, forensics basics. This is your future job description. |
| 5 | **Domain 5 — GRC** + first full practice exam. Under 80%? List your weak topics. |
| 6 | **Review + exam.** Daily practice exams, re-watch weak topics at 1.5×. **Book the exam for the end of this week in Week 1** — a scheduled date keeps the plan on track. |

**Pass target:** 750/900. Consistent 80%+ on practice exams = ready.

---

## 📅 Phase 2 — ISC2 CC (Weeks 7–8)

~70% of CC is Security+ review — that's exactly why it comes second. Minimal new studying, second credential on the resume.

- **Week 7:** Enroll with [ISC2](https://www.isc2.org/certifications/cc) (check if the free entry-level exam offer is still running). Work through the official self-paced course or a free CC crash course on YouTube. Focus on ISC2-specific terminology.
- **Week 8:** Official practice assessment → review gaps → sit the exam.

> 🔧 **Also in Weeks 7–8:** start [Project #1](#-project-1--mini-soc-home-lab) below. The CC study load is light — use the spare hours to get your lab running.

---

## 📅 Phase 3 — BTL1 + Projects (Weeks 9–12)

BTL1 is a **practical exam** — a 24-hour incident investigation, not multiple choice. The included [Security Blue Team](https://www.securityblue.team/) course covers phishing analysis, threat intel, digital forensics, SIEM, and incident response.

- **Week 9:** Phishing analysis + threat intel modules. Do every lab twice.
- **Week 10:** Digital forensics + SIEM modules — your home lab pays off here.
- **Week 11:** Incident response module + finish both projects. Run the practice investigation scenarios.
- **Week 12:** Sit BTL1. Write up both projects, update resume + LinkedIn the same week.

**Free supplements:** [TryHackMe SOC Level 1](https://tryhackme.com/path/outline/soclevel1) · [Blue Team Labs Online](https://blueteamlabs.online/) free tier · [CyberDefenders](https://cyberdefenders.org/) free challenges

---

## 🧪 The Two Projects That Close the Interview

Each project becomes a **written case study** — not just a thing that exists on your laptop.

### 🖥️ Project #1 — Mini SOC Home Lab
*(start Week 7)*

1. Install VirtualBox or VMware (free)
2. Two VMs: a **Windows 10/11 target** + an **Ubuntu VM running a free SIEM** ([Wazuh](https://wazuh.com/) or [Elastic Security](https://www.elastic.co/security))
3. Ship Windows event logs + Sysmon logs into the SIEM
4. Generate suspicious activity: failed logins, a PowerShell download cradle from [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)'s safe tests, new user creation
5. Write **3–5 detection rules** and screenshot each alert firing

**📦 Deliverable:** A GitHub repo with your architecture diagram, setup steps, each detection rule, and screenshots of alerts triggering.

### 📧 Project #2 — Phishing Email Investigation Reports
*(start Week 9)*

1. Grab sanitized phishing samples ([PhishTank](https://phishtank.org/), or BTL1's phishing module samples)
2. Analyze headers, sender infrastructure, URLs, and attachments with free tools: [VirusTotal](https://www.virustotal.com/) · [URLScan.io](https://urlscan.io/) · [MXToolbox](https://mxtoolbox.com/) · [CyberChef](https://gchq.github.io/CyberChef/)
3. Write full incident reports the way a SOC analyst would: summary, IOCs, analysis steps, verdict, recommended actions

**📦 Deliverable:** 2–3 polished PDF reports in the same repo. Some interviewers hand you almost exactly this exercise as a take-home.

---

## 🔁 Weekly Rhythm (all 12 weeks)

| When | What |
|------|------|
| Mon–Fri | 2–3 hrs study: videos + notes + flashcards |
| Saturday | 3 hrs labs/projects + 1 hr practice questions |
| Sunday | 2 hrs flashcard review + plan next week |
| **Daily** | **15 min Anki — non-negotiable.** Acronyms and port numbers win exams. |

---

## ✅ Milestone Checklist

- [ ] **Week 1:** Study environment set up, Anki deck started, Security+ exam **booked**
- [ ] **Week 5:** First full practice exam taken and scored
- [ ] **Week 6:** 🏆 **Security+ passed**
- [ ] **Week 7:** Home lab VMs running, logs flowing into SIEM
- [ ] **Week 8:** 🏆 **ISC2 CC passed**
- [ ] **Week 9:** First phishing report drafted
- [ ] **Week 11:** Both projects finished and pushed to GitHub
- [ ] **Week 12:** 🏆 **BTL1 passed** — resume + LinkedIn updated with all three certs and project links

*(Fork this repo and check these off as you go — it doubles as public proof you followed through.)*

---

## 🚀 After Day 90 — Converting It Into Interviews

1. **Resume:** Certs at the top, then a "Projects" section with one line each linking to GitHub. Make the filter-passing keywords visible: *Security+, SIEM, incident response, phishing analysis, alert triage*.
2. **LinkedIn:** Add all three certs with credential IDs. Post a short writeup of your home lab — hiring managers genuinely notice these posts.
3. **Apply in volume:** Search all four titles — *SOC Analyst, Security Analyst, Cyber Defense Analyst, Information Security Analyst*. Apply even at a 60% requirement match; entry-level postings are wish lists.
4. **Interview prep:** Be ready to walk through your home lab out loud, explain end-to-end phishing alert triage, and answer "what happens when you type a URL into a browser" — the three most common entry-level screens.

---

## 📁 What's in This Repo

```
├── README.md                              ← you are here (full plan)
└── zero-to-soc-90-day-study-plan.pdf      ← styled, printable PDF version
```

## ⭐ Found This Useful?

- **Star this repo** so others can find it
- **Fork it** and track your own 90 days with the checklist
- **[Subscribe to Zero to SOC](https://www.youtube.com/@ZeroToSOCOfficial)** — no fluff, just what gets you hired

---

*Costs and free-exam offers change — verify current pricing at [comptia.org](https://www.comptia.org), [isc2.org](https://www.isc2.org), and [securityblue.team](https://www.securityblue.team) before you budget. This plan is free to share with attribution.*
