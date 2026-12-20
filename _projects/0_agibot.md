---
layout: page
title: AGIBOT — Humanoid Whole-Body Control
description: Learning-based whole-body control and sim-to-real deployment on A3 Ultra, with successful sitting and standing on physical hardware.
placeholder_label: HUMANOID WHOLE-BODY CONTROL
placeholder_mark: AGIBOT A3 Ultra
img: assets/images/agibot-poster.jpg
preview_video: /assets/videos/a3-ultra-full-rear-web-blurred.mp4
preview_video_fit: contain
importance: 0
category: industry
permalink: /projects/agibot-whole-body-control/
---

**AGIBOT · Reinforcement Learning & Whole-Body Control Intern · November 2026 – Present**

### Research objective

Develop learning-based whole-body control for humanoid robots interacting with everyday objects. The broader goal is robust chair interaction: approach and alignment, sitting with physical support, and standing up, with ongoing work toward adaptation to changing chair positions.

{% assign agibot_video = site.static_files | where: "path", page.preview_video | first %}
{% if agibot_video %}
<div style="margin: 1.5rem 0;">
  <video controls muted loop playsinline preload="metadata" poster="{{ page.img | relative_url }}" style="display:block;width:100%;border-radius:8px;" aria-label="A3 Ultra real-robot demonstration">
    <source src="{{ agibot_video.path | relative_url }}" type="video/mp4">
  </video>
  <p class="caption">A3 Ultra real-robot demonstration.</p>
</div>
{% endif %}

### Technical approach and contributions

- Develop reinforcement-learning policies for whole-body motion tracking and contact-rich interaction.
- Integrate motion references, robot proprioception and depth-based perception for learning-based control.
- Build simulation training, policy evaluation and real-robot deployment workflows, with emphasis on sim-to-real robustness.
- Analyze physical execution and refine motion quality, contact behavior and stability.

### Real-robot progress

Established an end-to-end training and deployment pipeline and demonstrated successful sitting and standing on the physical A3 Ultra humanoid. Current research focuses on improving motion quality and robustness, and extending the system toward adaptive chair interaction.

The demonstrated fixed-chair skill is a milestone toward the broader task; adaptive moving-chair interaction remains ongoing research. Proprietary implementation details and internal experimental data are omitted.
