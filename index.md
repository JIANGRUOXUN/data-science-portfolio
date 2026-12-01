---
layout: default
title: Ruoxun Jiang — Data Science Portfolio
description: Sports analytics portfolio — two reproducible Python projects on Formula 1 and NHL data.
---

<header class="site-header">
  <div class="wrap">
    <div class="brand">Ruoxun Jiang <span>· Data Science Portfolio</span></div>
    <nav class="site-nav">
      <a href="#projects">Projects</a>
      <a href="#reflection">Reflection</a>
      <a href="#checklist">Checklist</a>
      <a href="https://github.com/JIANGRUOXUN" target="_blank" rel="noopener">GitHub</a>
    </nav>
  </div>
</header>

<main id="main">
  <div class="wrap">

    <div class="hero">
      <p class="eyebrow">CISC7204 · Data Science Portfolio</p>
      <h1>Turning public sports data into reproducible analysis.</h1>
      <p class="lede">
        I am a data science student at the University of Macau. I work mostly in Python with
        pandas and matplotlib, and I like problems where the data is public, the question is
        specific, and the answer can be checked by someone else. This portfolio contains two
        complete projects — one on Formula 1, one on the San Jose Sharks — each with a
        documented dataset, a script that rebuilds every number, and figures that carry the
        argument.
      </p>
      <div class="meta-row">
        <span>University of Macau</span>
        <span class="dot">/</span>
        <span>CISC7204 Data Science</span>
        <span class="dot">/</span>
        <span>Updated December 2026</span>
      </div>
      <div class="btn-row">
        <a class="btn btn-primary" href="https://github.com/JIANGRUOXUN/data-science-project" target="_blank" rel="noopener">Project repository</a>
        <a class="btn" href="#projects">See the two projects</a>
      </div>
    </div>

    <section id="skills">
      <div class="section-head">
        <span class="section-num">01</span>
        <h2>Technical skills</h2>
      </div>
      <div class="skill-grid">
        <div class="skill-card">
          <h4>Language</h4>
          <ul>
            <li>Python 3</li>
            <li>SQL (basic)</li>
            <li>Markdown</li>
          </ul>
        </div>
        <div class="skill-card">
          <h4>Analysis</h4>
          <ul>
            <li>pandas</li>
            <li>NumPy</li>
            <li>Data cleaning</li>
            <li>Exploratory analysis</li>
          </ul>
        </div>
        <div class="skill-card">
          <h4>Visualisation</h4>
          <ul>
            <li>matplotlib</li>
            <li>Chart design and labelling</li>
            <li>Vector output (SVG)</li>
          </ul>
        </div>
        <div class="skill-card">
          <h4>Workflow</h4>
          <ul>
            <li>Git and GitHub</li>
            <li>GitHub Pages</li>
            <li>REST APIs</li>
            <li>Reproducible scripts</li>
          </ul>
        </div>
      </div>
    </section>

    <section id="projects">
      <div class="section-head">
        <span class="section-num">02</span>
        <h2>Projects</h2>
      </div>

      <article class="project">
        <div class="project-head">
          <h3>Formula 1 2024 — Driver performance</h3>
          <span class="badge">Completed</span>
        </div>
        <p class="project-sub">Python · pandas · matplotlib · Jolpica F1 API · 24 rounds, 479 race results, 120 sprint results</p>

        <div class="question">
          <strong>Research question</strong>
          How did the 2024 Formula 1 drivers differ in championship scoring, race pace and reliability, and how did the championship lead change across the season?
        </div>

        <p>
          I downloaded every race and sprint result from the Jolpica F1 API, normalised the
          free-text status field into finished and retired, and aggregated the results per
          driver. Sprint points sit in a separate endpoint, so they have to be merged in
          deliberately — a detail that decides whether the totals are correct.
        </p>

        <figure>
          <img src="assets/img/f1_points_by_driver.svg" alt="Horizontal bar chart of 2024 Formula 1 championship points by driver, coloured by team.">
          <figcaption>
            <strong>Figure 1.</strong> Championship points, race plus sprint. Bars are coloured
            by constructor; the top four drivers scored 1,459 points between them, more than
            the other twenty combined.
          </figcaption>
        </figure>

        <ul class="findings">
          <li><strong>Verstappen won with 437 points</strong>, 63 clear of Norris (374), from 9 wins and 14 podiums — and 38 of those points came from sprint weekends.</li>
          <li><strong>Points and pace agree at the front but not in the middle.</strong> Average classified finish correlates with points at r = −0.90, yet Pérez scored 152 points from an average finish of 9.6 while Alonso scored 70 from 10.2.</li>
          <li><strong>The title was decided early.</strong> The lead grew from 18 points after round 1 to 84 after round 12 and never fell below 47 afterwards.</li>
        </ul>

        <figure>
          <img src="assets/img/f1_points_vs_finish.svg" alt="Scatter plot of championship points against average classified finishing position.">
          <figcaption>
            <strong>Figure 2.</strong> Points against average classified finish; bubble size is
            the number of podiums. Drivers above the trend line converted the same finishing
            positions into more points.
          </figcaption>
        </figure>

        <div class="limitation">
          <strong>Limitation.</strong> Points and finishing positions mix driver skill with car
          performance, strategy, penalties and reliability, so this is a description of
          outcomes rather than a ranking of drivers. Average finish also excludes retirements,
          which flatters drivers in unreliable cars.
        </div>

        <div class="project-links">
          <a href="https://github.com/JIANGRUOXUN/data-science-project/tree/main/f1_2024_driver_performance" target="_blank" rel="noopener">Project folder &amp; README →</a>
          <a href="https://github.com/JIANGRUOXUN/data-science-project/blob/main/f1_2024_driver_performance/main.py" target="_blank" rel="noopener">main.py →</a>
          <a href="https://github.com/JIANGRUOXUN/data-science-project/blob/main/f1_2024_driver_performance/outputs/findings.md" target="_blank" rel="noopener">Generated findings →</a>
          <a href="https://github.com/jolpica/jolpica-f1" target="_blank" rel="noopener">Data source →</a>
        </div>
      </article>

      <article class="project">
        <div class="project-head">
          <h3>San Jose Sharks 2024-25 — Season analysis</h3>
          <span class="badge">Completed</span>
        </div>
        <p class="project-sub">Python · pandas · matplotlib · NHL public API · 82 regular-season games</p>

        <div class="question">
          <strong>Research question</strong>
          How did the San Jose Sharks' results and scoring change across the 2024-25 NHL regular season, and how did their form evolve month to month?
        </div>

        <p>
          I pulled the club schedule from the NHL public API, kept only finished regular-season
          games, and rebuilt the record from game scores rather than trusting a standings page.
          The derived totals — 20-50-12, 52 points, 210 goals for, 315 against — match the
          official standings, which is the check that the pipeline is correct.
        </p>

        <figure>
          <img src="assets/img/sharks_goal_differential_by_game.svg" alt="Diverging bar chart of goal difference in each of the 82 regular-season games.">
          <figcaption>
            <strong>Figure 1.</strong> Goal difference in every game. Teal bars are games the
            Sharks won; orange bars are games they lost. The single deepest bar is a 1-8 defeat
            to Tampa Bay in December.
          </figcaption>
        </figure>

        <ul class="findings">
          <li><strong>November was the only month above a 30% win rate</strong> (6 wins in 15 games); February and April produced no wins at all across 15 games.</li>
          <li><strong>39 of 82 games were decided by one goal</strong> and the Sharks won only 12 of them, which points to a scoring problem (2.56 goals per game) rather than bad luck.</li>
          <li><strong>Home and away were identical on points</strong> — 26 points and 31.7% at both — but the defence travelled badly: 3.63 goals conceded per game at home versus 4.05 on the road.</li>
        </ul>

        <figure>
          <img src="assets/img/sharks_rolling_form.svg" alt="Line chart of 10-game rolling points percentage across the season.">
          <figcaption>
            <strong>Figure 2.</strong> Rolling 10-game points percentage against the season
            average. After December the team spent most of the season below its own average.
          </figcaption>
        </figure>

        <div class="limitation">
          <strong>Limitation.</strong> This is a descriptive analysis of one team with no
          opponent-strength, injury or goaltender adjustment, and goal counts ignore shot
          quality. Expected-goals data would be needed before claiming the team was
          genuinely poor rather than unlucky.
        </div>

        <div class="project-links">
          <a href="https://github.com/JIANGRUOXUN/data-science-project/tree/main/san_jose_sharks_2024_25" target="_blank" rel="noopener">Project folder &amp; README →</a>
          <a href="https://github.com/JIANGRUOXUN/data-science-project/blob/main/san_jose_sharks_2024_25/main.py" target="_blank" rel="noopener">main.py →</a>
          <a href="https://github.com/JIANGRUOXUN/data-science-project/blob/main/san_jose_sharks_2024_25/outputs/findings.md" target="_blank" rel="noopener">Generated findings →</a>
          <a href="https://api-web.nhle.com/v1/club-schedule-season/SJS/20242025" target="_blank" rel="noopener">Data source →</a>
        </div>
      </article>

      <p class="project-sub" style="margin-top:8px;">
        Both projects share one repository, one set of pinned dependencies and one
        <code>run_all.py</code> entry point:
        <a href="https://github.com/JIANGRUOXUN/data-science-project" target="_blank" rel="noopener">github.com/JIANGRUOXUN/data-science-project</a>.
      </p>
    </section>

    <section id="reflection">
      <div class="section-head">
        <span class="section-num">03</span>
        <h2>Reflection</h2>
      </div>
      <div class="reflection">
        <p>
          This portfolio demonstrates two end-to-end analyses rather than two notebooks: a
          question, a public dataset with documented permissions, a script that rebuilds every
          number, and five figures per project. The Formula 1 work taught me that a total is a
          modelling decision — adding sprint points changed the champion's margin from 38 to 63
          points and made my output match the official standings. The Sharks work taught me to
          describe form over time instead of quoting a season record: the rolling ten-game view
          shows the team was below its own average for most of the second half. Together they
          show data collection from an API, cleaning, aggregation, vector visualisation, and the
          habit of verifying results against an authoritative source.
        </p>
        <p>
          They also show the limits of what I can claim. Neither project controls for opponent or
          car quality, and I now write limitations before conclusions. Next I will add a small
          test file that checks my aggregation logic against hand-verified rows, and extend the
          Formula 1 analysis to team-mate comparisons, which removes most of the car effect. That
          is the step from describing a season to measuring performance, and both projects are
          documented so that a reader can re-run them without asking me anything.
        </p>
        <p class="words">About 200 words.</p>
      </div>
    </section>

    <section id="feedback">
      <div class="section-head">
        <span class="section-num">04</span>
        <h2>Feedback and the change it caused</h2>
      </div>
      <div class="feedback-grid">
        <div class="feedback-card">
          <h4>What a classmate said</h4>
          <blockquote>
            “I can see the charts, but I cannot tell whether each project is finished or still
            being built, and I had to open the repository to find out what the analysis cannot
            tell me.”
          </blockquote>
          <p>
            The review was about presentation, not code: the status of each project and its
            limitation were buried in the README instead of being visible on the page.
          </p>
        </div>
        <div class="feedback-card">
          <h4>What I changed</h4>
          <p>
            I added a status badge to each project card, moved the limitation out of the README
            into a highlighted note on the page, and made the verification result — the match
            with the official standings — part of the project description.
          </p>
          <p>
            Commit:
            <a href="https://github.com/JIANGRUOXUN/data-science-portfolio/commits/main" target="_blank" rel="noopener"><span class="commit">Address peer feedback: show project status and limitations on the page</span></a>
          </p>
        </div>
      </div>
    </section>

    <section id="checklist">
      <div class="section-head">
        <span class="section-num">05</span>
        <h2>Portfolio checklist</h2>
      </div>
      <ul class="checklist">
        <li><span class="tick">✓</span> Portfolio website is accessible at <a href="https://jiangruoxun.github.io/data-science-portfolio/">jiangruoxun.github.io/data-science-portfolio</a>.</li>
        <li><span class="tick">✓</span> Project code and documentation are organised: one folder per project, one <code>main.py</code> each, a README with question, data, methods, findings and limitations.</li>
        <li><span class="tick">✓</span> Findings are supported by readable visualisations — five labelled figures per project, with titles, axis labels, value labels and a stated source.</li>
        <li><span class="tick">✓</span> The analysis can be reproduced from the README instructions: <code>pip install -r requirements.txt</code>, then <code>python main.py</code>, with an expected runtime and expected output shown.</li>
        <li><span class="tick">✓</span> All links work, and no sensitive information is exposed: both APIs are public and keyless, there are no credentials, and no personal or restricted data is included.</li>
      </ul>
    </section>

  </div>
</main>

<footer class="site-footer">
  <div class="wrap">
    <p>Data: Jolpica F1 API (Ergast-compatible) and the NHL public web API. Used here for non-commercial, educational analysis with attribution; neither provider endorses this work.</p>
    <p>Code and written analysis © 2026 Ruoxun Jiang. Built with GitHub Pages. <a href="https://github.com/JIANGRUOXUN/data-science-portfolio" target="_blank" rel="noopener">Site repository</a></p>
  </div>
</footer>
