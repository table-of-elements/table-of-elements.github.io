---
horizontal: true
lang: de
layout: default
nav: false
permalink: /de/
---

<div class="landing">
  <div class="toe-hero-center">
    <div class="toe-eyebrow">Das Methodensystem für Projekte</div>
    <h1>Orientierung im<br>Methodendschungel</h1>
    <p class="toe-lead">Das Periodensystem der Projektmanagement-Methoden bietet 132 bewährte Werkzeuge, Modelle und Frameworks – geordnet, bewertet und sofort auffindbar.</p>
    <div class="toe-btnrow">
      <a class="btn btn-primary" href="{{ '/de/methoden/' | relative_url }}">Zur Übersicht</a>
      <a class="btn btn-outline-primary" href="{{ '/de/buch-app/' | relative_url }}">Buch &amp; App</a>
    </div>
    <div class="toe-pstrip">
      {% assign toe_home_codes = "MTA,OB,DSM,BBP,BP,DC,AOH,CF" | split: ',' %}
      {% for c in toe_home_codes %}
        {% assign toe_he = site.data.elements | where: "code", c | first %}
        {% if toe_he %}
          {% assign toe_he_img = "assets/img/elements/de/" | append: toe_he.code | append: ".card.png" %}
          <a class="toe-phototile" href="{{ '/de/elements/' | append: toe_he.code | append: '/' | relative_url }}" aria-label="{{ toe_he.title_de }}">
            {% include figure.liquid loading="eager" path=toe_he_img class="img-fluid" width="220" height="220" alt=toe_he.title_de %}
          </a>
        {% endif %}
      {% endfor %}
    </div>
  </div>

  <h2 class="mt-5">So funktioniert's</h2>
  <div class="row row-cols-1 row-cols-md-3 mt-3">
    <div class="col mb-4">
      <div class="card h-100 hoverable">
        <div class="card-body">
          <div class="toe-step-num">1</div>
          <h3 class="card-title">Situation einordnen</h3>
          <p class="card-text">Egal ob Planung, Steuerung, Risiko oder Team &amp; Umfeld – finde einen schnellen Einstieg in die 132 Elemente der Table.</p>
        </div>
      </div>
    </div>
    <div class="col mb-4">
      <div class="card h-100 hoverable">
        <div class="card-body">
          <div class="toe-step-num">2</div>
          <h3 class="card-title">Filtern oder suchen</h3>
          <p class="card-text">Filter nach Kategorie oder suche direkt.</p>
        </div>
      </div>
    </div>
    <div class="col mb-4">
      <div class="card h-100 hoverable">
        <div class="card-body">
          <div class="toe-step-num">3</div>
          <h3 class="card-title">Anwenden</h3>
          <p class="card-text">Vollständige Schritt-für-Schritt-Anleitung in Buch &amp; App.</p>
        </div>
      </div>
    </div>
  </div>
  <div class="text-center mt-3">
    <a class="btn btn-primary" href="{{ '/de/methoden/' | relative_url }}">Alle 132 Methoden ansehen</a>
  </div>

  <h2 class="mt-5">Kostenlos: das Methoden-Poster</h2>
  <div class="card hoverable mt-3">
    <div class="card-body d-flex flex-wrap align-items-center toe-gap-24">
      {% include figure.liquid loading="eager" path="assets/img/toe/poster-preview.png" class="img-fluid toe-poster-preview" width="680" height="481" alt="Vorschau: Methoden-Poster" %}
      <div class="toe-flex-1">
        <h3 class="mt-0">Alle 132 Methoden als Poster</h3>
        <p>Früher im Shop – jetzt kostenlos zum Download, auf Deutsch &amp; Englisch.</p>
        <a class="btn btn-primary" href="{{ '/de/downloads/' | relative_url }}">Zu den Downloads</a>
      </div>
    </div>
  </div>

  <h2 class="mt-5">Neu: der Reference Hub</h2>
  <div class="card hoverable mt-3">
    <div class="card-body d-flex flex-wrap align-items-center toe-gap-24">
      <div class="toe-hub-strip" aria-hidden="true">
        {% for d in site.data.reference_hub %}<span style="background:{{ d.color }}">{{ d.id }}</span>{% endfor %}
      </div>
      <div class="toe-flex-1">
        <h3 class="mt-0">Überblick über 88 Standards und Frameworks verschiedener Herausgeber</h3>
        <p>Von PMBOK und ITIL bis ISO 27000, DSGVO und EU AI Act: Orientierung und Anknüpfungspunkte zu den Regelwerken rund um deine Projekte, vor allem für Schulungszwecke.</p>
        <a class="btn btn-primary" href="{{ '/de/reference-hub/' | relative_url }}">Zum Reference Hub</a>
      </div>
    </div>
  </div>

  <h2 class="mt-5" id="fundament">Das Fundament: Buch &amp; App</h2>
  <div class="row row-cols-1 row-cols-md-2 mt-3">
    <div class="col mb-4">
      <div class="card h-100 hoverable text-center">
        <div class="card-body d-flex flex-column justify-content-center h-100">
          {% include figure.liquid loading="eager" path="assets/img/toe/buchcover.jpg" class="img-fluid rounded toe-book-cover" width="180" height="255" alt="Buchcover: Das Methodensystem für Projekte" %}
          <h3 class="mt-3">Das Methodensystem für Projekte</h3>
          <p class="card-text">Bernhard Schloß &amp; Christian Botta · Hanser Verlag</p>
          <a class="btn btn-outline-primary" href="https://www.hanser-fachbuch.de/Das-Methodensystem-fuer-Projekte/978-3-446-48367-5" target="_blank" rel="noopener">Zum Buch</a>
        </div>
      </div>
    </div>
    <div class="col mb-4">
      <div class="card h-100 hoverable text-center">
        <div class="card-body d-flex flex-column justify-content-center h-100">
          {% include figure.liquid loading="eager" path="assets/img/toe/app-icon.png" class="rounded toe-app-icon" width="64" height="64" alt="PM Elements App-Icon" %}
          <h3 class="mt-3">PM Elements App</h3>
          {% include figure.liquid loading="eager" path="assets/img/toe/app-screenshots.png" class="img-fluid rounded mt-2" width="1200" height="800" alt="PM Elements App – Screenshots iPhone &amp; iPad" %}
          <p class="card-text mt-2">Alle Methoden interaktiv, filterbar, unterwegs.</p>
          <a class="btn btn-outline-primary" href="https://apps.apple.com/at/app/pm-elements/id6738084498" target="_blank" rel="noopener">Im App Store</a>
        </div>
      </div>
    </div>
  </div>

  <h2 class="mt-5">Folge uns</h2>
  <div class="row row-cols-1 row-cols-md-2 mt-3">
    <div class="col mb-4">
      <a class="card h-100 hoverable toe-follow-card" href="https://www.linkedin.com/company/88909321/" target="_blank" rel="noopener">
        <div class="card-body d-flex align-items-center toe-gap-14">
          <svg width="36" height="36" viewBox="0 0 24 24" aria-hidden="true"><rect width="24" height="24" rx="5" fill="#0A66C2"/><path fill="#fff" d="M7.12 9.4H4.56V19h2.56V9.4ZM5.84 5.1a1.49 1.49 0 1 0 0 2.98 1.49 1.49 0 0 0 0-2.98ZM19.44 19h-2.55v-5.02c0-1.2-.02-2.74-1.67-2.74-1.67 0-1.93 1.3-1.93 2.65V19H10.7V9.4h2.45v1.31h.03c.34-.64 1.18-1.32 2.42-1.32 2.59 0 3.07 1.7 3.07 3.92V19Z"/></svg>
          <div>
            <h3 class="card-title mb-1">LinkedIn</h3>
            <p class="card-text">„Element der Woche" &amp; Neuigkeiten – 1.146+ Follower:innen.</p>
          </div>
        </div>
      </a>
    </div>
    <div class="col mb-4">
      <a class="card h-100 hoverable toe-follow-card" href="https://www.youtube.com/@Table-of-Elements_io" target="_blank" rel="noopener">
        <div class="card-body d-flex align-items-center toe-gap-14">
          <svg width="36" height="36" viewBox="0 0 24 24" aria-hidden="true"><rect width="24" height="24" rx="5" fill="#FF0000"/><path fill="#fff" d="M17.8 8.2c-.16-.63-.65-1.12-1.28-1.28C15.4 6.6 12 6.6 12 6.6s-3.4 0-4.52.32c-.63.16-1.12.65-1.28 1.28C6 9.32 6 12 6 12s0 2.68.2 3.8c.16.63.65 1.12 1.28 1.28 1.12.32 4.52.32 4.52.32s3.4 0 4.52-.32c.63-.16 1.12-.65 1.28-1.28.2-1.12.2-3.8.2-3.8s0-2.68-.2-3.8Z"/><path fill="#FF0000" d="M10.4 14.2 14.2 12l-3.8-2.2v4.4Z"/></svg>
          <div>
            <h3 class="card-title mb-1">YouTube</h3>
            <p class="card-text">Methoden im Video erklärt. Kurze, praxisnahe Clips zu einzelnen Elementen des Methodensystems.</p>
          </div>
        </div>
      </a>
    </div>
  </div>

  <h2 class="mt-4">Empfohlen von</h2>
  <div class="mt-4">
    <div class="row row-cols-1 row-cols-md-2">
      <div class="col">
        <a href="https://www.guidobosbach.com">
          <div class="card h-100 hoverable">
            {% include figure.liquid loading="eager" path="assets/img/guido_bosbach.jpg" class="img-fluid rounded mt-4" width="90" height="120" alt="Guido Bosbach" %}
            <div class="card-body">
              <h3 class="card-title">Guido Bosbach</h3>
              <p class="card-text">Die Table of PM Elements ist eine kompakte und zugleich super umfassende Übersicht von Methoden, Konzepten, Tools und Impulsen. Einfach strukturiert, leicht zu handhaben, als Übersicht oder als Hilfestellung für die Arbeit mit (noch eher ungewohnten) Werkzeugen.</p>
              <div class="row ml-1 mr-1 p-0"></div>
            </div>
          </div>
        </a>
      </div>
      <div class="col">
        <a href="https://www.pentaeder.de/projekte/2025/01/28/table-of-elements/">
          <div class="card h-100 hoverable">
            {% include figure.liquid loading="eager" path="assets/img/eberhard_huber.jpg" class="img-fluid rounded mt-4" width="90" height="120" alt="Eberhard Huber" %}
            <div class="card-body">
              <h3 class="card-title">Eberhard Huber</h3>
              <p class="card-text">Ich empfehle die App weil die „Table of Elements „ es auf meine Empfehlungsliste geschafft haben, die ich im Rahmen meiner Vorlesung den Studierenden nahelege. Was mir besonders gefallen hat ist, dass auch begründete Schwierigkeitsgrade angegeben sind. Am Beispiel der „kollegialen Beratung“ wird das deutlich. So einfach die Methodenbeschreibung auch aussehen mag, der Schwierigkeitsgrad ist hoch weil die Teilnehmenden gute Feedback-Kompetenz mitbringen müssen.</p>
              <div class="row ml-1 mr-1 p-0"></div>
            </div>
          </div>
        </a>
      </div>
    </div>
  </div>
</div>
