from pathlib import Path

username = "arhoformal38-oss"

readme = r'''<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1220,45:172B3A,100:526A7A&height=210&section=header&text=Hello%20there&fontSize=52&fontColor=E8EEF2&animation=fadeIn&fontAlignY=38&desc=Curiosity%20%7C%20Logic%20%7C%20Building&descAlignY=60&descSize=16" width="100%" alt="Profile banner"/>

<a href="https://github.com/arhoformal38-oss">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=17&duration=3200&pause=900&color=A9BBC8&center=true&vCenter=true&width=570&lines=Think+deeply.+Build+with+purpose.;Learning+how+things+work+under+the+surface.;Turning+ideas+into+working+solutions." alt="Typing introduction"/>
</a>

<br/>

<a href="https://github.com/arhoformal38-oss">
  <img src="https://img.shields.io/badge/GitHub-arhoformal38--oss-172B3A?style=flat-square&logo=github&logoColor=white" alt="GitHub username"/>
</a>
<img src="https://img.shields.io/badge/ mindset-analytical-526A7A?style=flat-square" alt="Analytical mindset"/>
<img src="https://img.shields.io/badge/status-always%20learning-526A7A?style=flat-square" alt="Always learning"/>

</div>

---

## About Me

I'm a computing student interested in understanding how technology works and using it to solve practical problems.

I enjoy exploring ideas, breaking complex problems into smaller parts, and learning by building. I value clear thinking, curiosity, and steady progress over quick shortcuts.

- 🧠 Interested in analytical thinking and problem-solving.
- 💻 Exploring software development, AI, and computer vision.
- 🔍 Enjoy understanding the reasoning behind how systems work.
- 📚 Always learning, experimenting, and improving.
- 🛠️ Interested in turning concepts into practical projects.

## Areas I'm Exploring

<div align="center">

<img src="https://skillicons.dev/icons?i=python,js,react,nodejs,express,mysql,opencv,git,github,vscode&theme=dark" alt="Technologies and tools"/>

</div>

- **Software Development** — building web applications and understanding full-stack systems.
- **Artificial Intelligence** — exploring machine learning and computer vision concepts.
- **Data & NLP** — working with datasets and text classification.
- **Problem Solving** — approaching technical challenges through analysis and experimentation.

## Selected Projects

### Smart Attendance & Resource Management System (SARMS)

A graduation project focused on smarter attendance management and classroom resource organization. The planned system brings together face-recognition attendance, QR fallback, session management, and reporting.

*Project stage: development and refinement.*


### Mountain Observatory and Campsite

A collaborative WebGL project exploring 3D shapes, scene construction, and interactive graphics.

[View repository →](https://github.com/malakbattat/Mountain-Observatory-and-Campsite)

## GitHub Overview

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=arhoformal38-oss&show_icons=true&hide_border=true&bg_color=00000000&title_color=A9BBC8&text_color=C7D0D8&icon_color=8FA9BA&rank_icon=github" alt="GitHub statistics"/>

<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=arhoformal38-oss&layout=compact&hide_border=true&bg_color=00000000&title_color=A9BBC8&text_color=C7D0D8" alt="Most used languages"/>

<img src="https://streak-stats.demolab.com?user=arhoformal38-oss&hide_border=true&background=00000000&ring=A9BBC8&fire=8FA9BA&currStreakLabel=A9BBC8&sideLabels=C7D0D8&dates=8493A0" alt="GitHub contribution streak"/>

</div>

## Beyond the Code

I like learning across different areas, asking questions, and finding the connections between ideas. For me, the process matters: understand the problem, explore possible solutions, build, reflect, and improve.

<div align="center">

### “Understand deeply. Question intelligently. Create purposefully.”

*Less noise, more substance. Always evolving.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:526A7A,55:172B3A,100:0B1220&height=110&section=footer" width="100%" alt="Decorative footer"/>

</div>
'''

path = Path("/mnt/data/README.md")
path.write_text(readme, encoding="utf-8")
print(f"Created {path.name} ({path.stat().st_size:,} bytes)")

