---
title: Releases
---

# Jakarta EE releases

The Jakarta EE Specification Committee approves each release of the Jakarta EE Platform. The final specifications,
with their API documentation, are on the [Jakarta EE Specifications]({{ site.links.specifications }}) page. The release
plans and FAQs below describe how each release was planned and run.

{% for r in site.data.releases %}
<div class="jee-release{% if r.status == 'in-progress' %} jee-release-next{% endif %}" id="jakarta-ee-{{ r.version | replace: '.', '-' }}">
  <div class="jee-release-head">
    <h2>Jakarta EE {{ r.version }}</h2>
    {% if r.status == 'in-progress' %}
    <span class="jee-tag jee-tag-progress">In progress</span>
    {% else %}
    <span class="jee-tag jee-tag-released"><i class="fa fa-check"></i> Approved {{ r.approved | date: "%B %-d, %Y" }}</span>
    {% endif %}
  </div>
  {% if r.summary %}<p>{{ r.summary }}</p>{% endif %}
  <ul class="jee-release-links">
    {% if r.page %}<li><a href="{{ r.page | relative_url }}"><i class="fa fa-info-circle"></i> Overview</a></li>{% endif %}
    {% if r.plan %}<li><a href="{{ r.plan | relative_url }}"><i class="fa fa-map-o"></i> Release plan</a></li>{% endif %}
    {% if r.core_plan %}<li><a href="{{ r.core_plan | relative_url }}"><i class="fa fa-map-o"></i> Core Profile release plan</a></li>{% endif %}
    {% if r.faq %}<li><a href="{{ r.faq | relative_url }}"><i class="fa fa-question-circle"></i> Release plan FAQ</a></li>{% endif %}
    {% if r.retrospective %}<li><a href="{{ r.retrospective | relative_url }}"><i class="fa fa-file-pdf-o"></i> Community retrospective</a></li>{% endif %}
    <li><a href="{{ r.spec }}"><i class="fa fa-file-text-o"></i> Specification{% if r.status == 'in-progress' %} (under development){% endif %}</a></li>
    {% if r.apidocs %}<li><a href="{{ r.apidocs }}"><i class="fa fa-code"></i> API docs</a></li>{% endif %}
  </ul>
</div>
{% endfor %}
