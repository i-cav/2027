---
layout: page
title: CAV 2027
subtitle: 39th International Conference on Computer-Aided Verification
cover-img: "/assets/img/kit-royal-tropical-institute.jpg"
---
{% include homepage-cta.html %}

<section class="callout" aria-labelledby="keynote-announcement-heading">
  <span class="callout__label" id="keynote-announcement-heading">Keynote speakers</span>
  <p>We're pleased to announce {% for speaker in site.data.keynotes %}{% if forloop.last and forloop.length > 1 %} and {% elsif forloop.first == false %}, {% endif %}{{ speaker.name }}{% endfor %} as our <a href="{{ '/keynotes/' | relative_url }}">keynote speakers</a>.</p>
</section>

<div class="lead-copy">
  <p>CAV 2027 is the 39th edition of CAV, and takes place&mdash;for the first time ever&mdash;in the Netherlands.</p>
  <p>The conference spans theoretical results, algorithms, implementation techniques, and concrete applications, with a strong emphasis on practical verification tools.</p>
  <p>CAV continues to spur progress in hardware and software verification while broadening its scope to emerging domains, including machine learning, quantum verification, autonomous systems, and computer security.</p>
  <p>CAV's first Dutch edition connects the conference with a deep local tradition in computing, including <a href="https://en.wikipedia.org/wiki/Edsger_W._Dijkstra">Edsger W. Dijkstra</a>'s lasting influence on programming, algorithms, and formal reasoning.</p>
  <p>The conference will take place in <a href="{{ '/amsterdam/' | relative_url }}">Amsterdam</a> at <a href="{{ '/venue/' | relative_url }}">{{ site.data.conference.venue.name }}</a>, formerly the {{ site.data.conference.venue.former_name }}, a historic venue beside Oosterpark and within easy reach of the city's canals, museums, cafes, restaurants, and public transport.</p>
</div>

<section class="important-dates" aria-labelledby="important-dates-heading">
  <h2 id="important-dates-heading">Important Dates</h2>
  <p>All deadlines are AoE (Anywhere on Earth).</p>

  <div class="important-dates__list">
    <a class="important-dates__item topic-authors" href="{{ '/cfp/' | relative_url }}#important-dates">
      <span class="important-dates__label">Submission deadline</span>
      <span class="important-dates__value">
        <span class="important-dates__date">Wednesday, 20 January 2027</span>
      </span>
    </a>
    <a class="important-dates__item topic-authors" href="{{ '/cfp/' | relative_url }}#important-dates">
      <span class="important-dates__label">Early rejection notification</span>
      <time class="important-dates__value" datetime="2027-03-04">Thursday, 4 March 2027</time>
    </a>
    <a class="important-dates__item topic-authors" href="{{ '/cfp/' | relative_url }}#important-dates">
      <span class="important-dates__label">Response period</span>
      <span class="important-dates__value">Monday, 5 April 2027 &ndash; Thursday, 8 April 2027</span>
    </a>
    <a class="important-dates__item topic-authors" href="{{ '/cfp/' | relative_url }}#important-dates">
      <span class="important-dates__label">Notification</span>
      <span class="important-dates__value">Friday, 23 April 2027</span>
    </a>
    <a class="important-dates__item topic-attend" href="{{ '/registration/' | relative_url }}">
      <span class="important-dates__label">Early registration deadline</span>
      <span class="important-dates__value">Tuesday, 18 May 2027</span>
    </a>
  </div>
</section>

<section class="quick-link-directory" aria-labelledby="quick-link-directory-heading">
  <h2 id="quick-link-directory-heading">Quick Links</h2>

  <div class="quick-link-directory__grid">
    <nav class="quick-link-directory__group topic-authors" aria-labelledby="quick-links-authors">
      <h3 id="quick-links-authors">Authors</h3>
      <div class="quick-link-directory__links">
        <a class="quick-link-directory__link" href="{{ '/cfp/' | relative_url }}">Call for Papers</a>
        <a class="quick-link-directory__link" href="{{ '/submission-instructions/' | relative_url }}">Submission Instructions</a>
        <a class="quick-link-directory__link" href="{{ '/cfw/' | relative_url }}">Call for Workshops</a>
        <a class="quick-link-directory__link" href="{{ '/artifacts/' | relative_url }}">Artifact Evaluation</a>
      </div>
    </nav>

    <nav class="quick-link-directory__group topic-program" aria-labelledby="quick-links-program">
      <h3 id="quick-links-program">Program</h3>
      <div class="quick-link-directory__links">
        <a class="quick-link-directory__link" href="{{ '/program/' | relative_url }}">Program Overview</a>
        <a class="quick-link-directory__link" href="{{ '/keynotes/' | relative_url }}">Keynotes</a>
        <a class="quick-link-directory__link" href="{{ '/program/' | relative_url }}#workshops-heading">Workshops</a>
        <a class="quick-link-directory__link" href="{{ '/mentoring-workshop/' | relative_url }}">Mentoring Workshop</a>
      </div>
    </nav>

    <nav class="quick-link-directory__group topic-attend" aria-labelledby="quick-links-attend">
      <h3 id="quick-links-attend">Attend</h3>
      <div class="quick-link-directory__links">
        <a class="quick-link-directory__link" href="{{ '/registration/' | relative_url }}">Registration</a>
        <a class="quick-link-directory__link" href="{{ '/hotels/' | relative_url }}">Hotels</a>
        <a class="quick-link-directory__link" href="{{ '/venue/' | relative_url }}">Venue</a>
        <a class="quick-link-directory__link" href="{{ '/amsterdam/' | relative_url }}">Amsterdam</a>
      </div>
    </nav>

    <nav class="quick-link-directory__group topic-organization" aria-labelledby="quick-links-organization">
      <h3 id="quick-links-organization">Organization</h3>
      <div class="quick-link-directory__links">
        <a class="quick-link-directory__link" href="{{ '/organizing-committee/' | relative_url }}">Organizing Committee</a>
        <a class="quick-link-directory__link" href="{{ '/program-committee/' | relative_url }}">Program Committee</a>
        <a class="quick-link-directory__link" href="{{ '/sponsors/' | relative_url }}">Financial Support</a>
      </div>
    </nav>
  </div>
</section>

<div class="home-supporters">
  <section aria-labelledby="sponsors-heading">
    <h2 id="sponsors-heading">Sponsors</h2>
    {% include supporter-grid.html supporters=site.data.supporters.sponsors compact=true %}
  </section>
  <section aria-labelledby="financial-support-heading">
    <h2 id="financial-support-heading">Financial support</h2>
    {% include supporter-grid.html supporters=site.data.supporters.financial_support compact=true %}
  </section>
</div>

<nav class="previous-conferences" aria-label="Previous CAV conferences">
  <span>Previous editions:</span>
  <a href="https://conferences.i-cav.org/2026/">CAV 2026</a>
  <span aria-hidden="true">&middot;</span>
  <a href="https://conferences.i-cav.org/2025/">CAV 2025</a>
  <span aria-hidden="true">&middot;</span>
  <span aria-label="More previous editions">...</span>
</nav>
