<!--
  GitHub PROFILE README for github.com/rsvptr
  Belongs in the special repo named "rsvptr" (github.com/rsvptr/rsvptr) as README.md.

  Image services in use (all verified loading at build time):
    - readme-typing-svg.demolab.com ........... animated typing header and footer sign-off
    - capsule-render.vercel.app ............... gradient banner and footer wave
    - streak-stats.demolab.com ................ contribution streak card
    - github-readme-activity-graph.vercel.app . contribution line graph
    - img.shields.io .......................... all badges
    - komarev.com/ghpvc ....................... profile view counter
    - user-images.githubusercontent.com ....... animated gradient divider, a GitHub-hosted
                                                gif hotlinked by thousands of profiles,
                                                stable since 2021

  Layout notes:
    - The typing SVG clips (it does not wrap) any line wider than its `width` canvas,
      and the profile README column is only about 800px wide. Keep each line under
      roughly 55 characters at size 22. The old single line "Detection and response.
      Cryptography. Cloud and AI security. OSINT." was 68 characters (about 900px in
      JetBrains Mono at 22px) and got cut off, so it is now split across two lines.
    - The banner and footer wave carry the site gradient (#7C4DEB to #D43FC4) via
      capsule-render's stop syntax: color=0:7C4DEB,100:D43FC4.

  Left OUT on purpose: the classic github-readme-stats "stats" and "top languages"
  cards and the github-profile-trophy row. Their public hosts were rate-limited
  (HTTP 503 and 402) and would render as broken images. To add the stats cards back
  reliably, self-host github-readme-stats in ~2 minutes: fork
  https://github.com/anuraghazra/github-readme-stats, deploy it to Vercel with a PAT_1
  token, then embed:
    https://<your-app>.vercel.app/api?username=rsvptr&show_icons=true&hide_border=true&title_color=b98aff&icon_color=d43fc4&text_color=c7c5d0&bg_color=0d0b14

  Optional upgrade, the contribution snake: it needs a small GitHub Action in this
  repo (it renders your contribution grid to an SVG on a schedule, in the profile
  colours below). Create .github/workflows/snake.yml containing:

    name: snake
    on:
      schedule:
        - cron: "0 3 * * *"
      workflow_dispatch:
      push:
        branches: [main]
    permissions:
      contents: write
    jobs:
      snake:
        runs-on: ubuntu-latest
        steps:
          - uses: Platane/snk/svg-only@v3
            with:
              github_user_name: rsvptr
              outputs: dist/snake.svg?color_snake=#7C4DEB&color_dots=#161320,#2A2540,#7C4DEB,#B98AFF,#D43FC4
          - uses: crazy-max/ghaction-github-pages@v4
            with:
              target_branch: output
              build_dir: dist
            env:
              GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  After its first run, uncomment the snake <img> in the "GitHub activity" section.
-->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:7C4DEB,100:D43FC4&text=Romy%20Peter&fontColor=FFFFFF&fontSize=56&fontAlignY=40&desc=Cybersecurity%20Graduate%20%40%20Irish%20Rail&descAlignY=60&descSize=18&animation=fadeIn" alt="Romy Peter, Cybersecurity Graduate at Iarnród Éireann (Irish Rail)" width="100%" />

<a href="https://romy2k.com">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&pause=1200&color=B98AFF&center=true&vCenter=true&width=780&height=48&lines=Security+operations+and+business+continuity;Detection+and+response.+Cryptography.;Cloud+and+AI+security.+OSINT.;I+build+small%2C+working+security+tools;...+and+break+things+on+purpose+to+understand+them" alt="What I work on" />
</a>

<p>
  <a href="https://romy2k.com"><img src="https://img.shields.io/badge/Portfolio-romy2k.com-7C4DEB?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/romy-peter/"><img src="https://img.shields.io/badge/LinkedIn-romy--peter-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:romysvn.p@gmail.com"><img src="https://img.shields.io/badge/Email-romysvn.p%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Based_in-Dublin,_Ireland-1c1626?style=for-the-badge" alt="Based in Dublin, Ireland" />
</p>

</div>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="" />

## About

I'm a cybersecurity graduate at Iarnród Éireann (Irish Rail), a national transport operator and one of the country's critical-infrastructure providers. I work through the core functions of the cyber team on a rotational graduate programme, so in a given month I might be triaging the security inbox, scribing a European cyber crisis exercise, drafting incident-response playbooks, or standing up a disaster-recovery test.

The work I like most is the open-ended kind: an ambiguous brief with no ready template, the sort of problem that just needs someone to take ownership and carry it through to a documented, finished outcome. Day to day I lean toward detection and response, cryptography, cloud and AI security, and OSINT, and I move between the hands-on and the governance side of security depending on what a task actually needs.

Away from the day job I build things. My projects tend to be small, working tools rather than demos, most of them deployed and open source. A couple started as ways to scratch my own itch, like a loudness meter for the audio habit and a film tracker for the cinema one.

> On the Irish Rail graduate programme, currently in the business continuity rotation.

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="" />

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

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="" />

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

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="" />

## Certifications and education

- **CompTIA A+** and **INE eJPT**. Working toward CompTIA Network+ and Security+.
- **MEng Cyber Security**, University of Limerick, First Class Honours (2024 to 2025). Cryptography, secure networks, data forensics, and biometrics.
- **BTech Computer Science and Engineering**, IIIT Sri City (2019 to 2023).

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="" />

## GitHub activity

<div align="center">

<!-- Uncomment once the snake workflow (see the comment at the top of this file) has run:
<img src="https://raw.githubusercontent.com/rsvptr/rsvptr/output/snake.svg" alt="Contribution snake" width="100%" />
-->

<img src="https://streak-stats.demolab.com?user=rsvptr&hide_border=true&background=0D0B14&stroke=2A2540&ring=B98AFF&fire=D43FC4&currStreakLabel=B98AFF&sideLabels=C7C5D0&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=8B889D&excludeDaysLabel=8B889D" alt="GitHub streak" width="80%" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=rsvptr&bg_color=0d0b14&color=b98aff&line=7c4deb&point=d43fc4&area=true&area_color=7c4deb&hide_border=true" alt="Contribution graph" width="100%" />

</div>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="" />

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&pause=1800&color=B98AFF&center=true&vCenter=true&width=640&height=36&lines=Happy+to+talk+cybersecurity%2C+resilience%2C+or+building+tools.;Thanks+for+stopping+by." alt="Happy to talk cybersecurity, resilience, or building tools." />

<p>
  <a href="https://romy2k.com"><img src="https://img.shields.io/badge/romy2k.com-7C4DEB?style=for-the-badge&logo=vercel&logoColor=white" alt="romy2k.com" /></a>
  <a href="https://www.linkedin.com/in/romy-peter/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:romysvn.p@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=rsvptr&style=for-the-badge&color=7c4deb&label=Profile+views" alt="Profile views" />
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=120&color=0:7C4DEB,100:D43FC4" alt="" width="100%" />

</div>
