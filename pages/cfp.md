---
layout: page
title: Call for Papers
permalink: /cfp/
topic: authors
share-description: Paper submission information and deadlines for CAV 2027.
cover-img: "/assets/img/hero/amsterdam-westerkerk.jpg"
---

<dl class="intro-facts" aria-label="CAV 2027 paper submission facts">
  <div>
    <dt><i class="fa-solid fa-calendar-check" aria-hidden="true"></i> Submission Deadline</dt>
    <dd>Wednesday, January 20, 2027, 23:59 AoE</dd>
  </div>
  <div>
    <dt><i class="fa-solid fa-calendar-days" aria-hidden="true"></i> Main Conference</dt>
    <dd>Wednesday, July 21 through Friday, July 23, 2027</dd>
  </div>
  <div>
    <dt><i class="fa-solid fa-location-dot" aria-hidden="true"></i> Venue</dt>
    <dd><a href="{{ '/venue/' | relative_url }}">{{ site.data.conference.venue.name }}</a>, formerly the {{ site.data.conference.venue.former_name }}, in <a href="{{ '/amsterdam/' | relative_url }}">{{ site.data.conference.venue.city }}</a></dd>
  </div>
</dl>

<div class="lead-copy">
  <p>
    CAV 2027 invites submissions on the theory and practice of computer-aided verification.
    We welcome regular papers, tool papers, and application, industrial experience, and case study papers.
  </p>
</div>

## Important Dates

<p class="table-note" id="deadline-timezone">All deadlines are at 23:59 AoE (Anywhere on Earth).</p>

<table aria-labelledby="important-dates" aria-describedby="deadline-timezone">
  <tbody>
    <tr>
      <td>Full papers due</td>
      <td>{% include deadline-date.html utc="2027-01-21T11:59:00Z" label="Wed, 20 Jan 2027" original="Wednesday, 20 January 2027, 23:59 AoE" %}</td>
    </tr>
    <tr>
      <td>Early rejection notification</td>
      <td><time datetime="2027-03-04">Thu, 4 Mar 2027</time></td>
    </tr>
    <tr>
      <td>Artifact registration (tool papers)</td>
      <td>{% include deadline-date.html utc="2027-03-09T11:59:00Z" label="Mon, 8 Mar 2027" original="Monday, 8 March 2027, 23:59 AoE" %}</td>
    </tr>
    <tr>
      <td>Author response period</td>
      <td>{% include deadline-date.html utc="2027-04-09T11:59:00Z" label="Mon, 5 &ndash; Thu, 8 Apr 2027" original="Monday, 5 April 2027 - Thursday, 8 April 2027, 23:59 AoE" range=true %}</td>
    </tr>
    <tr>
      <td>Author notification</td>
      <td><time datetime="2027-04-23">Fri, 23 Apr 2027</time></td>
    </tr>
    <tr>
      <td>Artifact registration (non-tool papers)</td>
      <td>{% include deadline-date.html utc="2027-04-27T11:59:00Z" label="Mon, 26 Apr 2027" original="Monday, 26 April 2027, 23:59 AoE" %}</td>
    </tr>
    <tr>
      <td>Camera-ready deadline</td>
      <td>{% include deadline-date.html utc="2027-05-19T11:59:00Z" label="Tue, 18 May 2027" original="Tuesday, 18 May 2027, 23:59 AoE" %}</td>
    </tr>
    <tr>
      <td>Early registration deadline</td>
      <td>{% include deadline-date.html utc="2027-05-19T11:59:00Z" label="Tue, 18 May 2027" original="Tuesday, 18 May 2027, 23:59 AoE" %}</td>
    </tr>
    <tr>
      <td>Conference (including workshops)</td>
      <td><time datetime="2027-07-19">Mon, 19</time> &ndash; <time datetime="2027-07-23">Fri, 23 Jul 2027</time>, Amsterdam</td>
    </tr>
  </tbody>
</table>

Note that the artifact registration for tool papers has changed with respect to CAV 2026.

