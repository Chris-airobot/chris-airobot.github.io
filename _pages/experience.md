---
layout: page
title: Experience
permalink: /experience/
description: Research, engineering, education and real-world robotics.
nav: true
nav_order: 3
---

<div class="experience-page">
  <div class="exp-intro">
    <div class="exp-intro-inner">
      <p class="exp-eyebrow">MY JOURNEY</p>
      <h2>Research, Engineering<br> &amp; Real-World Robotics</h2>
      <p class="exp-lead">From academic robot learning to real-world humanoid systems—research, engineering, and the experiences behind the work.</p>
      <div class="exp-legend" aria-label="Experience categories">
        <span><i class="exp-key exp-industry"></i> Industry &amp; Professional</span>
        <span><i class="exp-key exp-research"></i> Academic &amp; Research</span>
        <span><i class="exp-key exp-teaching"></i> Teaching</span>
        <span><i class="exp-key exp-activity"></i> Activities</span>
        <span><i class="exp-key exp-education"></i> Education</span>
      </div>
      <nav class="exp-shortcuts" aria-label="Jump to an experience">
        <p>EXPLORE</p>
        <a href="#experience-agibot">2026 &mdash; AGIBOT <span>↗</span></a>
        <a href="#experience-samsung">2026 &mdash; Samsung Research China <span>↗</span></a>
        <a href="#experience-zoellent">2026 &mdash; Zoellent Technology <span>↗</span></a>
        <a href="#experience-rvss">2025 &mdash; RVSS <span>↗</span></a>
        <a href="#experience-teaching">2024 &mdash; Deakin University · Teaching <span>↗</span></a>
        <a href="#experience-deakin">2023 &mdash; Deakin University · PhD <span>↗</span></a>
        <a href="#experience-monash">2022 &mdash; Monash University <span>↗</span></a>
        <a href="#experience-melbourne-master">2021 &mdash; UniMelb · Master’s <span>↗</span></a>
        <a href="#experience-melbourne-bsc">2018 &mdash; UniMelb · Bachelor’s <span>↗</span></a>
      </nav>
    </div>
  </div>

  <div class="exp-timeline" aria-label="Career and education timeline">
    <section class="exp-entry" id="experience-agibot" data-exp-year="2026">
      <div class="exp-year" aria-hidden="true"><strong>2026</strong><span class="exp-node exp-industry"></span></div>
      <article class="exp-card exp-kind-industry">
        <div class="exp-mark">AG</div>
        <div class="exp-copy">
          <div class="exp-heading"><h3>AGIBOT</h3><span class="exp-type">Industry Research</span></div>
          <p class="exp-role">Reinforcement Learning &amp; Whole-Body Control Intern</p>
          <p class="exp-dates"><time datetime="2026-11">Nov 2026</time> – Present · Shanghai, China</p>
          <ul>
            <li>Develop learning-based whole-body control for contact-rich humanoid interaction on A3 Ultra.</li>
            <li>Train and evaluate policies using reinforcement learning, motion tracking and simulation-to-real techniques.</li>
            <li>Established an end-to-end training and deployment pipeline with successful sitting and standing on physical hardware; currently improving motion quality and robustness.</li>
          </ul>
          <div class="exp-tags"><span>A3 Ultra</span><span>Whole-Body Control</span><span>Reinforcement Learning</span><span>Sim-to-Real</span></div>
          <a class="exp-project-link" href="{{ '/projects/agibot-whole-body-control/' | relative_url }}">Explore humanoid control project <span aria-hidden="true">↗</span></a>
        </div>
        {% assign agibot_video = site.static_files | where: "path", "/assets/videos/a3-ultra-full-rear-web-blurred.mp4" | first %}
        {% if agibot_video %}
        <a class="exp-media-link" href="{{ '/projects/agibot-whole-body-control/' | relative_url }}" tabindex="-1" aria-hidden="true"><video class="exp-media" autoplay muted loop playsinline preload="metadata" poster="{{ '/assets/images/agibot-poster.jpg' | relative_url }}" aria-label="A3 Ultra sitting and standing demonstration"><source src="{{ agibot_video.path | relative_url }}" type="video/mp4"></video></a>
        {% endif %}
      </article>
    </section>

    <section class="exp-entry" id="experience-samsung" data-exp-year="2026">
      <div class="exp-year" aria-hidden="true"><strong>2026</strong><span class="exp-node exp-industry"></span></div>
      <article class="exp-card exp-kind-industry">
        <div class="exp-mark">SR</div>
        <div class="exp-copy">
          <div class="exp-heading"><h3>Samsung Research China</h3><span class="exp-type">Industry Research</span></div>
          <p class="exp-role">Whole-Body Control and Reinforcement Learning Intern</p>
          <p class="exp-dates"><time datetime="2026-08">Aug 2026</time> – <time datetime="2026-11">Nov 2026</time></p>
          <ul>
            <li>Contributed to real-robot deployment and integration of a Unitree G1 box-handling system.</li>
            <li>Worked on FoundationPose 6D tracking, RGB-D perception, VIVE localization, and ChArUco calibration.</li>
            <li>Integrated sensor frames and robot control pipelines for physical experiments and debugging.</li>
          </ul>
          <div class="exp-tags"><span>Unitree G1</span><span>Policy Deployment</span><span>FoundationPose</span><span>Localization</span></div>
          <a class="exp-project-link" href="{{ '/projects/humanoid-integration/' | relative_url }}">Watch G1 real-robot demo <span aria-hidden="true">↗</span></a>
        </div>
        <a class="exp-media-link" href="{{ '/projects/humanoid-integration/' | relative_url }}" tabindex="-1" aria-hidden="true"><video class="exp-media" autoplay muted loop playsinline preload="metadata" poster="{{ '/assets/images/samsung/g1-real-deployment.jpg' | relative_url }}" aria-label="Unitree G1 box-handling demonstration"><source src="{{ '/assets/videos/g1-box-handling-demo.mp4' | relative_url }}" type="video/mp4"></video></a>
      </article>
    </section>

    <section class="exp-entry" id="experience-zoellent" data-exp-year="2026">
      <div class="exp-year" aria-hidden="true"><strong>2026</strong><span class="exp-node exp-industry"></span></div>
      <article class="exp-card exp-kind-industry">
        <div class="exp-mark">ZT</div>
        <div class="exp-copy">
          <div class="exp-heading"><h3>Zoellent Technology</h3><span class="exp-type">Industry Research</span></div>
          <p class="exp-role">Robotics AI Research Intern</p>
          <p class="exp-dates"><time datetime="2026-06">Jun 2026</time> – <time datetime="2026-08">Aug 2026</time></p>
          <ul>
            <li>Built Isaac Sim / Isaac Lab and ROS 2 workflows for manipulation and robot-learning experiments.</li>
            <li>Explored DAgger imitation learning and perception–planning–control integration.</li>
            <li>Investigated multimodal approaches for humanoid manipulation on UBTECH Walker S2.</li>
          </ul>
          <div class="exp-tags"><span>Isaac Lab</span><span>ROS 2</span><span>Imitation Learning</span><span>Humanoid Manipulation</span></div>
        </div>
      </article>
    </section>

    <section class="exp-entry" id="experience-rvss" data-exp-year="2025">
      <div class="exp-year" aria-hidden="true"><strong>2025</strong><span class="exp-node exp-activity"></span></div>
      <article class="exp-card exp-kind-activity">
        <div class="exp-mark">RV</div>
        <div class="exp-copy">
          <div class="exp-heading"><h3>Robotics Vision Summer School</h3><span class="exp-type">Academic Activity</span></div>
          <p class="exp-role">Summer School &amp; Robotics Competition</p>
          <p class="exp-dates"><time datetime="2025-02">Feb 2025</time></p>
          <ul>
            <li>Participated in hands-on robotics vision training and an autonomous-navigation competition as part of <strong>Team Corolla</strong>.</li>
            <li><strong>Team Corolla placed 2nd</strong> in the autonomous navigation competition.</li>
            <li>Worked with vision and learning methods for robot perception and navigation.</li>
          </ul>
          <div class="exp-tags"><span>Computer Vision</span><span>Autonomous Navigation</span><span>Robotics</span></div>
          <details class="exp-demo-expand">
            <summary>Watch cropped navigation demo</summary>
            <video controls playsinline preload="none" poster="{{ '/assets/images/rvss-navigation-poster.jpg' | relative_url }}" aria-label="RVSS autonomous navigation video">
              <source src="{{ '/assets/videos/rvss-navigation-demo.mp4' | relative_url }}" type="video/mp4">
            </video>
          </details>
          {% assign rvss_team_photo = site.static_files | where: "path", "/assets/images/rvss-team-corolla.jpg" | first %}
          {% if rvss_team_photo %}
          <details class="exp-demo-expand exp-team-photo" open>
            <summary>Team Corolla · 2nd place — Team photo</summary>
            <figure>
              <a href="{{ '/assets/images/rvss-team-corolla.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer">
                <img src="{{ '/assets/images/rvss-team-corolla.jpg' | relative_url }}" loading="lazy" alt="Team Corolla group photograph at Robotics Vision Summer School">
              </a>
              <figcaption>Team Corolla at RVSS 2025, runners-up in the autonomous navigation competition.</figcaption>
            </figure>
          </details>
          {% endif %}
        </div>
        <a class="exp-media-link" href="{{ '/assets/videos/rvss-navigation-demo.mp4' | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="Watch RVSS autonomous navigation demonstration"><img class="exp-media" src="{{ '/assets/images/rvss-navigation-animated.webp' | relative_url }}" alt="Mobile robot following a tabletop navigation course" loading="lazy"></a>
      </article>
    </section>

    <section class="exp-entry" id="experience-teaching" data-exp-year="2024">
      <div class="exp-year" aria-hidden="true"><strong>2024</strong><span class="exp-node exp-teaching"></span></div>
      <article class="exp-card exp-kind-teaching">
        <div class="exp-mark">DU</div>
        <div class="exp-copy">
          <div class="exp-heading"><h3>Deakin University</h3><span class="exp-type">Teaching</span></div>
          <p class="exp-role">Sessional Academic / Teaching</p>
          <p class="exp-dates"><time datetime="2024-07">Jul 2024</time> – <time datetime="2026-06">Jun 2026</time></p>
          <ul>
            <li>Supported tutorials and student learning in computing and artificial intelligence-related units.</li>
            <li><strong>SIT718 — Real World Analytics</strong></li>
            <li><strong>SIT741 — Statistical Data Analysis</strong></li>
            <li><strong>SIT232 — Object-Oriented Development</strong></li>
          </ul>
          <div class="exp-tags"><span>University Teaching</span><span>Computing</span><span>AI</span></div>
        </div>
      </article>
    </section>

    <section class="exp-entry" id="experience-deakin" data-exp-year="2023">
      <div class="exp-year" aria-hidden="true"><strong>2023</strong><span class="exp-node exp-education"></span></div>
      <article class="exp-card exp-kind-education">
        <div class="exp-mark">DU</div>
        <div class="exp-copy">
          <div class="exp-heading"><h3>Deakin University</h3><span class="exp-type">Education</span></div>
          <p class="exp-role">PhD Candidate in Robotics &amp; AI</p>
          <p class="exp-dates"><time datetime="2023-11">Nov 2023</time> – Present <span class="exp-muted">· Completion expected 2027</span></p>
          <ul>
            <li>Investigating reliable robotic manipulation through grasp-conditioned placement and execution-aware planning.</li>
            <li>Developed residual reinforcement learning for contact-rich book insertion, with simulation training and physical xArm7 deployment.</li>
            <li>Built and evaluated robot-learning workflows spanning geometric feasibility, motion planning, contact interaction, and real-robot trials.</li>
            <li><strong>Scholarship:</strong> DUPR (Deakin University Postgraduate Research Scholarship).</li>
          </ul>
          <p class="exp-supervision"><strong>Supervision Team:</strong> Dr. Akansel Cosgun (initial Principal Supervisor), Prof. Richard Dazeley (current Principal Supervisor), and Dr. Benjamin Champion.</p>
          <div class="exp-tags"><span>Robot Manipulation</span><span>Reinforcement Learning</span><span>Sim-to-Real</span><span>xArm7</span></div>
          <a class="exp-project-link" href="{{ '/projects/' | relative_url }}">Explore PhD research projects <span aria-hidden="true">↗</span></a>
        </div>
      </article>
    </section>

    <section class="exp-entry" id="experience-monash" data-exp-year="2022">
      <div class="exp-year" aria-hidden="true"><strong>2022</strong><span class="exp-node exp-research"></span></div>
      <article class="exp-card exp-kind-research">
        <div class="exp-mark">MU</div>
        <div class="exp-copy">
          <div class="exp-heading"><h3>Monash University</h3><span class="exp-type">Academic Research</span></div>
          <p class="exp-role">Research Assistant</p>
          <p class="exp-dates"><time datetime="2022-11">Nov 2022</time> – <time datetime="2023-03">Mar 2023</time></p>
          <ul>
            <li>Co-developed closed-loop in-hand pivoting using vision, force/torque, and tactile feedback.</li>
            <li>Evaluated the method on a physical UR5 / Robotiq system; second author on an IROS 2023 paper.</li>
            <li><strong>Scholarship:</strong> Monash Summer Research Scholarship.</li>
          </ul>
          <div class="exp-tags"><span>In-Hand Manipulation</span><span>Tactile Sensing</span><span>UR5</span><span>IROS 2023</span></div>
          <a class="exp-project-link" href="{{ '/projects/in-hand-pivoting/' | relative_url }}">Watch In-Hand Pivoting demonstration <span aria-hidden="true">↗</span></a>
        </div>
        <a class="exp-media-link" href="{{ '/projects/in-hand-pivoting/' | relative_url }}" aria-label="Open Monash in-hand pivoting project"><img class="exp-media" src="{{ '/assets/images/monash-pivoting-animated.webp' | relative_url }}" alt="UR5 robot pivoting an object using a Robotiq gripper" loading="lazy"></a>
      </article>
    </section>

    <section class="exp-entry" id="experience-melbourne-master" data-exp-year="2021">
      <div class="exp-year" aria-hidden="true"><strong>2021</strong><span class="exp-node exp-education"></span></div>
      <article class="exp-card exp-kind-education">
        <div class="exp-mark">UoM</div>
        <div class="exp-copy">
          <div class="exp-heading"><h3>The University of Melbourne</h3><span class="exp-type">Education</span></div>
          <p class="exp-role">Master of Information Technology (Artificial Intelligence)</p>
          <p class="exp-dates"><time datetime="2021-07">Jul 2021</time> – <time datetime="2023-07">Jul 2023</time></p>
          <ul>
            <li>Specialized in artificial intelligence, machine learning, and adversarial reinforcement learning.</li>
            <li>Master's thesis: <strong>Applying Human-in-the-Loop in Adversarial Reinforcement Learning</strong> (2023).</li>
            <li><strong>Dean’s List (2022).</strong></li>
          </ul>
          <p class="exp-supervision"><strong>Supervision Team:</strong> A/Prof Wafa Johal (Principal Supervisor) and Prof. Christopher Leckie.</p>
          <div class="exp-tags"><span>Artificial Intelligence</span><span>Adversarial RL</span><span>Human-in-the-Loop</span></div>
          <a class="exp-project-link" href="{{ '/research/master-thesis-adversarial-rl/' | relative_url }}">Explore Master's thesis research <span aria-hidden="true">↗</span></a>
        </div>
      </article>
    </section>

    <section class="exp-entry" id="experience-melbourne-bsc" data-exp-year="2018">
      <div class="exp-year" aria-hidden="true"><strong>2018</strong><span class="exp-node exp-education"></span></div>
      <article class="exp-card exp-kind-education">
        <div class="exp-mark">UoM</div>
        <div class="exp-copy">
          <div class="exp-heading"><h3>The University of Melbourne</h3><span class="exp-type">Education</span></div>
          <p class="exp-role">Bachelor of Science (Mechatronics Engineering)</p>
          <p class="exp-dates"><time datetime="2018-02">Feb 2018</time> – <time datetime="2021-07">Jul 2021</time></p>
          <p class="exp-summary">Undergraduate foundation in mechatronics, control systems, programming, and robotics.</p>
          <ul>
            <li><strong>Warman Competition 2020 (Team 17):</strong> contributed to a collaborative engineering design project involving concept selection, CAD iteration, and kinematic simulation.</li>
          </ul>
          <div class="exp-tags"><span>Mechatronics</span><span>Control</span><span>Engineering Design</span><span>Warman 2020</span></div>
          {% assign warman_image = site.static_files | where: "path", "/assets/images/warman-2020-design-iterations.jpg" | first %}
          {% if warman_image %}
          <details class="exp-demo-expand exp-warman-design" open>
            <summary>Warman 2020 engineering design</summary>
            <figure>
              <a href="{{ '/assets/images/warman-2020-design-iterations.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer">
                <img src="{{ '/assets/images/warman-2020-design-iterations.jpg' | relative_url }}" loading="lazy" alt="Six CAD views showing three design iterations for the Warman 2020 conceptual mobile robot">
              </a>
              <figcaption>Warman 2020 Group 17: CAD design iterations (conceptual design; no physical prototype built).</figcaption>
            </figure>
          </details>
          {% endif %}
          {% assign warman_pdf = site.static_files | where: "path", "/assets/pdf/Warman_2020_design_portfolio.pdf" | first %}
          {% if warman_pdf %}
          <a class="exp-project-link" href="{{ '/assets/pdf/Warman_2020_design_portfolio.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">View Warman 2020 design portfolio (PDF) <span aria-hidden="true">↗</span></a>
          {% endif %}
        </div>
      </article>
    </section>
  </div>
