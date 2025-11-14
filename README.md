تمام جدًا — المعلومات دي كافية أحوّلها لك لملف README.md احترافي جاهز للرفع على GitHub.
هعملّهولِك بشكل منسّق، وواضح، ويبان إنك عاملاه كمشروع Security Lab.

لو عايزة أعدّله بعد كده أو أضيف صور قولي، لكن ده إصدار جاهز:

⸻

🛡️ Cybersecurity Lab Assignment — OSINT, Metadata Analysis & Phishing Simulation

Target Environment: OWASP Juice Shop (Local VM / Container)

📌 Overview

This project demonstrates hands-on security analysis using OSINT techniques, metadata extraction, and a simulated phishing workflow — all performed inside a safe lab environment.
The objective is to understand attacker techniques, evidence collection, and proper mitigation steps, while ensuring all testing remains fully isolated.

⸻

🚀 Objectives
	•	Perform simulated OSINT reconnaissance against a Juice Shop lab instance
	•	Extract metadata from lab PDFs to identify exposed system details
	•	Conduct a simulated phishing campaign using the SET toolkit
	•	Collect evidence, analyze findings, and provide mitigation recommendations
	•	Ensure all work is ethical and restricted to lab-only testing

⸻

📂 Project Structure

/report/            → Short written report (objective, actions, findings, mitigations)
/slides/            → Slide deck summarizing the exercise
/evidence/          → Screenshots (OSINT, metadata, phishing logs)
/README.md          → This file
/ethics/pledge.txt  → One-line signed ethics statement


⸻

🧪 Tasks Performed

1️⃣ Simulated OSINT (Maltego)
	•	Ran OSINT mapping against the local Juice Shop instance / test domains.
	•	Discovered example domains such as:
	•	juice-shop.lab
	•	mail.juice-shop.lab
	•	Implication examples:
	•	Identifies possible internal mail servers
	•	Shows potential admin or backend interfaces
	•	Helps attackers map the environment

📌 Screenshot stored in: /evidence/osint.png

⸻

2️⃣ Metadata Extraction (FOCA)
	•	Extracted metadata from 1–2 test PDF files inside the lab.
	•	Example fields discovered:
	•	DeviceName: PC-ITSupport01
	•	Author: Sara Ahmed
	•	Risks of exposed metadata:
	1.	Reveals internal device names → assists attacker lateral movement
	2.	Exposes usernames → used in phishing / credential attacks

📌 Screenshot stored in: /evidence/metadata.png

⸻

3️⃣ Simulated Phishing Campaign (SET Toolkit)
	•	Campaign Name: “IT Support”
	•	Email Copy: “System update — sign in to confirm update.”
	•	Target accounts: test-only → test1@juice.local, etc.
	•	Linked to a local fake login page inside the lab environment.
	•	Mail captured using MailHog / Ethereal to ensure:
	•	No real outbound emails sent
	•	All mail stays inside the lab

✔️ Output Collected
	•	Number of users who opened the message
	•	Number who submitted test/dummy credentials
	•	Logs + dashboard exported

📌 Screenshot stored in: /evidence/phishing.png

⸻

🔒 Ethical Notice

All testing was performed strictly inside a controlled lab environment.
No real systems, domains, or users were targeted.

⸻

🛠️ Tools Used
	•	OWASP Juice Shop
	•	Maltego (Simulated OSINT)
	•	FOCA (Metadata Extraction)
	•	SET Toolkit (Social Engineering Toolkit)
	•	MailHog / Ethereal / Local logging
	•	VM / Docker environments

⸻

🛡️ Mitigation Recommendations
	1.	Limit metadata exposure
	•	Sanitize documents before publishing
	•	Remove author/device info automatically
	2.	Improve phishing detection & training
	•	Regular employee awareness
	•	Enforce MFA to reduce credential theft impact

⸻
✍️ Ethics Pledge

A signed one-line pledge is included in /ethics/pledge.txt confirming lab-only testing.