See the [artifact evaluation dates]({{ '/artifacts/' | relative_url }}#important-dates) for artifact registration and submission deadlines.

## Submission Site

Submit your paper through [CAV 2027 HotCRP](https://cav2027.hotcrp.com/).
See the [Submission Instructions]({{ '/submission-instructions/' | relative_url }}) for the requirements for all paper categories.

## Scope

CAV 2027 is the 39th in a series dedicated to the advancement of the theory and practice of computer-aided formal analysis methods for hardware and software systems. The conference covers the spectrum from theoretical results to concrete applications, with an emphasis on practical verification tools and the algorithms and techniques that are needed for their implementation. The proceedings of the conference will be published in the Springer-Verlag Lecture Notes in Computer Science series. A selection of papers is expected to be invited to a special issue of Formal Methods in System Design and the Journal of the ACM.

Topics of interest include but are not limited to:

- Foundations of verification and synthesis (mathematical, logical, automata, games)
- Verification algorithms (model checking, deductive verification)
- Proof assistants and deductive methods
- Specifications and correctness criteria for programs and systems
- SAT, SMT, constraint solving, decision procedures
- Synthesis algorithms (software, hardware, systems)
- Program and software verification (including analysis)
- Hardware verification
- Verification of concurrent and distributed systems
- Verification of hybrid, embedded, and cyber-physical systems
- Abstraction and compositional techniques
- Verification of probabilistic and quantum systems
- Testing and run-time analysis based on verification technology
- Formal methods for AI safety, explainability, and machine learning
- Formal methods for security
- Emerging domains for verification and synthesis, e.g., biology
- Applications and case studies in practice (esp. in industry)

CAV welcomes submissions on theory, algorithms, practice and/or tools.

Submissions on a wide range of topics are sought, particularly ones that identify new research directions. CAV 2027 is not limited to topics discussed in previous instances of the conference. Authors concerned about the appropriateness of a topic may communicate with the conference chairs prior to submission.

## Paper Submission

Paper submissions to CAV fall into one of the following three categories (see more information below):

1. Regular Papers (18 pages max, must be anonymized)
2. Tool Papers (18 pages max, need not be anonymized)
3. Application/Industrial Experience/Case Study Papers
   (10 pages max, need not be anonymized)

Papers can include a clearly marked appendix, which reviewers are not obliged to read.
The [submission page limits]({{ '/submission-instructions/' | relative_url }}#page-limits) exclude references, appendices, the data-availability statement, and the AI declaration.

See the [artifact requirements](#artifacts) for each paper category.

Papers in all categories must be submitted by **January 20, 2027** AoE, and should be in [LNCS format](https://link.springer.com/series/558/information-for-authors-and-editors). Note [Springer's guidelines regarding AI Authorship](https://www.springer.com/gp/editorial-policies/artificial-intelligence--ai-/25428500). Simultaneous submission to other conferences with proceedings or submission of material that has already been published elsewhere is not allowed.

The number of submissions per author is limited to 5 (five).
This refers to the total number of paper submissions over all three paper categories.

## Camera-Ready Versions

Detailed instructions will be provided by mail to authors of accepted papers.

Page Limits (excl. bibliography and data availability statement):

- Regular papers and tool papers: up to 20 pages
- Application papers: up to 12 pages

These limits include 2 extra pages to help incorporate reviewer feedback.

## Two-Stage Review Process

CAV 2027 continues to implement a two-stage reviewing process. In the first stage, each paper will get two reviews. Papers with sufficient support by the reviewers will proceed to the next stage, where they will receive two additional reviews; other papers will be rejected early. Authors whose papers will go into the second stage will have the option to respond to reviewer comments in a rebuttal phase.

## Artifacts

Artifact registration and submission deadlines are listed on the [Artifact Evaluation]({{ '/artifacts/' | relative_url }}) page.

Authors are encouraged to consult [SIGPLAN's Empirical Evaluation Guidelines](https://www.sigplan.org/Resources/EmpiricalEvaluation/) when reporting on empirical results.

### Regular Papers and Application/Industrial/Case Study Papers

Authors of accepted papers in these categories will be invited (but are not required) to submit a relevant artifact for evaluation by the artifact evaluation (AE) committee. The final acceptance of these papers is _not_ conditional on the AE outcome. Authors should indicate, however, at paper submission time whether or not they plan to submit an artifact if their paper is accepted. Information on artifact intent will be shared with reviewers.

### Tool Papers

*Note the change with respect to CAV 2026.*

Submission of an artifact is **mandatory** for tool papers. A tool paper will only be accepted if it passes both the regular paper review process and the AE process. An exemption from the mandatory AE requirement may be granted in exceptional cases, but must be explicitly applied for by the authors at submission time, stating the reasons why an artifact cannot be provided. The exemption is at the discretion of the PC chairs and AE chairs.

## Regular Papers

Regular papers should contain original research and sufficient detail to assess the merits and relevance of the contribution. Papers will be evaluated on the basis of a combination of correctness, technical depth, significance, novelty, clarity, and transparency.

Regular papers are subject to a double-blind review process, which means that author names and affiliations must be omitted from the submission. Additionally, if a submission refers to prior work done by the authors, the reference should be made in the third person. These are firm submission requirements, and any submission that does not conform to these requirements will be rejected without review.

See the [double-blind submission policy]({{ '/submission-instructions/' | relative_url }}#double-blind-submissions) for guidance on sharing drafts, including on arXiv.

## Tool Papers

*Please note that the criteria and requirements for tool papers have changed this year.*

Tool papers should describe a novel, or a new version of a software tool, that is of wide interest and usefulness to the CAV community. Tool papers do not have to include novel research. The expectation is that the correctness and utility of the tool is backed up by citation(s) to refereed original work. Reports of significant impact, applications of tools, or significant tool updates since their original publication are strongly encouraged. Reports about tools in an industrial setting are strongly encouraged. We welcome tool papers with a solid validation.

A tool paper should clearly describe the importance of the tool and the problem it is solving, brief related work, any distinctive features, and (if possible) an empirical evaluation, comparing with other work as appropriate. The paper should describe the relevant features in sufficient detail to enable their integration or reuse in other tools.

Tool papers have the same page limit as regular papers (18 pages max at submission, up to 20 pages camera-ready) and follow a single-blind review process. They do NOT need to be anonymized.

**Artifact evaluation is mandatory for this category**: acceptance requires passing both the paper review process and the AE process. Authors unable to submit an artifact must apply for an exemption at submission time.

## Application/Industrial Experience/Case Study Papers

This category covers both practical applications of algorithms or previously published theoretical results, and reports on the use of formal verification techniques in industrial settings or application domains. Papers do not necessarily need to present original research results but are expected to contain a novel application, extension, or transfer of formal methods techniques, together with an evaluation of these techniques in the chosen setting. Reports of significant impact since a technique's original publication are strongly encouraged, as are papers discussing the unique challenges of transferring research ideas to a real-world setting and reflecting on lessons learned from the technology transfer experience.

Papers in this category should clearly describe the importance of the problem being addressed, brief related work, any distinctive features, and, where applicable, an empirical evaluation comparing with other work. Artifacts for papers in this category are encouraged, but not mandatory.

Papers in this category follow a single-blind review process. They do NOT need to be anonymized.

## Contact

For questions please contact the PC chairs by sending an e-mail to: [Cav2027@lists.utwente.nl](mailto:Cav2027@lists.utwente.nl)

{% assign pc_chairs = site.data.organizers.roles | where: "title", "General Chairs + PC Chairs" %}

{% include organizer-grid.html roles=pc_chairs featured_title="PC Chairs" heading_level=3 %}

<nav class="page-related-links" aria-label="Related author pages">
  <span class="page-related-links__label">See also:</span>
  <ul class="page-related-links__list" role="list">
    <li class="page-related-links__item"><a href="{{ '/submission-instructions/' | relative_url }}">Submission Instructions</a></li>
    <li class="page-related-links__item"><a href="{{ '/cfw/' | relative_url }}">Call for Workshops</a></li>
    <li class="page-related-links__item"><a href="{{ '/artifacts/' | relative_url }}">Artifact Evaluation</a></li>
  </ul>
</nav>