</div>

<style>
/* Experience: editorial timeline. Scoped to avoid changing other al-folio pages. */
.experience-page {
  --exp-text: var(--global-text-color, #202c3c);
  --exp-muted: var(--global-text-color-light, #596579);
  --exp-border: var(--global-divider-color, #e5eaf0);
  --exp-card: var(--global-card-bg-color, #ffffff);
  --exp-bg: var(--global-bg-color, #ffffff);
  --exp-accent: var(--global-theme-color, #257db6);
  display: grid; grid-template-columns: minmax(188px, 0.31fr) minmax(0, 1fr);
  gap: clamp(14px, 2.2vw, 35px); align-items: start;
  color: var(--exp-text); padding: .3rem 0 2rem; font-size: .9rem;
}
.experience-page .exp-intro { min-width: 0; }
.experience-page .exp-intro-inner { position: sticky; top: 95px; }
.experience-page .exp-eyebrow { font-size: .67rem; letter-spacing: .17em; font-weight: 750; color: var(--exp-accent); margin: .3rem 0 .9rem; }
.experience-page .exp-intro h2 { font-size: clamp(1.42rem, 2.65vw, 1.93rem); line-height: 1.23; font-weight: 750; letter-spacing: -.035em; margin: 0 0 1rem; }
.experience-page .exp-lead { font-size: .83rem; line-height: 1.65; color: var(--exp-muted); margin-bottom: 1.7rem; }
.experience-page .exp-legend { display: grid; gap: .57rem; font-size: .7rem; color: var(--exp-muted); }
.experience-page .exp-legend span { display: flex; align-items: center; gap: .52rem; }
.experience-page .exp-key { width: 9px; height: 9px; flex: 0 0 9px; border-radius: 50%; display: inline-block; }
.experience-page .exp-industry { --exp-color: #21997f; background: #21997f; }
.experience-page .exp-research { --exp-color: #4189cd; background: #4189cd; }
.experience-page .exp-teaching { --exp-color: #7c8b9e; background: #7c8b9e; }
.experience-page .exp-activity { --exp-color: #e8a32a; background: #e8a32a; }
.experience-page .exp-education { --exp-color: #9871c0; background: #9871c0; }
.experience-page .exp-shortcuts { border-top: 1px solid var(--exp-border); margin-top: 2rem; padding-top: 1rem; display: grid; gap: .18rem; }
.experience-page .exp-shortcuts p { font-size: .65rem; font-weight: 700; letter-spacing: .13em; color: var(--exp-muted); margin-bottom: .5rem; }
.experience-page .exp-shortcuts a { display: flex; justify-content: space-between; font-size: .7rem; padding: .37rem .2rem; color: var(--exp-muted); border-radius: 4px; text-decoration: none; }
.experience-page .exp-shortcuts a span { color: var(--exp-accent); }
.experience-page .exp-shortcuts a:hover, .experience-page .exp-shortcuts a:focus-visible { color: var(--exp-accent); background: var(--exp-border); }
.experience-page .exp-timeline { min-width: 0; position: relative; }
.experience-page .exp-timeline::before { position: absolute; content: ''; left: 57px; top: 24px; bottom: 44px; width: 2px; background: var(--exp-border); }
.experience-page .exp-entry { display: grid; grid-template-columns: 75px minmax(0,1fr); gap: 6px; align-items: start; position: relative; margin-bottom: .75rem; scroll-margin-top: 95px; }
.experience-page .exp-year { position: relative; font-size: .8rem; color: var(--exp-muted); font-variant-numeric: tabular-nums; padding-top: .91rem; }
.experience-page .exp-year strong { font-weight: 720; }
.experience-page .exp-node { display: block; position: absolute; left: 51px; top: 19px; width: 14px; height: 14px; border: 3px solid var(--exp-bg); border-radius: 50%; box-sizing: border-box; box-shadow: 0 0 0 1px var(--exp-border); transition: transform .18s ease; }
.experience-page .exp-entry.is-active .exp-node { transform: scale(1.28); box-shadow: 0 0 0 2px var(--exp-color, var(--exp-accent)); }
.experience-page .exp-card { display: flex; align-items: flex-start; gap: .72rem; border: 1px solid var(--exp-border); background: var(--exp-card); padding: .9rem .83rem; border-radius: 10px; min-width: 0; transition: border-color .18s ease; }
.experience-page .exp-entry.is-active .exp-card { border-color: var(--exp-accent); }
.experience-page .exp-mark { flex: 0 0 35px; width: 35px; height: 35px; border-radius: 8px; display: flex; justify-content: center; align-items: center; font-size: .7rem; font-weight: 850; letter-spacing: -.02em; background: #e9eff5; color: #435f79; }
.experience-page .exp-kind-industry { --exp-color: #21997f; }
.experience-page .exp-kind-industry .exp-mark { background: #e3f4ef; color: #127966; }
.experience-page .exp-kind-research { --exp-color: #4189cd; }
.experience-page .exp-kind-research .exp-mark { background: #e9f2fc; color: #286fa5; }
.experience-page .exp-kind-activity { --exp-color: #e8a32a; }
.experience-page .exp-kind-activity .exp-mark { background: #fff2da; color: #94610b; }
.experience-page .exp-kind-education { --exp-color: #9871c0; }
.experience-page .exp-kind-education .exp-mark { background: #f1eafa; color: #7455a2; }
.experience-page .exp-copy { min-width: 0; flex: 1 1 auto; }
.experience-page .exp-heading { display: flex; align-items: center; flex-wrap: wrap; gap: .36rem; margin: 0 0 .17rem; }
.experience-page .exp-heading h3 { font-size: .86rem; line-height: 1.3; font-weight: 750; margin: 0; }
.experience-page .exp-type { font-size: .61rem; padding: .16rem .44rem; line-height: 1.2; border-radius: 99px; background: #e6f4ee; color: #187d67; white-space: nowrap; }
.experience-page .exp-kind-research .exp-type { background: #eaf3fc; color: #2876b5; }
.experience-page .exp-kind-activity .exp-type { background: #fff2dd; color: #966715; }
.experience-page .exp-kind-teaching .exp-type { background: #edf0f4; color: #546377; }
.experience-page .exp-kind-education .exp-type { background: #f1eafa; color: #77569d; }
.experience-page .exp-role { font-size: .75rem; font-weight: 570; margin: 0; }
.experience-page .exp-dates { font-size: .71rem; color: var(--exp-muted); margin: .13rem 0 .5rem; font-variant-numeric: tabular-nums; }
.experience-page .exp-muted { color: var(--exp-muted); }
.experience-page .exp-card ul { font-size: .71rem; line-height: 1.52; margin: 0 0 .55rem 0; padding-left: 1.05rem; color: var(--exp-muted); }
.experience-page .exp-card li { margin: 0 0 .17rem; }
.experience-page .exp-summary { font-size: .73rem; line-height: 1.6; color: var(--exp-muted); margin: 0 0 .5rem; }
.experience-page .exp-supervision { font-size: .71rem; line-height: 1.6; color: var(--exp-muted); margin: .28rem 0 .6rem; }
.experience-page .exp-supervision strong { color: var(--exp-text); }
.experience-page .exp-tags { display: flex; flex-wrap: wrap; gap: .24rem; }
.experience-page .exp-tags span { font-size: .61rem; line-height: 1.3; background: var(--exp-border); color: var(--exp-text); padding: .23rem .42rem; border-radius: 5px; }
.experience-page .exp-project-link { font-size: .72rem; display: inline-flex; align-items: center; gap: .3rem; color: var(--exp-accent); font-weight: 670; margin-top: .7rem; text-decoration: none; }
.experience-page .exp-project-link:hover { text-decoration: underline; text-underline-offset: 3px; }
.experience-page .exp-demo-expand { margin-top: .7rem; max-width: 580px; }
.experience-page .exp-demo-expand summary { font-size: .72rem; font-weight: 670; color: var(--exp-accent); cursor: pointer; }
.experience-page .exp-demo-expand video { display: block; width: 100%; height: auto; aspect-ratio: 16/9; border-radius: 7px; margin-top: .6rem; background: #111; }
.experience-page .exp-team-photo figure { max-width: 480px; margin: .6rem 0 0; }
.experience-page .exp-team-photo img { display: block; width: 100%; height: auto; border-radius: 7px; }
.experience-page .exp-team-photo figcaption { margin-top: .3rem; font-size: .65rem; line-height: 1.5; color: var(--exp-muted); }
.experience-page .exp-warman-design figure { max-width: 570px; margin: .6rem 0 0; }
.experience-page .exp-warman-design img { display: block; width: 100%; height: auto; border: 1px solid var(--exp-border); border-radius: 7px; }
.experience-page .exp-warman-design figcaption { margin-top: .3rem; font-size: .65rem; line-height: 1.5; color: var(--exp-muted); }
.experience-page .exp-media-link video.exp-media { object-fit: contain; background: #141414; }


.experience-page .exp-media-link { flex: 0 0 112px; width: 112px; border-radius: 7px; overflow: hidden; margin-top: .16rem; align-self: flex-start; }
.experience-page .exp-media { display: block; width: 100%; height: 86px; object-fit: cover; border-radius: 7px; transition: transform .2s ease; }
.experience-page .exp-media-link:hover .exp-media { transform: scale(1.045); }
@media (max-width: 1000px) {
  .experience-page { grid-template-columns: minmax(160px, .28fr) minmax(0, 1fr); gap: 12px; }
  .experience-page .exp-card { gap: .5rem; padding: .73rem .65rem; }
  .experience-page .exp-mark { flex-basis: 29px; width: 29px; height: 29px; font-size: .64rem; }
  .experience-page .exp-media-link { flex-basis: 90px; width: 90px; }
  .experience-page .exp-media { height: 77px; }
}
@media (max-width: 760px) {
  .experience-page { display: block; }
  .experience-page .exp-intro-inner { position: static; margin-bottom: 1.7rem; }
  .experience-page .exp-intro h2 { font-size: 1.55rem; }
  .experience-page .exp-legend { display: flex; flex-wrap: wrap; column-gap: .9rem; row-gap: .45rem; }
  .experience-page .exp-shortcuts { display: none; }
  .experience-page .exp-timeline::before { left: 48px; }
  .experience-page .exp-entry { grid-template-columns: 65px minmax(0,1fr); }
  .experience-page .exp-node { left: 42px; }
  .experience-page .exp-year { font-size: .72rem; }
}
@media (max-width: 480px) {
  .experience-page .exp-timeline::before { left: 38px; }
  .experience-page .exp-entry { grid-template-columns: 55px minmax(0,1fr); gap: 3px; }
  .experience-page .exp-node { left: 32px; }
  .experience-page .exp-year { font-size: .68rem; }
  .experience-page .exp-card { flex-wrap: wrap; }
  .experience-page .exp-mark { flex-basis: 29px; }
  .experience-page .exp-copy { flex-basis: calc(100% - 42px); }
  .experience-page .exp-media-link { width: auto; flex: 0 0 auto; margin-left: 36px; }
  .experience-page .exp-media { width: 120px; height: 70px; }
}
@media (prefers-reduced-motion: reduce) {
  .experience-page .exp-node, .experience-page .exp-card, .experience-page .exp-media { transition: none; }
}
</style>

<script>
(function() {
  const root = document.querySelector('.experience-page');
  if (!root || root.dataset.ready === 'true') return;
  root.dataset.ready = 'true';
  const entries = Array.from(root.querySelectorAll('.exp-entry'));
  if (!('IntersectionObserver' in window)) return;
  const observer = new IntersectionObserver((changes) => {
    for (const change of changes) {
      change.target.classList.toggle('is-active', change.isIntersecting);
    }
  }, { rootMargin: '-15% 0px -55% 0px', threshold: 0 });
  for (const entry of entries) observer.observe(entry);
})();
</script>
