---
title: Jakarta EE Platform
hero: true
---

{% include release-cards.html %}

{% assign jee_minutes = site.pages | where_exp: "p", "p.path contains 'minutes/20'" | sort: "path" | reverse %}

<section class="jee-section">
<div class="jee-split">
<div markdown="1">

## The umbrella specification of Jakarta EE

The Jakarta EE Platform specification defines the Jakarta EE platform. It doesn't define the Jakarta EE APIs directly.
Instead, it includes them by reference to the other Jakarta specifications and defines how they all fit together.
The Platform project also develops the Jakarta EE Web Profile specification.

<ul class="fa-ul jee-checks">
  <li><i class="fa-li fa fa-check"></i>Which specifications, and which versions of them, make up the Platform and the Web Profile</li>
  <li><i class="fa-li fa fa-check"></i>Platform-wide requirements for security, deployment, transactions and interoperability</li>
  <li><i class="fa-li fa fa-check"></i>The release plan and schedule each Jakarta EE release follows</li>
  <li><i class="fa-li fa fa-check"></i>Rules for compatibility, versioning and annotations across the specifications</li>
</ul>

The official home of all Jakarta EE specifications and their API documentation is the
[Jakarta EE Specifications]({{ site.links.specifications }}) page.

</div>
<div markdown="1">

<div class="jee-panel" markdown="1">

### <i class="fa fa-calendar"></i> Latest platform calls

The Platform project holds regular calls. The minutes record who attended, what was discussed and what was decided.

<ul class="jee-minutes-latest">
{% for p in jee_minutes limit: 4 %}
  <li><a href="{{ p.url | relative_url }}">{{ p.name | remove: '.md' | date: "%B %-d, %Y" }}</a></li>
{% endfor %}
</ul>

<a class="btn btn-default btn-sm" href="{{ '/minutes/minutes.html' | relative_url }}">All meeting minutes</a>

</div>

<div class="jee-panel" markdown="1">

### <i class="fa fa-comments"></i> Get involved

Follow the project, and take part in the discussion, on the
[jakartaee-platform-dev mailing list]({{ site.links.mailinglist }}).
Issues and pull requests for the specifications are on [GitHub]({{ site.links.source }}).

</div>

</div>
</div>
</section>

<section class="jee-section">
<h2>Releases</h2>
<p class="jee-lead">The release plans, FAQs and final specifications of each Jakarta EE release.</p>
<div class="jee-tiles">
{% for r in site.data.releases %}
  {% if r.page %}{% assign jee_href = r.page | relative_url %}{% else %}{% assign jee_href = r.spec %}{% endif %}
  <a class="jee-tile{% if r.status == 'in-progress' %} jee-tile-next{% endif %}" href="{{ jee_href }}">
    <h3>Jakarta EE {{ r.version }}{% if r.status == 'in-progress' %} <span class="jee-tag jee-tag-progress">In progress</span>{% endif %}</h3>
    <p>{% if r.approved %}Approved {{ r.approved | date: "%B %Y" }}{% else %}Under development{% endif %}</p>
  </a>
{% endfor %}
</div>
</section>

<section class="jee-section">
<h2>Explore</h2>
<div class="jee-tiles">
  <a class="jee-tile" href="{{ '/Specifications.html' | relative_url }}">
    <i class="fa fa-th-list"></i>
    <h3>Specifications</h3>
    <p>The repository and the latest specification of every Jakarta EE specification project.</p>
  </a>
  <a class="jee-tile" href="{{ '/guidelines/' | relative_url }}">
    <i class="fa fa-compass"></i>
    <h3>Guidelines</h3>
    <p>Compatibility requirements, versioning, annotation rules and publishing XML schemas.</p>
  </a>
  <a class="jee-tile" href="{{ '/minutes/minutes.html' | relative_url }}">
    <i class="fa fa-calendar"></i>
    <h3>Meeting minutes</h3>
    <p>Minutes of the platform calls since 2019.</p>
  </a>
  <a class="jee-tile" href="{{ site.links.source }}">
    <i class="fa fa-github"></i>
    <h3>Source code</h3>
    <p>The Platform and Web Profile specifications, issues and pull requests on GitHub.</p>
  </a>
</div>
</section>
