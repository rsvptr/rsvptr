<!--
  GitHub PROFILE README for github.com/rsvptr
  This file belongs in the special repo named "rsvptr" (github.com/rsvptr/rsvptr),
  saved as README.md at its root. GitHub renders it on the profile page.
-->

<div align="center">

<h1>Romy Peter</h1>

<p><b>Cybersecurity Graduate @ Iarnród Éireann (Irish Rail)</b></p>

<p>
  Security operations and business continuity for critical national infrastructure.<br/>
  I build small, working security tools, and I break things on purpose to understand them.
</p>

<p>
  <a href="https://romy2k.com"><img src="https://img.shields.io/badge/Portfolio-romy2k.com-7C4DEB?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/romy-peter/"><img src="https://img.shields.io/badge/LinkedIn-romy--peter-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:romysvn.p@gmail.com"><img src="https://img.shields.io/badge/Email-romysvn.p%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Based_in-Dublin,_Ireland-1c1626?style=for-the-badge" alt="Based in Dublin, Ireland" />
</p>

</div>

---

## About

I'm a cybersecurity graduate at Iarnród Éireann (Irish Rail), a national transport operator and one of the country's critical-infrastructure providers. I work through the core functions of the cyber team on a rotational graduate programme, so in a given month I might be triaging the security inbox, scribing a European cyber crisis exercise, drafting incident-response playbooks, or standing up a disaster-recovery test.

The work I like most is the open-ended kind: an ambiguous brief with no ready template, the sort of problem that just needs someone to take ownership and carry it through to a documented, finished outcome. Day to day I lean toward detection and response, cryptography, cloud and AI security, and OSINT, and I move between the hands-on and the governance side of security depending on what a task actually needs.

Away from the day job I build things. My projects tend to be small, working tools rather than demos, most of them deployed and open source. A couple started as ways to scratch my own itch, like a loudness meter for the audio habit and a film tracker for the cinema one.

> On the Irish Rail graduate programme, currently in the business continuity rotation.

---

## Featured work

### Security and applied ML

| Project | What it does | Built with |
| --- | --- | --- |
| **[RailSecure](https://github.com/rsvptr/railsecure)** | A cyber readiness workspace for the rail sector: phishing training, incident drills, playbook generation, compliance Q&A, and a live CVE feed in one place. It uses schema-constrained AI workflows with server-side guardrails rather than a free-form chatbot. | Next.js, React, Claude API, NVD CVE API · [live](https://railsecure.vercel.app/) |
| **[Firewall Logging & Automated IR](https://github.com/rsvptr/firewall-logging-incident-response)** | My MEng thesis. A hybrid intrusion-detection engine (rules plus a CNN for flow anomaly detection) wired to a playbook engine that scores each event and either blocks the source through nftables or diverts it to a honeypot, with a live dashboard and an LLM assistant. Validated in a four-VM lab. | Python, Scapy, TensorFlow, Flask, nftables · [demo](https://www.youtube.com/watch?v=ULtjVgPi884) |
| **[CrypticComm](https://github.com/rsvptr/crypticcomm)** | A browser RSA workspace for learning public-key cryptography end to end: key generation, OAEP encryption, RSA-PSS signing, an AES-GCM wallet, and WebRTC peer chat. Everything runs local through the Web Crypto API, so keys never leave the page. 34 crypto unit tests. | Next.js, TypeScript, Web Crypto API · [live](https://crypticcomm.vercel.app/) |
| **[FactGuard](https://github.com/rsvptr/factguard)** | A fake-news classifier that judges an article's writing style rather than its topic. The interesting part was generalisation: an early model hit 0.95 but overfit to one outlet's house style, so a stopword-only vocabulary and a second source produced a final model at 0.97 that held up on unseen articles. | scikit-learn, NLTK, pandas, Streamlit · [live](https://factguard.streamlit.app/) |
| **[Deb8](https://github.com/rsvptr/deb8)** | A clickbait detector that combines a TF-IDF profile with four hand-built signals and Multinomial Naive Bayes. Built by a team of four, including scraping about 20,000 fresh headlines to merge with a public dataset (around 52,000 total), reaching roughly 0.93 test accuracy. | scikit-learn, NLTK, pandas, Streamlit · [live](https://deb-eight.streamlit.app/) |

### Personal projects

| Project | What it does | Built with |
| --- | --- | --- |
| **[TruePeak](https://github.com/rsvptr/truepeak)** | A loudness and true-peak review tool that runs entirely in the browser, following ITU-R BS.1770 and EBU R128. Load audio, read the numbers, compare a batch, export the results. Nothing is uploaded anywhere. It came out of my audiophile habit. | Next.js, TypeScript, Tailwind, WebAssembly (ffmpeg.wasm) · [live](https://true-peak.vercel.app/) |
| **[Celluloid](https://github.com/rsvptr/celluloid)** | A private film and TV tracker that turns your taste into what to watch next. You log what you have seen and how you felt about it, and Claude reads the whole picture to suggest a title. It runs on your own database, behind your own login. | Next.js 16, React 19, Prisma, Neon Postgres, Claude, TMDB · [live](https://mycelluloid.vercel.app) |

---

## Toolbox

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

**Web and data**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

**Machine learning**

![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**Platform**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

**Security tooling**  `Microsoft 365 Defender` · `Microsoft Entra ID` · `Microsoft Purview` · `Active Directory` · `MITRE ATT&CK` · `nftables` · `Scapy` · `Wireshark`

**Frameworks and standards**  `ISO/IEC 27001` · `ISO 22301` · `NIST CSF 2.0` · `NIST SP 800-61r2` · `CIS Controls` · `NIS2` · `GDPR`

**Practice areas**  `Incident response` · `Business continuity` · `OSINT` · `Phishing analysis` · `Vulnerability management` · `Risk assessment` · `Security awareness`

---

## Certifications and education

- **CompTIA A+** and **INE eJPT**. Working toward CompTIA Network+ and Security+.
- **MEng Cyber Security**, University of Limerick, First Class Honours (2024 to 2025). Cryptography, secure networks, data forensics, and biometrics.
- **BTech Computer Science and Engineering**, IIIT Sri City (2019 to 2023).

---

<div align="center">

### GitHub activity

<img height="165" src="https://github-readme-stats.vercel.app/api?username=rsvptr&show_icons=true&include_all_commits=true&hide_border=true&title_color=b98aff&icon_color=d43fc4&text_color=c7c5d0&bg_color=0d0b14" alt="Romy's GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=rsvptr&layout=compact&langs_count=8&hide_border=true&title_color=b98aff&text_color=c7c5d0&bg_color=0d0b14" alt="Top languages" />

</div>

---

<div align="center">

Happy to talk cybersecurity, resilience, or building tools.

<a href="https://romy2k.com"><img src="https://img.shields.io/badge/romy2k.com-7C4DEB?style=for-the-badge&logo=vercel&logoColor=white" alt="romy2k.com" /></a>
<a href="https://www.linkedin.com/in/romy-peter/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:romysvn.p@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

</div>
