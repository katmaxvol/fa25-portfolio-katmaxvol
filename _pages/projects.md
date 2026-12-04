---
layout: default
title: Kat Volkova - Portfolio
permalink: /projects/
---

<div class="gallery-container">
  <div class="project-gallery">
    {% for project in site.projects %}
      {% assign sem = project.semester | downcase | strip | replace: " ", "-" %}
      <div class="gallery-item trading-card {{ sem }}" data-semester="{{ sem }}">
        <a href="{{ project.url | relative_url }}">
          
          <!-- Top Card Header -->
          <div class="card-header">
            <span class="card-title">{{ project.title }}</span>
            {% if project.course %}
              <span class="card-badge">{{ project.course }}</span>
            {% endif %}
          </div>

          <!-- Framed Artwork -->
          <div class="card-art">
            <img src="{{ project.image | relative_url }}" alt="{{ project.title }}" />
          </div>

          <!-- Semester Edition Strip -->
          {% if sem == "junior-fall" %}
            <div class="card-type-line">Junior Fall • Fall 2025</div>
          {% elsif sem == "junior-spring" %}
            <div class="card-type-line">Junior Spring • Spring 2026</div>
          {% elsif sem == "senior-fall" %}
            <div class="card-type-line">Senior Fall • Fall 2026</div>
          {% elsif sem == "senior-spring" %}
            <div class="card-type-line">Senior Spring • Spring 2027</div>
          {% endif %}

          <!-- Flavor / Description Box -->
          <div class="card-body">
            {% if project.description %}
              <p class="project-description">{{ project.description }}</p>
            {% endif %}
          </div>

          <!-- Bottom Stats / Skills Row -->
          {% if project.technologies %}
            <div class="card-footer">
              {% for tech in project.technologies %}
                <span class="stat-pill">{{ tech }}</span>
              {% endfor %}
            </div>
          {% endif %}

        </a>
      </div>
    {% endfor %}
  </div>
</div>
