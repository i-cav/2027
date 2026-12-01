---
layout: page
title: Mentoring Workshop
permalink: /mentoring-workshop/
topic: program
sponsorship_roles:
  - title: Sponsorship Chair
    people:
      - name: Grigory Fedyukovich
        url: https://www.cs.fsu.edu/~grigory/
        affiliation: Florida State University
        email: grigory@cs.fsu.edu
        photo: /assets/img/organizers/grigory-fedyukovich.jpg
        photo_source: https://www.cs.fsu.edu/~grigory/Grisha2016.jpg
---

{% assign workshop = site.data.program.events | where: 'id', 'vmw' | first %}
<p class="lead-copy">{% include program-date.html event=workshop %}</p>

<p>{{ workshop.description | escape }}</p>

## Contact

{% assign workshop_chairs = site.data.organizers.roles | where: 'title', 'Mentoring Workshop Chairs' %}

{% include organizer-grid.html roles=workshop_chairs featured=true featured_title="Workshop Chairs" heading_level=3 show_email=true %}

{% include organizer-grid.html roles=page.sponsorship_roles heading_level=3 show_email=true %}
