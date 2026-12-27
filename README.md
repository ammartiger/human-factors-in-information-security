# Human Factors in Information Security (IS-376)

Course materials for **IS-376 — Human Factors in Information Security**, an undergraduate course taught by **Ammar Hassan** in the Department of Information Security, **Military College of Signals (MCS), National University of Sciences & Technology (NUST)**.

The course explores the human dimensions of cybersecurity — how human behavior, organizational culture, and socio-technical systems shape security effectiveness. It covers usability and security, privacy and consent, behavioral economics and decision-making under risk, authentication usability, phishing and social engineering, security warnings and risk communication, awareness training, access-control usability, government policy and surveillance, and the human factors of AI/ML security. Theory is paired with hands-on OSINT and red-team practicals.

- **Programme:** BE Information Security (BEIS) · class BEIS-3
- **Credit hours:** 3 (theory)
- **Prerequisite:** IS-201 — Introduction to Information Security
- **Instructor:** Ammar Hassan · `ammar.hassan@mcs.nust.edu.pk`
- **Delivered:** Fall 2025

> **Tip:** every file below is a clickable link — click to open or download it directly.

---

## Course learning outcomes

| # | Outcome | Bloom |
|---|---------|-------|
| CLO 1 | Comprehend human factors in socio-technical systems and their role in balancing business continuity with long-term information security | C-2 |
| CLO 2 | Analyze the links between behavioral economics, human factors, and maintaining a culture of information-security awareness in an organization | C-4 |
| CLO 3 | Develop and justify innovative solutions for promoting and managing the human-factor element of information security while balancing risks, costs, benefits and protection | C-6 |

See the full [course handout](course-handout.pdf) for the weekly plan, reading list, and policies.

---

## Lectures

| # | Lecture | Source | Slides |
|---|---------|--------|--------|
| 1 | Introduction to Human Factors — folk models, human error, the security-vs-usability dilemma | Original | [01-introduction-to-human-factors.pdf](lectures/01-introduction-to-human-factors.pdf) |
| 2 | Privacy, Consent & User Perceptions — privacy UX, consent fatigue, dark patterns, anonymity, Tor | CMU&nbsp;UPS † | [02-privacy.pdf](lectures/02-privacy.pdf) |
| 3 | Usable Privacy and Security — graphical passwords, secret questions, backup authentication | CMU&nbsp;UPS † | [03-usable-privacy-and-security.pdf](lectures/03-usable-privacy-and-security.pdf) |
| 4 | Usability and Design — defining usability, everyday usability, designing for accessibility | CMU&nbsp;UPS † | [04-usability-and-design.pdf](lectures/04-usability-and-design.pdf) |
| 5 | Human Factors in AI Security — hacking LLMs, prompt injection, adversarial ML | Original | [05-hacking-ai.pdf](lectures/05-hacking-ai.pdf) |
| 6 | Phishing & Social Engineering — how phishing works, security indicators, user training | Tufts&nbsp;COMP&nbsp;152 ‡ | [06-phishing.pdf](lectures/06-phishing.pdf) |
| 6a | Advanced Phishing Campaigns — from lure to compromise, a red-team perspective | Original | [06a-phishing-campaigns.pdf](lectures/06a-phishing-campaigns.pdf) |
| 6b | Security Awareness Training & Behavior Change — campaigns, PhishGuru, evaluating effectiveness | CMU&nbsp;UPS † | [06b-security-awareness-training.pdf](lectures/06b-security-awareness-training.pdf) |
| 7 | Access Control & Permission Management Usability — MAC/DAC/RBAC, policy authoring, home sharing | CMU&nbsp;UPS † | [07-access-control.pdf](lectures/07-access-control.pdf) |
| 8 | Security Warnings, Disclosures & Breach Notifications — risk communication, GDPR notifications | Tufts&nbsp;COMP&nbsp;152 ‡ | [08-breach-notifications.pdf](lectures/08-breach-notifications.pdf) |

**Attribution of lecture slides**

- **Original** — authored by Ammar Hassan for this course, released under the license below.
- **† CMU UPS** — adapted from **Prof. Lorrie Faith Cranor's** *Usable Privacy and Security* course at **Carnegie Mellon University**. These decks remain the work of their original author and are included here for educational use with attribution; they are **not** covered by this repository's license.
- **‡ Tufts COMP 152** — adapted from **Prof. Daniel Votipka's** *COMP 152: Human Factors in Security and Privacy* at **Tufts University** (some slides courtesy of **Adam Aviv**). These decks remain the work of their original authors and are included for educational use with attribution; they are **not** covered by this repository's license.

---

## Assignments

| # | Focus | CLO | File |
|---|-------|-----|------|
| 1 | Case study on privacy issues in socio-technical systems — present and analyze the human factors and business impact | CLO 1 | [assignment-1-case-study.pdf](assignments/assignment-1-case-study.pdf) |
| 2 | Advanced Wi-Fi OSINT — wireless reconnaissance tools, authorized site-survey data collection, and OUI-based vendor inference | CLO 2 | [assignment-2.pdf](assignments/assignment-2.pdf) |
| 3 | Phishing simulation with **GoPhish** — design a human-factor phishing campaign and analyze behavioral responses | CLO 2 | [assignment-3.pdf](assignments/assignment-3.pdf) |

---

## Quizzes

| # | Topic | CLO | File |
|---|-------|-----|------|
| 2 | Open-Source Intelligence (OSINT) investigation on public figures using only publicly available information | CLO 2 | [quiz-2.pdf](quizzes/quiz-2.pdf) |

---

## Project

A semester project in which each student develops and justifies a human-centered security solution, with a human-factor analysis and a security/usability trade-off evaluation.

| Item | CLO | File |
|------|-----|------|
| Project / viva evaluation brief | CLO 3 | [project-brief.pdf](project/project-brief.pdf) |

---

## Repository layout

```
.
├── course-handout.pdf          # outline, CLOs, weekly plan, reading list, policies
├── lectures/                   # 10 lecture decks (PDF)
├── assignments/                # 3 assignments
├── quizzes/                    # quiz brief
├── project/                    # project / viva brief
└── LICENSE
```

---

## License

The teaching materials **authored for this course by Ammar Hassan** — lectures marked *Original* (1, 5, 6a), the course handout, assignments, quiz, and project brief — are released under the
[Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](LICENSE) license —
free to share and adapt for non-commercial use with attribution.

Several lecture decks are **third-party teaching materials** adapted from the *Usable Privacy and Security* course at Carnegie Mellon University (Lorrie Faith Cranor) and from *COMP 152: Human Factors in Security and Privacy* at Tufts University (Daniel Votipka; slides courtesy of Adam Aviv), as noted in the lecture table above. Those decks, and any third-party figures, screenshots, and research results reproduced for illustration throughout, remain the property of their respective owners and are included here under fair use for education; they are **not** covered by the license above.

---

*Maintained by Ammar Hassan · [ammarhassan.me](https://ammarhassan.me)*
