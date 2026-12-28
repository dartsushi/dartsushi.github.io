---
layout: home
title: research
permalink: /
description: Atsushi Ueda is a theoretical physicist at Ghent University working on tensor networks, generalized symmetries, and quantum field theory.
---

<header class="research-hero">
  <div class="hero-copy">
    <p class="eyebrow">Theoretical physics · Ghent University</p>
    <h1>Atsushi Ueda<span class="name-period">.</span></h1>
    <p class="hero-statement">Tensor networks meet<br>quantum field theory.</p>
    <p class="hero-description">
      I study quantum many-body systems through tensor networks, field theory, and generalized symmetries.
      My recent work connects lattice models of monopole scattering with duality defects, fractional charges,
      and experiments on quantum hardware.
    </p>
    <p class="hero-position"><span class="position-mark" aria-hidden="true"></span> FWO junior postdoctoral fellow <span>since October 2025</span></p>
    <div class="hero-actions">
      <a class="research-button" href="{{ '/publications/' | relative_url }}">Explore the papers <span aria-hidden="true">↗</span></a>
      <a class="text-link" href="{{ '/cv/' | relative_url }}">Short CV <span aria-hidden="true">↗</span></a>
      <a class="text-link" href="mailto:Atsushi.Ueda@ugent.be">Get in touch <span aria-hidden="true">↗</span></a>
    </div>
  </div>
  <div class="hero-portrait">
    {% include figure.liquid path="assets/img/FOTOau.jpg" alt="Atsushi Ueda in Ghent" class="portrait-image" loading="eager" width="1630" height="1630" sizes="(min-width: 768px) 290px, 70vw" %}
    <p class="portrait-caption">Department of Physics and Astronomy<br>Ghent University, Belgium</p>
  </div>
</header>

<section class="research-section recent-section" aria-labelledby="recent-heading">
  <div class="section-heading-row">
    <div>
      <p class="eyebrow">From the notebook</p>
      <h2 id="recent-heading">Recent research</h2>
    </div>
    <a class="text-link" href="{{ '/news/' | relative_url }}">All updates <span aria-hidden="true">↗</span></a>
  </div>
  {% include news.liquid limit=true %}
</section>

<section class="research-section" aria-labelledby="directions-heading">
  <div class="section-heading-row">
    <div>
      <p class="eyebrow">Questions & methods</p>
      <h2 id="directions-heading">What I work on</h2>
    </div>
  </div>
  <div class="research-directions">
    <article class="research-direction">
      <span class="direction-number" aria-hidden="true">01</span>
      <h3>Symmetries<br>& scattering</h3>
      <div>
        <p>How can a particle emerge from an interface with different, even fractional, charges? I explore duality defects, monopole scattering, and lattice realizations of the Maldacena-Ludwig boundary.</p>
        <a class="text-link" href="{{ '/publications/' | relative_url }}#nagano2026latticerealizationfermionrotor">The fermion-rotor model <span aria-hidden="true">↗</span></a>
      </div>
    </article>
    <article class="research-direction">
      <span class="direction-number" aria-hidden="true">02</span>
      <h3>Criticality<br>& conformal data</h3>
      <div>
        <p>I develop ways to read universal physics from finite systems and finite tensor networks: renormalization-group flows, finite-entanglement scaling, and conformal spectra from short imaginary-time evolution.</p>
        <a class="text-link" href="{{ '/publications/' | relative_url }}#numasawa2026fastextractionuniversaldata">Universal data from temporal spectra <span aria-hidden="true">↗</span></a>
      </div>
    </article>
    <article class="research-direction">
      <span class="direction-number" aria-hidden="true">03</span>
      <h3>Tensor networks<br>as a practical tool</h3>
      <div>
        <p>From thermal transitions in two-dimensional quantum systems to chiral fermions on the lattice, I build numerical methods that make field-theory questions accessible to computation.</p>
        <a class="text-link" href="{{ '/publications/' | relative_url }}#vanthilt2026practicalintroductiontensornetwork">A practical guide to TNRKit.jl <span aria-hidden="true">↗</span></a>
      </div>
    </article>
  </div>
</section>

<section class="research-feature" aria-labelledby="feature-heading">
  <div class="feature-copy">
    <p class="eyebrow">Theory → quantum hardware</p>
    <h2 id="feature-heading">When a particle<br>becomes a string.</h2>
    <p>With collaborators, we demonstrated a spin-chain analogue of magnetic monopole scattering on Quantinuum H2: a local excitation crosses a duality defect and becomes a nonlocal string-like excitation.</p>
    <a class="feature-link" href="https://arxiv.org/abs/2611.07960">Read the paper <span aria-hidden="true">↗</span></a>
  </div>
  <div class="feature-diagram">
    {% include scattering_diagram.liquid %}
    <p>A schematic of particle-to-string conversion across a duality defect.</p>
  </div>
</section>

<section class="research-section selected-work" aria-labelledby="selected-heading">
  <div class="section-heading-row">
    <div>
      <p class="eyebrow">A few starting points</p>
      <h2 id="selected-heading">Selected work</h2>
    </div>
    <a class="text-link" href="{{ '/publications/' | relative_url }}">All papers <span aria-hidden="true">↗</span></a>
  </div>
  {% include selected_papers.liquid %}
</section>

<section class="contact-strip" aria-label="Contact and research profiles">
  <div>
    <p class="eyebrow">Let's connect</p>
    <a class="contact-email" href="mailto:Atsushi.Ueda@ugent.be">Atsushi.Ueda@ugent.be <span aria-hidden="true">↗</span></a>
  </div>
  <nav class="profile-links" aria-label="Research profiles">
    <a href="https://scholar.google.com/citations?user=l2mt3nEAAAAJ">Google Scholar</a>
    <a href="https://inspirehep.net/authors/2791177">INSPIRE</a>
    <a href="https://orcid.org/0000-0003-1884-6808">ORCID</a>
    <a href="https://github.com/dartsushi">GitHub</a>
  </nav>
</section>
