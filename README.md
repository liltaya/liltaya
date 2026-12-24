<a href="https://liltaya.github.io"><img src="assets/banner.png" width="100%" alt="Taisiia Mamenko. Made with care, tested with rigour. Engineering Science, Simon Fraser University. Open to a co-op, December 2026 to August 2027. Beside the name, a 3D model of a stair-climbing robot."></a>

<p align="center">
  <a href="https://liltaya.github.io"><b>Portfolio in 3D</b></a> &nbsp;|&nbsp;
  <a href="https://www.linkedin.com/in/taya-mamenko-2978b4323"><b>LinkedIn</b></a> &nbsp;|&nbsp;
  <a href="mailto:tma133@sfu.ca"><b>tma133@sfu.ca</b></a> &nbsp;|&nbsp;
  <a href="https://liltaya.github.io/Taisiia_Mamenko_Resume.pdf"><b>Résumé</b></a>
</p>

I'm Taya, an Engineering Science student at Simon Fraser University. I build developer tools and data dashboards, and with my SFU teams, robots and games. Every solo project here runs its tests in CI on every change.

**Open to:** a full-time software or engineering co-op, **December 2026 to August 2027**.

## Projects

Each project has a 3D model drawn in code for [my site](https://liltaya.github.io/#/work), where you can turn them yourself.

<table>
  <tr>
    <td width="38%"><a href="https://liltaya.github.io/#/work/forge"><img src="assets/model-forge.gif" width="100%" alt="A forging cell on a turntable: a belt carries orange billets to a robot, a press closes, a second robot takes the part back, and a blue pump moves coolant through a loop."></a></td>
    <td valign="top">
      <h3><a href="https://github.com/liltaya/forge">FORGE</a></h3>
      <b>C++20, WebAssembly, Python, FastAPI, SQLite, TypeScript, React, three.js</b><br>
      <sub>Simulation, December 2026. My brief, requirements and scope decisions; the code so far was written by an AI coding assistant.</sub><br><br>
      A forging cell that runs on physics: a conveyor, two robots, a press and their coolant loop. Block one motor's cooling and 43 simulated minutes later the whole line has stopped, because the equations are coupled and not because anything is scripted.<br><br>
      <code>272 tests</code> <code>energy balance to 4e-9</code> <code>pump matched to a catalogue</code><br><a href="https://liltaya.github.io/forge/">Run it in your browser</a> &nbsp;|&nbsp; <a href="https://github.com/liltaya/forge">Code</a> &nbsp;|&nbsp; <a href="https://liltaya.github.io/#/work/forge">See it in 3D</a>
    </td>
  </tr>
  <tr>
    <td width="38%"><a href="https://liltaya.github.io/#/work/buildscope"><img src="assets/model-buildscope.gif" width="100%" alt="Six pipeline stages in front of the run matrix, rotating. The orange row is a stage that keeps failing."></a></td>
    <td valign="top">
      <h3><a href="https://github.com/liltaya/buildscope-ai">BuildScope</a></h3>
      <b>Python, FastAPI, SQLAlchemy, SQLite, JavaScript, C++20</b><br>
      <sub>Solo, v0.1.0, November 2026</sub><br><br>
      A local CI runner that keeps every attempt, test result and benchmark sample, then tells you which commit broke the build, which tests are flaky rather than broken, and which stage got slower.<br><br>
      <code>706 test cases passing</code> <code>25 merged pull requests</code> <code>CI on Ubuntu and macOS</code><br><a href="https://github.com/liltaya/buildscope-ai">Code</a> &nbsp;|&nbsp; <a href="https://liltaya.github.io/#/work/buildscope">See it in 3D</a>
    </td>
  </tr>
  <tr>
    <td width="38%"><a href="https://liltaya.github.io/#/work/construction"><img src="assets/model-construction.gif" width="100%" alt="A tower going up floor by floor under a crane, with planned and actual bars in front, rotating."></a></td>
    <td valign="top">
      <h3><a href="https://github.com/liltaya/Construction-dashboard">Construction Analytics Dashboard</a></h3>
      <b>C++20, Qt6, SQLite, CMake, GoogleTest</b><br>
      <sub>Solo, September to October 2026</sub><br><br>
      A Qt6 desktop app with four views of budget, schedule, workforce and safety. Every CSV import is validated row by row and saved all or nothing.<br><br>
      <code>25/25 GoogleTest</code> <code>ASan + UBSan in CI</code> <code>about 4,600 lines</code><br><a href="https://github.com/liltaya/Construction-dashboard">Code</a> &nbsp;|&nbsp; <a href="https://liltaya.github.io/#/work/construction">See it in 3D</a>
    </td>
  </tr>
  <tr>
    <td width="38%"><a href="https://liltaya.github.io/#/work/platform"><img src="assets/model-platform.gif" width="100%" alt="Requests flowing from an API rack into a database while a scanner flags lines in an access log, rotating."></a></td>
    <td valign="top">
      <h3><a href="https://github.com/liltaya/Flask-service">Operational Data Platform &amp; Log Analyzer</a></h3>
      <b>Python, Flask, PostgreSQL, Docker, Nginx, Prometheus, Grafana</b><br>
      <sub>Solo, July to August 2026</sub><br><br>
      A Flask and PostgreSQL API with health checks and metrics, deployed behind Nginx with systemd or in Docker Compose, plus a command-line analyzer that flags attacks like SQL injection and path traversal in server logs.<br><br>
      <code>1,000,000 log lines in 16.2 s</code> <code>38 tests, 93% coverage</code> <code>4 CI jobs</code><br><a href="https://github.com/liltaya/Flask-service">Code</a> &nbsp;|&nbsp; <a href="https://liltaya.github.io/#/work/platform">See it in 3D</a>
    </td>
  </tr>
  <tr>
    <td width="38%"><a href="https://liltaya.github.io/#/work/robot"><img src="assets/model-robot.gif" width="100%" alt="A wooden robot with a three-armed wheel linkage climbing an endless staircase, rotating."></a></td>
    <td valign="top">
      <h3><a href="https://liltaya.github.io/#/work/robot">Stair-Climbing Robot</a></h3>
      <b>C++, Raspberry Pi, motors</b><br>
      <sub>ENSC 100 team, December 2025</sub><br><br>
      A robot built to climb stairs, with its motors driven by a Raspberry Pi. I helped assemble it and wrote the C++ code for the Pi.<br><br>
      <a href="https://liltaya.github.io/#/work/robot">See it in 3D, with the video</a>
    </td>
  </tr>
  <tr>
    <td width="38%"><a href="https://liltaya.github.io/#/work/virus"><img src="assets/model-virus.gif" width="100%" alt="A circuit board with four parts and their health bars, playing cards circling above and a shield over the CPU, rotating."></a></td>
    <td valign="top">
      <h3><a href="https://github.com/liltaya/virus-exe">Virus.exe</a></h3>
      <b>C++, object-oriented design</b><br>
      <sub>ENSC 251 team of four, Fall 2026</sub><br><br>
      A two-player strategy card game where each player defends a computer's CPU, memory, network and storage with an ordinary 52-card deck. I proposed the concept and rules, designed the class model, and wrote the Game and GameUI classes. Playable in the terminal.<br><br>
      <a href="https://github.com/liltaya/virus-exe">Code</a> &nbsp;|&nbsp; <a href="https://liltaya.github.io/#/work/virus">See it in 3D</a>
    </td>
  </tr>
</table>

## The real thing, running

The models are stylised. These are the projects themselves: the software was built, run and tested on 13 November 2026, and the screenshots come from those runs. BuildScope's was retaken and Virus.exe's was added on 28 November 2026, FORGE's on 23 December 2026.

<table>
  <tr>
    <td colspan="2" valign="top"><a href="https://liltaya.github.io/forge/"><img src="assets/forge-overview.jpg" width="100%" alt="FORGE after the coolant pump has tripped: billets queue on the belt, the press is held because the die is too hot, and three machines carry warning or alarm marks."></a><br><sub>FORGE, 80 simulated minutes after the coolant pump's motor lost its cooling air</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="https://github.com/liltaya/buildscope-ai"><img src="assets/buildscope-dashboard.jpg" width="100%" alt="BuildScope dashboard with a run matrix, pipeline graph, stage failure risk, regression window, unstable tests and a benchmark chart showing a 43.6 percent slowdown."></a><br><sub>BuildScope's dashboard on its demo history</sub></td>
    <td width="50%" valign="top"><a href="https://github.com/liltaya/Construction-dashboard"><img src="assets/construction-dashboard.jpg" width="100%" alt="Construction Analytics Dashboard overview: budget, actual cost, variance, completion, overdue tasks and labour hours."></a><br><sub>Construction Analytics Dashboard, overview tab</sub><br><br>
    <a href="https://github.com/liltaya/Flask-service"><img src="assets/flask-traffic.jpg" width="100%" alt="Prometheus graph of the Flask API's requests per second by status code during nine minutes of mixed traffic through Nginx."></a><br><sub>The Flask API under nine minutes of mixed traffic, in Prometheus</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="https://liltaya.github.io/#/work/robot"><img src="assets/stair-robot.gif" width="100%" alt="The stair-climbing robot moving its front leg linkage in the SFU engineering lab."></a><br><sub>The stair-climbing robot in the SFU engineering lab, December 2025</sub></td>
    <td width="50%" valign="top"><a href="https://github.com/liltaya/virus-exe"><img src="assets/virus-turn.jpg" width="100%" alt="Virus.exe in the terminal: both players' systems with each part's suit and health, the card just drawn, the hand with what each card would do, and an attack."></a><br><sub>One turn of Virus.exe in the terminal</sub></td>
  </tr>
</table>

## Toolkit

![Python](https://img.shields.io/badge/Python-1E33B8?style=flat-square&logo=python&logoColor=white)
![C++20](https://img.shields.io/badge/C%2B%2B20-1E33B8?style=flat-square&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-1E33B8?style=flat-square&logo=javascript&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-1E33B8?style=flat-square&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-1E33B8?style=flat-square)
![Java](https://img.shields.io/badge/Java-1E33B8?style=flat-square&logo=openjdk&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-1E33B8?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-1E33B8?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-1E33B8?style=flat-square&logo=flask&logoColor=white)
![Qt6](https://img.shields.io/badge/Qt6-1E33B8?style=flat-square&logo=qt&logoColor=white)
![React](https://img.shields.io/badge/React-1E33B8?style=flat-square&logo=react&logoColor=white)
![three.js](https://img.shields.io/badge/three.js-1E33B8?style=flat-square&logo=threedotjs&logoColor=white)
![WebAssembly](https://img.shields.io/badge/WebAssembly-1E33B8?style=flat-square&logo=webassembly&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-1E33B8?style=flat-square&logo=sqlalchemy&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1E33B8?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-1E33B8?style=flat-square&logo=sqlite&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-1E33B8?style=flat-square&logo=pytest&logoColor=white)
![GoogleTest](https://img.shields.io/badge/GoogleTest-1E33B8?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1E33B8?style=flat-square&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1E33B8?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-1E33B8?style=flat-square&logo=linux&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-1E33B8?style=flat-square&logo=raspberrypi&logoColor=white)

## How I work

- **Tested before it ships.** Tests run in CI on every change, from 25 GoogleTest cases to 706 pytest cases.
- **Checked before it is saved.** Imports are validated row by row, and bad data is rejected with a reason before it reaches a database.
- **Written down.** Architecture notes, data models and release guides live next to the code.

<sub>Burnaby, BC | Authorized to work in Canada | <a href="https://liltaya.github.io">liltaya.github.io</a></sub>
