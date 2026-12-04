---
layout: default
title: Kat Volkova - Portfolio
permalink: /projects/
---

<div class="gallery-container">
  <div class="project-gallery">
    {% for project in site.projects %}
      <div class="gallery-item trading-card" data-year="{{ project.year | downcase }}">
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
          <!-- Academic Year Edition Strip -->
          {% if project.sem == "junior fall" %}
            <div class="card-type-line">Junior Year, Fall 2025</div>
          {% elsif project.sem == "junior spring" %}
            <div class="card-type-line">Junior Year, Spring 2026</div>
          {% elsif project.sem == "senior fall" %}
            <div class="card-type-line">Senior Year, Fall 2026</div>
          {% elsif project.sem == "senior spring" %}
            <div class="card-type-line">Senior Year, Spring 2027</div>
          {% endif %}
          <!-- Flavor / Description Box -->
          <div class="card-body">
            {% if project.description %}
              <p class="project-description">{{ project.description }}</p>
            {% endif %}
          </div>
          <!-- Bottom Stats / Skills Row -->
          {% if project.skills %}
            <div class="card-footer">
              {% for skill in project.skills %}
                <span class="stat-pill">{{ skill }}</span>
              {% endfor %}
            </div>
          {% endif %}
        </a>
      </div>
    {% endfor %}
  </div>
</div>
