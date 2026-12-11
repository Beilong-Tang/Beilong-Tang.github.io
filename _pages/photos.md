---
layout: page
title: Photos
permalink: /photos/
nav: true
nav_order: 8
---

<style>
  .photo-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
    gap: 1.5rem;
  }
  .photo-card figure { margin: 0; }
  .photo-card img {
    width: 100%;
    aspect-ratio: 1 / 1;
    object-fit: cover;
    border-radius: 6px;
  }
  .photo-card picture {
    display: block;
    aspect-ratio: 1 / 1;
    border-radius: 6px;
    background: linear-gradient(90deg, var(--global-bg-color) 0%, rgba(128, 128, 128, 0.18) 50%, var(--global-bg-color) 100%);
    background-color: rgba(128, 128, 128, 0.12);
    background-size: 200% 100%;
    animation: photo-shimmer 1.2s ease-in-out infinite;
  }
  .photo-card.loaded picture { animation: none; background: none; }
  @keyframes photo-shimmer { 0% { background-position: 100% 0; } 100% { background-position: -100% 0; } }
  .photo-card img { cursor: zoom-in; opacity: 0; transition: opacity 0.4s; }
  .photo-card.loaded img { opacity: 1; }
  .photo-card.loaded img:hover { opacity: 0.85; }
  .photo-spinner {
    display: none;
    position: absolute;
    top: 50%;
    left: 50%;
    width: 48px;
    height: 48px;
    margin: -24px 0 0 -24px;
    border: 4px solid rgba(255, 255, 255, 0.25);
    border-top-color: #fff;
    border-radius: 50%;
    animation: photo-spin 0.8s linear infinite;
  }
  .photo-lightbox.loading .photo-spinner { display: block; }
  .photo-lightbox.loading #photo-lightbox-img { visibility: hidden; }
  @keyframes photo-spin { to { transform: rotate(360deg); } }
  .photo-lightbox {
    display: none;
    position: fixed;
    inset: 0;
    z-index: 2000;
    background: rgba(0, 0, 0, 0.92);
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 3.5rem 1rem 1rem;
  }
  .photo-lightbox.open { display: flex; }
  .photo-lightbox img {
    max-width: 100%;
    max-height: calc(100vh - 9rem);
    object-fit: contain;
  }
  .photo-lightbox-info { color: #eee; text-align: center; margin-top: 0.75rem; }
  .photo-lightbox-info .photo-date { color: #aaa; }
  .photo-lightbox-bar {
    position: absolute;
    top: 0.75rem;
    right: 1rem;
    display: flex;
    gap: 0.75rem;
  }
  .photo-lightbox-bar a, .photo-lightbox-bar button {
    color: #fff;
    background: rgba(255, 255, 255, 0.15);
    border: none;
    border-radius: 4px;
    padding: 0.4rem 0.8rem;
    font-size: 0.9rem;
    cursor: pointer;
    text-decoration: none;
  }
  .photo-lightbox-bar a:hover, .photo-lightbox-bar button:hover { background: rgba(255, 255, 255, 0.3); }
  .photo-caption {
    margin: 0.5rem 0 0;
    font-weight: 500;
  }
  .photo-date {
    margin: 0;
    font-size: 0.85rem;
    color: var(--global-text-color-light);
  }
</style>

{% comment %}
  Photos are read straight from assets/img/photos/.
  Name each file YYYY_MM_DD_your_caption.jpg, e.g. 2026_09_11_sky_happiness_retreat.jpg
  -> date "September 11, 2026", caption "Sky Happiness Retreat".
{% endcomment %}
{% assign photo_exts = ".jpg,.jpeg,.png,.gif,.webp,.JPG,.JPEG,.PNG" | split: "," %}
{% assign photos = site.static_files | where_exp: "f", "f.path contains '/assets/img/photos/'" | sort: "name" | reverse %}
{% assign photo_count = 0 %}
{% for f in photos %}{% if photo_exts contains f.extname %}{% assign photo_count = photo_count | plus: 1 %}{% endif %}{% endfor %}
{% if photo_count > 0 %}
<div class="photo-grid">
  {% for f in photos %}
  {% unless photo_exts contains f.extname %}{% continue %}{% endunless %}
  {% assign photo_path = f.path | remove_first: "/" %}
  {% assign parts = f.basename | split: "_" %}
  {% assign photo_date = "" %}
  {% assign caption_parts = parts %}
  {% if parts.size >= 3 and parts[0].size == 4 %}
    {% assign photo_date = parts[0] | append: "-" | append: parts[1] | append: "-" | append: parts[2] | date: "%B %-d, %Y" %}
    {% assign caption_parts = parts | slice: 3, parts.size %}
  {% endif %}
  {% assign photo_caption = "" %}
  {% for w in caption_parts %}
    {% assign first = w | slice: 0 | upcase %}
    {% assign rest = w | slice: 1, w.size %}
    {% assign photo_caption = photo_caption | append: first | append: rest | append: " " %}
  {% endfor %}
  {% assign photo_caption = photo_caption | strip %}
  <div class="photo-card" data-full="{{ f.path | relative_url }}" data-caption="{{ photo_caption | escape }}" data-date="{{ photo_date }}">
    {% include figure.liquid loading="lazy" path=photo_path alt=photo_caption sizes="(min-width: 768px) 33vw, 95vw" %}
    {% if photo_caption != "" %}<p class="photo-caption">{{ photo_caption }}</p>{% endif %}
    {% if photo_date != "" %}<p class="photo-date">{{ photo_date }}</p>{% endif %}
  </div>
  {% endfor %}
</div>

<div class="photo-lightbox" id="photo-lightbox" role="dialog" aria-modal="true">
  <div class="photo-lightbox-bar">
    <a id="photo-lightbox-newtab" href="#" target="_blank" rel="noopener"><i class="fa-solid fa-up-right-from-square"></i> Open in new tab</a>
    <button type="button" id="photo-lightbox-close" aria-label="Close"><i class="fa-solid fa-xmark"></i> Close</button>
  </div>
  <div class="photo-spinner" aria-label="Loading"></div>
  <img id="photo-lightbox-img" src="" alt="">
  <div class="photo-lightbox-info">
    <p class="photo-caption" id="photo-lightbox-caption"></p>
    <p class="photo-date" id="photo-lightbox-date"></p>
  </div>
</div>

<script>
  (function () {
    var box = document.getElementById("photo-lightbox");
    var img = document.getElementById("photo-lightbox-img");
    var link = document.getElementById("photo-lightbox-newtab");
    document.querySelectorAll(".photo-card").forEach(function (card) {
      var t = card.querySelector("img");
      if (!t) return;
      var done = function () { card.classList.add("loaded"); };
      if (t.complete && t.naturalWidth) done();
      else { t.addEventListener("load", done); t.addEventListener("error", done); }
    });
    img.addEventListener("load", function () { box.classList.remove("loading"); });
    img.addEventListener("error", function () { box.classList.remove("loading"); });
    function close() { box.classList.remove("open"); img.src = ""; document.body.style.overflow = ""; }
    document.querySelectorAll(".photo-card img").forEach(function (thumb) {
      thumb.addEventListener("click", function () {
        var card = thumb.closest(".photo-card");
        box.classList.add("loading");
        img.src = card.dataset.full;
        img.alt = card.dataset.caption;
        link.href = card.dataset.full;
        document.getElementById("photo-lightbox-caption").textContent = card.dataset.caption;
        document.getElementById("photo-lightbox-date").textContent = card.dataset.date;
        box.classList.add("open");
        document.body.style.overflow = "hidden";
      });
    });
    document.getElementById("photo-lightbox-close").addEventListener("click", close);
    box.addEventListener("click", function (e) { if (e.target === box) close(); });
    document.addEventListener("keydown", function (e) { if (e.key === "Escape") close(); });
  })();
</script>
{% else %}
<p>No photos yet.</p>
{% endif %}
