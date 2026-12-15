---
layout: layouts/base.njk
permalink: /new-year/
title: "New Year, Stronger You: 3 Months for $399 at Alpine CrossFit"
description: "New member offer at Alpine CrossFit in Wheat Ridge: 3 months of Unlimited for $399, paid upfront. Foundations included for people new to CrossFit. Book a free intro to get started."
canonical: "https://alpinecrossfit.com/new-year/"
noindex: true
sitemap: false
# One button only on this page (Lisa, Dec 13): hides the Drop-in buttons
# in the header, footer and phone sticky bar.
singleCta: true
---
{# New Year offer landing page (Q1 2027 paid ads).
   Design and copy: Labyrinth Digital (Elisa), Dec 2026.
   Decisions from Lisa (Dec 13): one button only ("Book a free intro"),
   no regular pricing section on this page, renewal line in the fine print,
   shorter page with logo + menu, offer/reviews/classes.
   When the offer ends: delete this file, the two images in
   /assets/img/offers/, and the banner at the top of content/pages/pricing.md. #}

<style>
  .offer-hero { position: relative; background: var(--color-grit-deep); overflow: hidden; }
  .offer-hero-bg { display: block; width: 100%; height: auto; }
  .offer-hero-copy {
    position: absolute; right: 4%; bottom: 14%; width: 40%;
    text-align: right; color: var(--color-glacier);
  }
  .offer-hero h1 { margin: 0 0 0.5rem; line-height: 0.95; }
  .offer-sub { font-size: clamp(1.1rem, 1.6vw, 1.5rem); font-weight: 600; margin: 0 0 1.5rem; color: var(--color-dune-pale); }
  .offer-sub strong { color: var(--color-glacier); }
  .offer-hero .btn-primary { background: var(--color-dune); border-color: var(--color-dune); color: var(--color-grit-deep); }
  .offer-hero .btn-primary:hover { background: var(--color-dune-light); border-color: var(--color-dune-light); }
  .offer-mobile-img { display: none; }
  .offer-fineprint { font-size: 0.85rem; color: var(--color-text-muted); margin-top: 1rem; }
  .offer-includes { list-style: none; padding: 0; margin: 1.5rem 0 0; display: grid; gap: 0.75rem; grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .offer-includes li { padding-left: 1.5rem; position: relative; }
  .offer-includes li::before { content: "✓"; position: absolute; left: 0; color: var(--color-dune); font-weight: 700; }
  @media (max-width: 860px) {
    .offer-hero-bg { display: none; }
    .offer-hero-copy { position: static; width: auto; text-align: left; padding: 2rem 1.5rem 1.75rem; background: var(--color-ponderosa); }
    .offer-mobile-img { display: block; width: 100%; height: auto; }
    .offer-includes { grid-template-columns: 1fr; }
  }
</style>

<section class="offer-hero">
  <img class="offer-hero-bg" src="/assets/img/offers/new-year-hero-desktop.jpg" alt="An Alpine member pressing a barbell overhead in front of the Alpine mural" width="1440" height="661" loading="eager" fetchpriority="high">
  <div class="offer-hero-copy">
    <h1>New Year,<br>Stronger You.</h1>
    <p class="offer-sub">New Member Offer: <strong>Get 3 Months for $399</strong></p>
    <a class="btn btn-primary btn-lg" href="{{ site.primaryCta.url }}">Book a Free Intro</a>
  </div>
  <img class="offer-mobile-img" src="/assets/img/offers/new-year-hero-mobile.jpg" alt="" width="1440" height="644" loading="lazy">
</section>

<section class="section">
  <div class="container container-narrow">
    <span class="eyebrow">The offer</span>
    <h2 class="section-heading">3 months of Unlimited for $399.</h2>
    <p>Pay for 3 months upfront and train as much as you want. New to CrossFit? Foundations is included, so you learn the movements one-on-one before you jump into class.</p>
    <ul class="offer-includes">
      <li>3 months of Unlimited classes</li>
      <li>Foundations included if you're new</li>
      <li>Wellness center: sauna and cold plunge</li>
      <li>24/7 facility access</li>
    </ul>
    <p class="offer-fineprint">New members only. Paid upfront. After your 3 months, your membership continues at our regular rate. We'll help you pick what fits best.</p>
  </div>
</section>

<section class="section section-forest">
  <div class="container">
    <span class="eyebrow">Member voices</span>
    <h2 class="section-heading">What new members say.</h2>
    <div class="grid grid-3">
      <div class="testimonial">
        <div class="testimonial-stars">★★★★★</div>
        <p class="testimonial-quote">"I have never been in such a supportive fitness environment! Everyone has been so welcoming and helpful to me as someone totally new to CrossFit."</p>
        <div class="testimonial-attribution">— Monica G. · New to CrossFit</div>
      </div>
      <div class="testimonial">
        <div class="testimonial-stars">★★★★★</div>
        <p class="testimonial-quote">"Outstanding CrossFit box! The quality coaches are truly exceptional, providing expert guidance and support."</p>
        <div class="testimonial-attribution">— Taylor W.</div>
      </div>
      <div class="testimonial">
        <div class="testimonial-stars">★★★★★</div>
        <p class="testimonial-quote">"The quality of instruction is excellent, the workouts are varied and well designed, and I've met some really cool people."</p>
        <div class="testimonial-attribution">— Jeff W-B. · Member</div>
      </div>
    </div>
  </div>
</section>

<section class="section">
  <div class="container">
    <span class="eyebrow">What's included</span>
    <h2 class="section-heading">Every class, one membership.</h2>
    <div class="grid-tiles">
      <a class="tile" href="/classes/#crossfit"><span class="tile-title">CrossFit</span><span class="tile-note">Coach-led classes, capped at 15.</span></a>
      <a class="tile" href="/classes/#hybrid"><span class="tile-title">Hybrid / HYROX</span><span class="tile-note">HYROX-style classes and race prep.</span></a>
      <a class="tile" href="/classes/#strong-af"><span class="tile-title">Strong AF</span><span class="tile-note">Coached strength work you can track.</span></a>
      <a class="tile" href="/classes/#downshift"><span class="tile-title">Downshift</span><span class="tile-note">Yoga and recovery, Sunday mornings.</span></a>
      <a class="tile" href="/wellness/"><span class="tile-title">Wellness Center</span><span class="tile-note">Sauna, cold plunge, compression.</span></a>
    </div>
  </div>
</section>

<section class="section section-green">
  <div class="container text-center">
    <h2>Start the year stronger.</h2>
    <p class="hero-dek" style="margin-left:auto;margin-right:auto;">Book a free 30-minute intro. We'll show you around, talk through your goals and get you set up.</p>
    <div class="hero-cta hero-cta-center" style="justify-content:center;">
      <a class="btn btn-lg" style="background:var(--color-grit-deep);color:var(--color-glacier);" href="{{ site.primaryCta.url }}">Book a Free Intro</a>
    </div>
  </div>
</section>
