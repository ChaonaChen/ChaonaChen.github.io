---
permalink: /
title: "Welcome!"
author_profile: true
news_limit: 5
news_featured_only: true
redirect_from: 
  - /about/
  - /about.html
---

I am a [Lecturer (Assistant Professor) in Robotics](https://sheffield.ac.uk/cs/people/academic/chaona-chen) in the School of Computer Science at the University of Sheffield. My research bridges **human behavioural science, artificial intelligence and robotics**, with the overarching goal of understanding human social intelligence and using this knowledge to develop intelligent systems that can communicate, collaborate and adapt to people.

My approach combines experimental psychology, computational modelling and robotics to connect fundamental scientific discoveries with human-centred technologies. My work has appeared in journals including *PNAS*, *Current Biology* and *Science Advances*, as well as international robotics and AI conferences. I am now developing an independent research programme at Sheffield, supervising doctoral researchers and building interdisciplinary collaborations across robotics, AI and healthcare.

Before joining Sheffield in 2024, I was a [Leverhulme Early Career Research Fellow](https://www.leverhulme.ac.uk/) at the University of Glasgow (2021–2024), where I led research on human-derived social signals for artificial agents. I previously worked on the ERC-funded [FaceSyntax](https://socialpsychophysics.inp.gla.ac.uk/) project as a postdoctoral researcher (2017–2021).

<div style="margin-top: 1.5rem;">
  <h2>🔬 Research Focus</h2>

  <div style="margin: 1rem 0;">
    <strong>1. 🧠 Understanding Human Social Intelligence</strong><br>
    Uncovering the computational principles of human social communication, including how dynamic facial expressions, gaze and body movements convey social information across individuals, cultures and contexts.
    <p style="font-size: 0.9em;">
      [<a href="https://doi.org/10.1016/j.cub.2023.12.001">Chen et al., 2024 <i>Current Biology</i></a>]
      [<a href="https://doi.org/10.1126/sciadv.abq8421">Snoek et al., 2023 <i>Science Advances</i></a>]
      [<a href="https://doi.org/10.1073/pnas.1807862115">Chen et al., 2018 <i>PNAS</i></a>]
    </p>
  </div>

  <div style="margin: 1rem 0;">
    <strong>2. 🤖 Building Socially Intelligent AI &amp; Robots</strong><br>
    Translating insights from human social perception into computational models and robotic systems that can interpret social signals, communicate naturally and collaborate effectively with people.
    <p style="font-size: 0.9em;">
      [<a href="https://doi.org/10.1109/RO-MAN72286.2026.11714583">Tian et al., 2026 <i>IEEE RO-MAN</i></a>]
      [<a href="https://doi.org/10.1145/3776574.3832482">Gering et al., 2026 <i>ACM ICMI</i></a>]
      [<a href="https://ieeexplore.ieee.org/document/8756570">Chen et al., 2019 <i>IEEE FG</i></a>]
    </p>
  </div>

  <div style="margin: 1rem 0;">
    <strong>3. 🌐 Translating Human-Centred AI into Real-World Applications</strong><br>
    Developing socially responsive and inclusive AI technologies to address real-world challenges in collaborative work and healthcare, from effective human–robot teaming to AI-based analysis of facial movements for digital assessment and stroke detection.
    <p style="font-size: 0.9em;">
      [<a href="https://doi.org/10.1007/978-3-032-26123-6_21">Miyauchi et al., 2026 <i>ANTS</i></a>]
      [<a href="https://epostersonline.com/aaic2026/poster/4051">Ramnarine et al., 2026 <i>AAIC</i> (Poster)</a>]
    </p>
  </div>
  <p><a href="{{ '/research/' | relative_url }}">Explore my research themes and team &rarr;</a></p>
</div>

---

<style>
.cc-about-highlights {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1.5rem;
  margin: 1rem 0 1.5rem;
}
.cc-about-highlights h3 { margin: 0 0 .65rem; }
.cc-about-highlights ul { margin: 0 0 .65rem; padding-left: 1.2em; }
.cc-about-highlights li { margin-bottom: .35em; }
@media (max-width: 650px) {
  .cc-about-highlights { grid-template-columns: minmax(0, 1fr); gap: 1rem; }
}
</style>

<div class="cc-about-highlights">
  <div>
    <h3>🏆 Selected Funding &amp; Awards</h3>
    <ul>
      <li>Leverhulme Early Career Fellowship, 2021–2024, £95k, PI</li>
      <li>Lord Kelvin/Adam Smith Fellowship, University of Glasgow, 2021–2024, £91k, PI</li>
      <li>EPSRC Challenges in the Wearable Device Circular Economy, 2025, £4k, Co-PI</li>
      <li>Pickford Small Research Award, 2023</li>
      <li>Best Workshop Paper Award (top 10%), <i>IEEE ICRA</i>, 2021</li>
      <li>Elsevier/Vision Research Travel Award (top 1%), 2015</li>
    </ul>
    <p><a href="{{ '/talks/' | relative_url }}">View funding, awards and invited talks &rarr;</a></p>
  </div>
  <div>
    <h3>🌟 Academic &amp; Editorial Leadership</h3>
    <ul>
      <li>Executive Board Member, <a href="https://uk-ras.org.uk/">UK Robotics &amp; Autonomous Systems Network (UK-RAS)</a></li>
      <li>Theme Co-lead, AI &amp; Neuroengineering, <a href="https://sheffield.ac.uk/neuroscience-institute">Neuroscience Institute</a></li>
      <li>Leadership Team Member, <a href="https://sheffield.ac.uk/sheffieldrobotics">Sheffield Robotics</a></li>
      <li>Guest Editor, <i>International Journal of Social Robotics</i></li>
      <li>Editorial Board Member, <a href="https://www.apa.org/pubs/journals/xge"><i>Journal of Experimental Psychology: General</i></a></li>
      <li>Peer Review College Member, <a href="https://www.ukri.org/councils/epsrc/guidance-for-reviewers/peer-review-college/">EPSRC</a></li>
    </ul>
    <p><a href="{{ '/outreach/' | relative_url }}">Explore engagement and collaborations &rarr;</a></p>
  </div>
</div>

<h2>Recent updates</h2>

{% assign updates = site.news | sort: "date" | reverse %}
{% if page.news_featured_only %}
  {% assign updates = updates | where: "featured", true %}
{% endif %}

<div style="max-height: 500px; overflow-y: auto; padding: 10px; border: 1px solid #ccc; border-radius: 8px; background: #f9f9f9;">
  {% for item in updates limit: page.news_limit %}
  <div style="margin-bottom: 1rem; padding: 0.75rem; background: white; border-radius: 6px; box-shadow: 0 2px 4px rgba(0,0,0,0.05);">
    <strong>{{ item.date | date: "%B %Y" }}</strong><br>
    <strong>[{{ item.category }}]</strong> {{ item.content | markdownify | strip | remove: '<p>' | remove: '</p>' }}
  </div>
  {% else %}
  <p>No updates to display yet.</p>
  {% endfor %}
</div>

<p><a href="{{ '/news/' | relative_url }}">See all news →</a></p>
