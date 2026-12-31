---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
---

{% include base_path %}

Education
---
* B.S. in Computer Science, University of Washington (Expected June 2028), GPA 3.94/4.00, Dean's List for six consecutive quarters

Teaching
---
**Undergraduate Teaching Assistant, University of Washington**

* **CSE 447 – Natural Language Processing** (Winter 2027)
  * Office hours and exam reviews on language modeling, transformer attention, and LLM-based agents.
  * Assignment feedback on model design, evaluation, and interpretation of results.
  * [Preparing to teach CSE 447](/posts/ta-cse-447/)
* **CSE 421 – Introduction to Algorithms** (September – December 2026)
  * Led weekly office hours and mentored 150+ students in dynamic programming, graph algorithms, and network flow.
  * Reviewed 50+ solutions and proofs per week, giving feedback on correctness, runtime, and space complexity.
  * [What I learned as a CSE 421 TA](/posts/ta-cse-421/)

Skills
---
**Languages:** Python, C++, C, SQL, Java, Scala, JavaScript, TypeScript, SystemVerilog, HTML/CSS

**AI/ML:** Natural language processing, transformers, LLM fine-tuning, computer vision, reinforcement learning, model evaluation, PyTorch, TensorFlow, scikit-learn, OpenCV, NumPy, pandas

**Software & systems:** Git, GitHub, Docker, AWS, Linux, React, .NET, concurrency, testing, TCP/UDP sockets

**Embedded systems & robotics:** FreeRTOS, digital logic design, Verilator, ESP32, Arduino

Experience
---
* **Machine Learning Research Intern, Alitheon** (Summers 2024 and 2026)
  * Computer vision research for visual-fingerprint authentication: recognizing individual physical objects across industrial cameras and smartphones
  * Automated camera-station calibration in C++, removing about 95% of a manual setup workflow so new installations go live faster
  * Cut per-item storage in the identification pipeline by about 95% (roughly 200 KB to 9.2 KB per item) while improving object re-identification rates by 3% across smartphone and industrial camera images
  * Ported patch discovery and image orientation correction models to the production C++ library
  * Combined OCR and image embeddings to flag incorrect product records without labeled training data, reducing manual review time by about 99%
  * Reflections: [My summer at Alitheon]({{ base_path }}/posts/summer-at-alitheon/)
* **Full-Stack Software Development Intern, OpenEXA** (July 2023 – July 2024)
  * Owned the core interface for an asset-backed credit platform. I mentored 5+ interns and documented the web architecture, JavaScript code, and Docker setup, improving onboarding efficiency by about 30%

Languages
---
* English (Native)
* Marathi (Native)
* Hindi (Native)
* French (Conversational)

Service and Leadership
---
* President & Lead Instructor, Interlake Computer Vision Club
  * Taught weekly Data Science and ML lessons
  * Grew membership from 25 to 40 students
  * Introduced students to Kaggle competitions
* Volunteer, 300 Trees
  * Helped plant and water trees through Sammamish High School's watering program

Publications
---
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Projects
---
* **Multi-Agent Tanks** — Shared policy with GRU memory and four-head attention for 28-tank teams trained with self-play PPO. Ran 1,024 games in parallel on an NVIDIA DGX Spark
  [GitHub](https://github.com/EliteCoder21/Multi-Agent-Tanks)

* **StratTank** — C++/SFML strategy tank game with commandable allies and wave-based progression
  [GitHub](https://github.com/EliteCoder21/StratTank)

* **CFish-Engine** — C++ chess engine with alpha-beta pruning, quiescence search, and 64-bit bitboards for move generation
  [GitHub](https://github.com/EliteCoder21/CFish-Engine)

* **ChessNet** — Co-developed a convolutional network trained on expert games and visualized its attention with chessboard heatmaps
  [Course paper](/publication/chess-explainable-rl) · [GitHub](https://github.com/EliteCoder21/ChessCaptioning)

* **PipelinedCPU** — Five-stage RV32I processor with forwarding, hazard detection, and pipeline flushes, verified in Verilator
  [GitHub](https://github.com/EliteCoder21/PipelinedCPU)

* **SpaceInvaders** — FPGA implementation on DE1-SoC
  [GitHub](https://github.com/EliteCoder21/SpaceInvaders)

* **Obstacle Avoiding RC Rover** — ESP32-S3 sensor tasks in FreeRTOS, Arduino Mega motor control, and a 25 Hz ESP-NOW link
  [GitHub](https://github.com/EliteCoder21/Obstacle_Avoiding_RC_Rover)
