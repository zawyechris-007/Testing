<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Zaw Ye — Data Analyst Portfolio</title>

  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap"
    rel="stylesheet"
  />

  <style>
    :root {
      --nav-bg: #eceee6;
      --nav-text: #1c2026;
      --nav-muted: #5f666f;
      --bg-top: #373c44;
      --bg-mid: #1a1f26;
      --bg-deep: #0b0e12;
      --bg-alt: #10151c;
      --card-bg: rgba(255, 255, 255, 0.04);
      --card-hover: rgba(255, 255, 255, 0.065);
      --card-border: rgba(255, 255, 255, 0.11);
      --headline: #eaecdf;
      --text: #f3f5f8;
      --text-muted: #a9b3c1;
      --accent: #38bdf8;
      --accent-soft: rgba(56, 189, 248, 0.12);
      --accent-border: rgba(56, 189, 248, 0.35);
      --accent-glow: rgba(56, 189, 248, 0.35);
      --available: #4ade80;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: "Plus Jakarta Sans", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: var(--bg-deep);
      color: var(--text);
      line-height: 1.65;
      overflow-x: hidden;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    button {
      font-family: inherit;
    }

    /* ===== Light Sticky Navbar ===== */
    .navbar {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      height: 58px;
      background: var(--nav-bg);
      color: var(--nav-text);
      border-bottom: 1px solid rgba(0, 0, 0, 0.07);
      z-index: 1000;
      display: flex;
      align-items: center;
    }

    .nav-inner {
      width: 100%;
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 28px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .nav-brand {
      font-size: 1.05rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      color: var(--nav-text);
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 28px;
      list-style: none;
    }

    .nav-links a {
      font-size: 0.87rem;
      font-weight: 500;
      color: var(--nav-muted);
      transition: color 0.2s ease;
    }

    .nav-links a:hover,
    .nav-links a.active {
      color: var(--nav-text);
      font-weight: 700;
    }

    .nav-toggle {
      display: none;
      background: none;
      border: none;
      cursor: pointer;
      padding: 6px;
      font-size: 1.35rem;
      color: var(--nav-text);
    }

    /* ===== Full-Screen Hero ===== */
    .hero {
      min-height: 100vh;
      padding: 112px 24px 56px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      background:
        radial-gradient(ellipse 80% 50% at 50% 0%, rgba(120, 128, 138, 0.28), transparent 65%),
        linear-gradient(180deg, var(--bg-top) 0%, #242930 34%, var(--bg-mid) 68%, var(--bg-deep) 100%);
    }

    .status-pill {
      display: inline-flex;
      align-items: center;
      gap: 9px;
      padding: 7px 16px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.16);
      color: #d6dce4;
      font-size: 0.8rem;
      font-weight: 500;
      margin-bottom: 34px;
      backdrop-filter: blur(6px);
    }

    .status-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--available);
      box-shadow: 0 0 8px rgba(74, 222, 128, 0.8);
    }

    .hero-name {
      font-size: clamp(2.9rem, 8.2vw, 5.9rem);
      font-weight: 800;
      letter-spacing: -0.035em;
      line-height: 1.05;
      color: var(--headline);
      margin-bottom: 22px;
    }

    .hero-role {
      font-size: clamp(1.05rem, 2.2vw, 1.45rem);
      font-weight: 700;
      color: #f4f6f9;
      margin-bottom: 14px;
    }

    .hero-role .divider {
      color: rgba(255, 255, 255, 0.42);
      margin: 0 10px;
      font-weight: 400;
    }

    .hero-tagline {
      max-width: 560px;
      font-size: clamp(0.98rem, 1.6vw, 1.15rem);
      color: #ced5df;
      line-height: 1.6;
      margin-bottom: 42px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 16px;
      margin-bottom: 44px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 13px 28px;
      border-radius: 999px;
      font-size: 0.92rem;
      font-weight: 600;
      cursor: pointer;
      transition: transform 0.2s ease, box-shadow 0.25s ease, background 0.2s ease, border-color 0.2s ease;
    }

    .btn:hover {
      transform: translateY(-2px);
    }

    .btn-primary {
      background: linear-gradient(135deg, #2ca9f5, #47c5fb);
      color: #ffffff;
      border: 1px solid transparent;
      box-shadow: 0 8px 26px var(--accent-glow);
    }

    .btn-primary:hover {
      box-shadow: 0 10px 32px rgba(56, 189, 248, 0.52);
    }

    .btn-accent-outline {
      background: rgba(56, 189, 248, 0.08);
      color: #f3f7fc;
      border: 1.5px solid var(--accent);
    }

    .btn-accent-outline:hover {
      background: rgba(56, 189, 248, 0.18);
      box-shadow: 0 0 24px rgba(56, 189, 248, 0.3);
    }

    .btn-ghost {
      background: rgba(255, 255, 255, 0.04);
      color: #e6ebf2;
      border: 1px solid rgba(255, 255, 255, 0.34);
    }

    .btn-ghost:hover {
      background: rgba(255, 255, 255, 0.11);
      border-color: rgba(255, 255, 255, 0.62);
    }

    .scroll-cue {
      display: inline-flex;
      flex-direction: column;
      align-items: center;
      gap: 10px;
      color: rgba(255, 255, 255, 0.62);
      font-size: 0.68rem;
      letter-spacing: 0.18em;
      font-weight: 600;
      text-transform: uppercase;
    }

    .scroll-line {
      width: 1px;
      height: 36px;
      background: linear-gradient(180deg, rgba(255, 255, 255, 0.8), rgba(255, 255, 255, 0.05));
    }

    /* ===== Shared Section Styling ===== */
    section.content-section {
      padding: 96px 24px;
      scroll-margin-top: 58px;
    }

    section.alt-bg {
      background: var(--bg-alt);
      border-top: 1px solid rgba(255, 255, 255, 0.05);
      border-bottom: 1px solid rgba(255, 255, 255, 0.05);
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
    }

    .section-header {
      max-width: 680px;
      margin-bottom: 36px;
    }

    .section-header.center {
      text-align: center;
      margin-left: auto;
      margin-right: auto;
    }

    .section-eyebrow {
      display: inline-block;
      font-size: 0.76rem;
      font-weight: 700;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 12px;
    }

    .section-pill-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 14px;
      border-radius: 999px;
      background: var(--accent-soft);
      border: 1px solid var(--accent-border);
      color: #a9e4ff;
      font-size: 0.78rem;
      font-weight: 600;
      margin-bottom: 18px;
    }

    .section-title {
      font-size: clamp(2rem, 4.2vw, 3rem);
      font-weight: 800;
      letter-spacing: -0.03em;
      line-height: 1.12;
      color: var(--headline);
      margin-bottom: 14px;
    }

    .section-title .muted {
      color: #8b96a7;
    }

    .section-lead {
      color: var(--text-muted);
      font-size: 1.03rem;
    }

    /* ===== Filter Pills & Show More ===== */
    .filter-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 34px;
    }

    .filter-bar.center {
      justify-content: center;
    }

    .filter-btn {
      padding: 8px 18px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.16);
      background: rgba(255, 255, 255, 0.03);
      color: #cad3de;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .filter-btn:hover {
      border-color: rgba(56, 189, 248, 0.5);
      color: #ffffff;
    }

    .filter-btn.active {
      background: var(--accent);
      border-color: var(--accent);
      color: #07131d;
      box-shadow: 0 4px 18px rgba(56, 189, 248, 0.3);
    }

    .show-more-wrap {
      margin-top: 34px;
      text-align: center;
    }

    .show-more-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 11px 26px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.22);
      background: rgba(255, 255, 255, 0.04);
      color: #e6ebf2;
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .show-more-btn:hover {
      border-color: var(--accent);
      background: rgba(56, 189, 248, 0.12);
      transform: translateY(-2px);
    }

    .is-hidden {
      display: none !important;
    }

    /* ===== Shared Image Fallback ===== */
    .img-fallback {
      display: none;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 20px;
      width: 100%;
      height: 100%;
      color: var(--text-muted);
      font-size: 0.8rem;
      border: 1px dashed rgba(255, 255, 255, 0.18);
      border-radius: inherit;
    }

    .img-fallback code {
      margin-top: 6px;
      color: var(--accent);
      font-size: 0.76rem;
    }

    /* ===== About Section ===== */
    .about-grid {
      display: grid;
      grid-template-columns: 1.2fr 0.8fr;
      gap: 52px;
      align-items: center;
    }

    .about-copy p {
      color: #cfd7e2;
      font-size: 1.04rem;
      margin-bottom: 18px;
    }

    .about-sub {
      color: var(--accent);
      font-weight: 600;
      font-size: 1.02rem;
      margin-bottom: 20px;
    }

    .tags {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .tag {
      padding: 4px 11px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid rgba(255, 255, 255, 0.12);
      color: #cfd8e3;
      font-size: 0.75rem;
      font-weight: 500;
    }

    .tag.accent {
      background: rgba(56, 189, 248, 0.1);
      border-color: rgba(56, 189, 248, 0.25);
      color: #bceaff;
    }

    .profile-frame {
      width: 100%;
      max-width: 340px;
      aspect-ratio: 4 / 5;
      margin-left: auto;
      border-radius: 24px;
      overflow: hidden;
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.35);
    }

    .profile-frame img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    /* ===== Projects Grid ===== */
    .projects-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 24px;
    }

    .project-card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 20px;
      padding: 26px;
      display: flex;
      flex-direction: column;
      transition: transform 0.22s ease, border-color 0.22s ease, background 0.22s ease;
    }

    .project-card:hover {
      transform: translateY(-4px);
      background: var(--card-hover);
      border-color: rgba(56, 189, 248, 0.42);
    }

    .project-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 16px;
    }

    .project-cat-badge {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 5px 12px;
      border-radius: 999px;
      background: var(--accent-soft);
      border: 1px solid var(--accent-border);
      color: #a9e4ff;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: uppercase;
    }

    .project-date {
      font-size: 0.8rem;
      color: var(--text-muted);
    }

    .project-thumb {
      width: 100%;
      aspect-ratio: 16 / 9;
      border-radius: 12px;
      overflow: hidden;
      background: #141921;
      margin-bottom: 18px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .project-thumb img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .project-card h3 {
      font-size: 1.3rem;
      font-weight: 700;
      color: var(--headline);
      margin-bottom: 10px;
    }

    .project-summary {
      font-size: 0.93rem;
      color: var(--text-muted);
      margin-bottom: 16px;
    }

    .project-card .tags {
      margin-bottom: 20px;
    }

    .project-actions {
      margin-top: auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
    }

    .view-project-btn {
      padding: 9px 18px;
      border-radius: 999px;
      border: 1px solid var(--accent);
      background: rgba(56, 189, 248, 0.12);
      color: #e9f8ff;
      font-size: 0.84rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s ease, transform 0.2s ease;
    }

    .view-project-btn:hover {
      background: rgba(56, 189, 248, 0.25);
      transform: translateY(-1px);
    }

    .link-btn {
      padding: 9px 16px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.18);
      color: #dde5ef;
      font-size: 0.83rem;
      font-weight: 600;
      transition: border-color 0.2s ease, background 0.2s ease;
    }

    .link-btn:hover {
      border-color: var(--accent);
      background: rgba(255, 255, 255, 0.06);
    }

    /* ===== Testimonials Section ===== */
    .testimonial-box {
      max-width: 820px;
      margin: 0 auto;
      background: linear-gradient(155deg, rgba(255, 255, 255, 0.05), rgba(56, 189, 248, 0.04));
      border: 1px solid var(--card-border);
      border-radius: 26px;
      padding: 48px 42px;
      text-align: center;
      position: relative;
    }

    .quote-mark {
      font-size: 3.4rem;
      line-height: 1;
      color: var(--accent);
      opacity: 0.7;
      margin-bottom: 14px;
      font-family: Georgia, serif;
    }

    .testimonial-slide {
      display: none;
    }

    .testimonial-slide.active {
      display: block;
    }

    .testimonial-text {
      font-size: clamp(1.06rem, 2vw, 1.3rem);
      font-weight: 500;
      color: #eef2f7;
      line-height: 1.7;
      margin-bottom: 30px;
    }

    .testimonial-author {
      display: inline-flex;
      align-items: center;
      gap: 14px;
      text-align: left;
    }

    .author-initials {
      width: 46px;
      height: 46px;
      border-radius: 50%;
      background: linear-gradient(135deg, #2ca9f5, #0ea5e9);
      color: #06141f;
      font-weight: 800;
      font-size: 0.92rem;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .author-name {
      font-size: 0.98rem;
      font-weight: 700;
      color: var(--headline);
    }

    .author-role {
      font-size: 0.82rem;
      color: var(--text-muted);
    }

    .testimonial-controls {
      margin-top: 28px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 14px;
    }

    .t-arrow {
      width: 34px;
      height: 34px;
      border-radius: 50%;
      border: 1px solid rgba(255, 255, 255, 0.2);
      background: rgba(255, 255, 255, 0.04);
      color: #eef2f7;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .t-arrow:hover {
      border-color: var(--accent);
      background: rgba(56, 189, 248, 0.14);
    }

    .t-dots {
      display: flex;
      gap: 8px;
    }

    .t-dot {
      width: 8px;
      height: 8px;
      border-radius: 999px;
      border: none;
      background: rgba(255, 255, 255, 0.24);
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .t-dot.active {
      width: 24px;
      background: var(--accent);
    }

    /* ===== Experience Section ===== */
    .exp-list {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .exp-card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 20px;
      padding: 28px;
      transition: border-color 0.2s ease, background 0.2s ease;
    }

    .exp-card:hover {
      background: var(--card-hover);
      border-color: rgba(56, 189, 248, 0.35);
    }

    .exp-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 12px;
    }

    .exp-badge {
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      background: var(--accent-soft);
      border: 1px solid var(--accent-border);
      color: #a9e4ff;
    }

    .exp-date {
      font-size: 0.84rem;
      color: var(--text-muted);
    }

    .exp-card h3 {
      font-size: 1.25rem;
      color: var(--headline);
      margin-bottom: 2px;
    }

    .exp-org {
      font-size: 0.94rem;
      color: var(--accent);
      font-weight: 600;
      margin-bottom: 14px;
    }

    .exp-card ul {
      padding-left: 18px;
      color: #ced6e0;
      font-size: 0.93rem;
      margin-bottom: 18px;
    }

    .exp-card li {
      margin-bottom: 7px;
    }

    /* Stats Strip below Experience */
    .stats-grid {
      margin-top: 46px;
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 18px;
    }

    .stat-card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 18px;
      padding: 26px 20px;
      text-align: center;
    }

    .stat-number {
      font-size: clamp(2rem, 3.4vw, 2.7rem);
      font-weight: 800;
      color: var(--headline);
      letter-spacing: -0.03em;
      line-height: 1.1;
      margin-bottom: 6px;
    }

    .stat-label {
      font-size: 0.85rem;
      color: var(--text-muted);
      font-weight: 500;
    }

    /* ===== Marquee Strip (Brands / Tools) ===== */
    .marquee-section {
      padding: 64px 0;
      background: #0d1117;
      border-top: 1px solid rgba(255, 255, 255, 0.05);
      border-bottom: 1px solid rgba(255, 255, 255, 0.05);
      overflow: hidden;
    }

    .marquee-intro {
      text-align: center;
      padding: 0 24px;
      margin-bottom: 30px;
    }

    .marquee-intro h3 {
      font-size: 1.2rem;
      font-weight: 700;
      color: var(--headline);
      margin-bottom: 6px;
    }

    .marquee-intro p {
      font-size: 0.9rem;
      color: var(--text-muted);
    }

    .marquee-wrapper {
      overflow: hidden;
      width: 100%;
      -webkit-mask-image: linear-gradient(to right, transparent, black 10%, black 90%, transparent);
      mask-image: linear-gradient(to right, transparent, black 10%, black 90%, transparent);
    }

    .marquee-track {
      display: flex;
      width: max-content;
      animation: marquee-scroll 26s linear infinite;
    }

    .marquee-wrapper:hover .marquee-track {
      animation-play-state: paused;
    }

    .marquee-group {
      display: flex;
      align-items: center;
      gap: 16px;
      padding-right: 16px;
    }

    .marquee-item {
      padding: 12px 26px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid rgba(255, 255, 255, 0.1);
      color: #dfe6ef;
      font-size: 0.92rem;
      font-weight: 700;
      letter-spacing: 0.01em;
      white-space: nowrap;
    }

    @keyframes marquee-scroll {
      0% { transform: translateX(0); }
      100% { transform: translateX(-50%); }
    }

    @media (prefers-reduced-motion: reduce) {
      .marquee-track { animation: none; }
    }

    /* ===== Gallery Grid ===== */
    .gallery-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(290px, 1fr));
      gap: 22px;
    }

    .gallery-card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 18px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      cursor: pointer;
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    .gallery-card:hover {
      transform: translateY(-4px);
      border-color: rgba(56, 189, 248, 0.45);
    }

    .gallery-img-wrap {
      aspect-ratio: 16 / 10;
      background: #141921;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }

    .gallery-img-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .gallery-body {
      padding: 18px 20px;
      display: flex;
      flex-direction: column;
      flex: 1;
    }

    .gallery-meta {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 0.74rem;
      color: var(--text-muted);
      margin-bottom: 6px;
    }

    .gallery-cat {
      color: var(--accent);
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
    }

    .gallery-body h3 {
      font-size: 1.02rem;
      color: var(--headline);
      margin-bottom: 4px;
    }

    .gallery-sub {
      font-size: 0.84rem;
      color: var(--text-muted);
      margin-bottom: 12px;
    }

    .gallery-pdf-link {
      margin-top: auto;
      align-self: flex-start;
      font-size: 0.8rem;
      font-weight: 600;
      color: #8eddff;
      text-decoration: underline;
    }

    /* ===== Contact & Footer ===== */
    .contact-cards {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
      margin-top: 38px;
    }

    .contact-card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 18px;
      padding: 28px 22px;
      text-align: center;
      transition: transform 0.2s ease, border-color 0.2s ease, background 0.2s ease;
    }

    .contact-card:hover {
      transform: translateY(-4px);
      border-color: rgba(56, 189, 248, 0.5);
      background: rgba(56, 189, 248, 0.06);
    }

    .contact-label {
      font-size: 0.76rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      color: var(--accent);
      margin-bottom: 8px;
    }

    .contact-value {
      font-size: 0.98rem;
      font-weight: 600;
      color: var(--headline);
      word-break: break-word;
    }

    footer {
      background: #080b0f;
      border-top: 1px solid rgba(255, 255, 255, 0.07);
      padding: 40px 24px 48px;
      text-align: center;
    }

    .footer-links {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 20px;
      margin-bottom: 22px;
    }

    .footer-links a {
      font-size: 0.85rem;
      color: #a9b3c1;
      transition: color 0.2s ease;
    }

    .footer-links a:hover {
      color: var(--headline);
    }

    .footer-copy {
      font-size: 0.82rem;
      color: #7c8594;
      margin-bottom: 4px;
    }

    .footer-note {
      font-size: 0.78rem;
      color: #5b6472;
    }

    /* ===== Floating Back-to-Top ===== */
    .back-to-top {
      position: fixed;
      right: 26px;
      bottom: 26px;
      width: 44px;
      height: 44px;
      border-radius: 50%;
      border: 1px solid rgba(255, 255, 255, 0.22);
      background: rgba(20, 24, 30, 0.82);
      color: #f3f5f8;
      font-size: 1.1rem;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      backdrop-filter: blur(8px);
      z-index: 900;
      transition: background 0.2s ease, transform 0.2s ease, border-color 0.2s ease;
    }

    .back-to-top:hover {
      background: rgba(56, 189, 248, 0.22);
      border-color: var(--accent);
      transform: translateY(-3px);
    }

    /* ===== Modals (Project Case Study + Gallery Lightbox) ===== */
    .modal-overlay {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(5, 8, 12, 0.88);
      z-index: 2000;
      align-items: center;
      justify-content: center;
      padding: 24px;
      backdrop-filter: blur(4px);
    }

    .modal-overlay.open {
      display: flex;
    }

    .modal-panel {
      width: 100%;
      max-width: 720px;
      max-height: 88vh;
      overflow-y: auto;
      background: #121720;
      border: 1px solid rgba(255, 255, 255, 0.14);
      border-radius: 22px;
      padding: 32px;
      position: relative;
    }

    .modal-close {
      position: absolute;
      top: 18px;
      right: 20px;
      width: 36px;
      height: 36px;
      border-radius: 50%;
      border: 1px solid rgba(255, 255, 255, 0.18);
      background: rgba(255, 255, 255, 0.05);
      color: #ffffff;
      font-size: 1.35rem;
      cursor: pointer;
      line-height: 1;
    }

    .modal-close:hover {
      border-color: var(--accent);
      color: var(--accent);
    }

    .modal-img {
      width: 100%;
      max-height: 320px;
      object-fit: cover;
      border-radius: 12px;
      border: 1px solid rgba(255, 255, 255, 0.1);
      margin: 18px 0;
      display: block;
    }

    .modal-block {
      margin-bottom: 16px;
    }

    .modal-block h4 {
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      color: var(--accent);
      margin-bottom: 4px;
    }

    .modal-block p {
      color: #d4dde8;
      font-size: 0.94rem;
    }

    .lightbox-img {
      max-width: 92vw;
      max-height: 80vh;
      border-radius: 12px;
      border: 1px solid rgba(255, 255, 255, 0.15);
    }

    .lightbox-caption {
      margin-top: 14px;
      text-align: center;
      color: #dce4ee;
      font-size: 0.95rem;
    }

    /* ===== Responsive ===== */
    @media (max-width: 900px) {
      .projects-grid {
        grid-template-columns: 1fr;
      }

      .stats-grid {
        grid-template-columns: repeat(2, 1fr);
      }

      .about-grid {
        grid-template-columns: 1fr;
      }

      .profile-frame {
        margin: 0 auto;
        max-width: 280px;
      }

      .contact-cards {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 760px) {
      .nav-toggle {
        display: block;
      }

      .nav-links {
        display: none;
        position: absolute;
        top: 58px;
        left: 0;
        right: 0;
        background: var(--nav-bg);
        flex-direction: column;
        padding: 18px 24px;
        gap: 16px;
        border-bottom: 1px solid rgba(0, 0, 0, 0.08);
      }

      .nav-links.open {
        display: flex;
      }

      .testimonial-box {
        padding: 36px 24px;
      }

      .hero-actions {
        flex-direction: column;
        width: 100%;
        max-width: 280px;
      }

      .hero-actions .btn {
        width: 100%;
      }
    }
  </style>
</head>
<body>

  <!-- ===== TOP NAVIGATION BAR ===== -->
  <nav class="navbar">
    <div class="nav-inner">
      <!-- EDIT: Short display name in top-left corner -->
      <a href="#top" class="nav-brand">Zaw Ye</a>

      <button class="nav-toggle" id="navToggle" aria-label="Toggle menu">&#9776;</button>

      <ul class="nav-links" id="navLinks">
        <li><a href="#about">About</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#experience">Experience</a></li>
        <li><a href="#gallery">Gallery</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </div>
  </nav>

  <!-- ===== HERO SECTION ===== -->
  <header class="hero" id="top">
    <div class="status-pill">
      <span class="status-dot"></span>
      <!-- EDIT: Availability label -->
      Available for opportunities
    </div>

    <!-- EDIT: Your full name -->
    <h1 class="hero-name">Zaw Ye</h1>

    <!-- EDIT: Your titles -->
    <p class="hero-role">
      Data Analyst <span class="divider">|</span> BI &amp; Reporting Specialist
    </p>

    <!-- EDIT: 2-line tagline -->
    <p class="hero-tagline">
      Turning messy operational data into clear decisions.<br />
      Building insights that drive business impact.
    </p>

    <div class="hero-actions">
      <!-- Upload resume.pdf inside files/ -->
      <a href="files/resume.pdf" target="_blank" rel="noopener" class="btn btn-primary">Resume</a>
      <a href="#projects" class="btn btn-accent-outline">Explore my work &rsaquo;</a>
      <a href="#contact" class="btn btn-ghost">Get in touch</a>
    </div>

    <a href="#about" class="scroll-cue" aria-label="Scroll down to About section">
      <span class="scroll-line"></span>
      <span>Scroll</span>
    </a>
  </header>

  <!-- ===== ABOUT SECTION ===== -->
  <section class="content-section" id="about">
    <div class="container">
      <div class="about-grid">
        <div class="about-copy">
          <!-- EDIT: Top credential badge (e.g., BSc Economics, Google Data Analytics, 4+ Years Experience) -->
          <span class="section-pill-badge">Data Analytics &amp; Business Intelligence</span>

          <h2 class="section-title">
            More than just dashboards.<br />
            <span class="muted">It's decision clarity.</span>
          </h2>

          <!-- EDIT: Short highlight line -->
          <p class="about-sub">[X+] years turning raw business data into measurable results.</p>

          <!-- EDIT: Your real bio -->
          <p>
            I am a Data Analyst with experience across <strong>[your industries, e.g., retail, finance, operations]</strong>,
            specializing in SQL data modeling, interactive Power BI and Tableau dashboards, and Excel reporting automation.
            I partner directly with business teams to replace slow manual reporting with fast, trustworthy insights.
          </p>

          <div class="tags">
            <span class="tag accent">SQL</span>
            <span class="tag accent">Power BI / DAX</span>
            <span class="tag accent">Excel / Power Query</span>
            <span class="tag accent">Tableau</span>
            <span class="tag accent">Python (pandas)</span>
            <span class="tag accent">KPI Design</span>
          </div>
        </div>

        <div class="profile-frame">
          <!-- Upload profile-photo.jpg inside images/ -->
          <img
            src="images/profile-photo.jpg"
            alt="Profile portrait"
            onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
          />
          <div class="img-fallback">
            <span>Upload your headshot to</span>
            <code>images/profile-photo.jpg</code>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== PROJECTS SECTION ===== -->
  <section class="content-section alt-bg" id="projects">
    <div class="container">
      <div class="section-header">
        <span class="section-eyebrow">Proven Impact</span>
        <h2 class="section-title">
          Where analysis meets <span class="muted">precision.</span>
        </h2>
        <p class="section-lead">Real business problems. Portfolio-safe datasets. Clear, actionable outcomes.</p>
      </div>

      <!-- Filter Pills -->
      <div class="filter-bar" data-filter-group="projects">
        <button class="filter-btn active" data-filter="all">All</button>
        <button class="filter-btn" data-filter="powerbi">Power BI</button>
        <button class="filter-btn" data-filter="sql">SQL</button>
        <button class="filter-btn" data-filter="excel">Excel</button>
        <button class="filter-btn" data-filter="python">Python</button>
      </div>

      <!-- Projects Grid (first 4 shown initially; extra cards reveal with Show More) -->
      <div class="projects-grid" id="projectsGrid">

        <!-- EDIT: Project 1 -->
        <article
          class="project-card"
          data-category="powerbi sql"
          data-problem="Monthly customer churn spiked across mid-tier accounts, but leadership lacked a single view showing which segments were leaving first."
          data-approach="Cleaned and joined account, billing, and ticket history in SQL, built a star schema in Power BI, and created DAX cohort and retention measures."
          data-outcome="Identified 3 core customer segments accounting for the majority of preventable churn and built a refreshable monthly retention tracker."
          data-pdf="files/churn-case-study.pdf"
          data-pbix="files/churn-dashboard.pbix"
          data-github="https://github.com/zawyechris-007"
        >
          <div class="project-top">
            <span class="project-cat-badge">&#128202; Power BI &middot; SQL</span>
            <span class="project-date">2026</span>
          </div>
          <div class="project-thumb">
            <img
              src="images/churn-dashboard.png"
              alt="Customer Churn Analysis Dashboard"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="img-fallback">
              <span>Upload dashboard screenshot</span>
              <code>images/churn-dashboard.png</code>
            </div>
          </div>
          <h3>Customer Churn Analysis</h3>
          <p class="project-summary">
            Interactive Power BI dashboard pinpointing high-risk segments, tenure trends, and key retention drivers across customer cohorts.
          </p>
          <div class="tags">
            <span class="tag">Power BI</span>
            <span class="tag">DAX</span>
            <span class="tag">PostgreSQL</span>
            <span class="tag">Star Schema</span>
            <span class="tag">KPI Design</span>
          </div>
          <div class="project-actions">
            <button class="view-project-btn" type="button">View Project</button>
            <a href="files/churn-case-study.pdf" target="_blank" rel="noopener" class="link-btn">PDF Report</a>
          </div>
        </article>

        <!-- EDIT: Project 2 -->
        <article
          class="project-card"
          data-category="excel powerbi"
          data-problem="Regional sales managers spent hours every month manually copying and reconciling separate Excel trackers before leadership reviews."
          data-approach="Built an automated Power Query ingestion pipeline with validation checks, Pivot Table summaries, and executive variance KPIs."
          data-outcome="Turned a slow multi-spreadsheet close into a one-click refreshable report covering revenue, margin, and target variance."
          data-pdf="files/sales-report.pdf"
          data-pbix=""
          data-github="https://github.com/zawyechris-007"
        >
          <div class="project-top">
            <span class="project-cat-badge">&#128200; Excel Automation</span>
            <span class="project-date">2026</span>
          </div>
          <div class="project-thumb">
            <img
              src="images/sales-dashboard.png"
              alt="Automated Monthly Sales Dashboard"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="img-fallback">
              <span>Upload dashboard screenshot</span>
              <code>images/sales-dashboard.png</code>
            </div>
          </div>
          <h3>Automated Monthly Sales Tracker</h3>
          <p class="project-summary">
            Consolidates regional spreadsheets with Power Query transformations to track revenue, gross margin, and monthly targets automatically.
          </p>
          <div class="tags">
            <span class="tag">Excel</span>
            <span class="tag">Power Query</span>
            <span class="tag">Pivot Tables</span>
            <span class="tag">XLOOKUP</span>
          </div>
          <div class="project-actions">
            <button class="view-project-btn" type="button">View Project</button>
            <a href="files/sales-report.pdf" target="_blank" rel="noopener" class="link-btn">PDF Export</a>
          </div>
        </article>

        <!-- EDIT: Project 3 -->
        <article
          class="project-card"
          data-category="sql"
          data-problem="Marketing teams needed to know which acquisition channels generated repeat buyers instead of one-time discount shoppers."
          data-approach="Used SQL CTEs, window functions, and monthly cohort tables to compare 30/60/90-day retention and customer lifetime value."
          data-outcome="Delivered a concise SQL case study and slide deck highlighting the channels with the strongest 90-day repeat purchase rate."
          data-pdf="files/sql-case-study.pdf"
          data-pbix=""
          data-github="https://github.com/zawyechris-007"
        >
          <div class="project-top">
            <span class="project-cat-badge">&#128451; SQL Case Study</span>
            <span class="project-date">2025</span>
          </div>
          <div class="project-thumb">
            <img
              src="images/sql-report-cover.png"
              alt="E-Commerce SQL Cohort Analysis"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="img-fallback">
              <span>Upload report cover image</span>
              <code>images/sql-report-cover.png</code>
            </div>
          </div>
          <h3>E-Commerce Cohort &amp; Revenue Study</h3>
          <p class="project-summary">
            Deep-dive SQL analysis evaluating repeat purchase behavior, acquisition channel payback, and customer lifetime value cohorts.
          </p>
          <div class="tags">
            <span class="tag">SQL</span>
            <span class="tag">CTEs</span>
            <span class="tag">Window Functions</span>
            <span class="tag">Cohort Analysis</span>
          </div>
          <div class="project-actions">
            <button class="view-project-btn" type="button">View Project</button>
            <a href="files/sql-case-study.pdf" target="_blank" rel="noopener" class="link-btn">PDF Slides</a>
          </div>
        </article>

        <!-- EDIT: Project 4 -->
        <article
          class="project-card"
          data-category="python"
          data-problem="High variance in weekly demand led to frequent stockouts on core SKUs while slower items tied up warehouse capacity."
          data-approach="Cleaned historical order logs in Python (pandas), tested seasonality and trend patterns, and visualized reorder signals with matplotlib/seaborn."
          data-outcome="Produced an easy-to-scan inventory risk summary flagging top overstock and stockout categories ahead of peak periods."
          data-pdf="files/inventory-study.pdf"
          data-pbix=""
          data-github="https://github.com/zawyechris-007"
        >
          <div class="project-top">
            <span class="project-cat-badge">&#128013; Python EDA</span>
            <span class="project-date">2025</span>
          </div>
          <div class="project-thumb">
            <img
              src="images/inventory-analysis.png"
              alt="Inventory Demand Analysis"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="img-fallback">
              <span>Upload chart preview</span>
              <code>images/inventory-analysis.png</code>
            </div>
          </div>
          <h3>Inventory &amp; Demand Analysis</h3>
          <p class="project-summary">
            Exploratory Python analysis uncovering seasonal demand swings, slow-moving SKUs, and practical safety-stock reorder thresholds.
          </p>
          <div class="tags">
            <span class="tag">Python</span>
            <span class="tag">pandas</span>
            <span class="tag">matplotlib</span>
            <span class="tag">Jupyter</span>
          </div>
          <div class="project-actions">
            <button class="view-project-btn" type="button">View Project</button>
            <a href="files/inventory-study.pdf" target="_blank" rel="noopener" class="link-btn">PDF Summary</a>
          </div>
        </article>

        <!-- EDIT: Project 5 (Revealed via Show More) -->
        <article
          class="project-card"
          data-extra="true"
          data-category="powerbi excel"
          data-problem="Finance reviewers spent meetings flipping through dense P&L tables instead of quickly spotting regional cost variances."
          data-approach="Modeled budget vs. actual figures in Power BI with dynamic variance tooltips, drill-through by cost center, and PDF board packs."
          data-outcome="Gave executives an interactive variance dashboard cutting meeting prep and ad-hoc follow-up questions."
          data-pdf="files/finance-report.pdf"
          data-pbix="files/finance-dashboard.pbix"
          data-github="https://github.com/zawyechris-007"
        >
          <div class="project-top">
            <span class="project-cat-badge">&#128176; Power BI &middot; Finance</span>
            <span class="project-date">2024</span>
          </div>
          <div class="project-thumb">
            <img
              src="images/finance-dashboard.png"
              alt="Executive Finance Variance Dashboard"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="img-fallback">
              <span>Upload dashboard screenshot</span>
              <code>images/finance-dashboard.png</code>
            </div>
          </div>
          <h3>Executive Finance Variance Dashboard</h3>
          <p class="project-summary">
            Budget vs. actual performance tracker with department drill-downs, margin bridges, and automated variance flags.
          </p>
          <div class="tags">
            <span class="tag">Power BI</span>
            <span class="tag">Excel</span>
            <span class="tag">DAX</span>
            <span class="tag">FP&amp;A</span>
          </div>
          <div class="project-actions">
            <button class="view-project-btn" type="button">View Project</button>
            <a href="files/finance-report.pdf" target="_blank" rel="noopener" class="link-btn">PDF Export</a>
          </div>
        </article>

      </div>

      <div class="show-more-wrap">
        <button class="show-more-btn" type="button" data-toggle-group="projects">Show More &darr;</button>
      </div>
    </div>
  </section>

  <!-- ===== TESTIMONIALS SECTION ===== -->
  <section class="content-section" id="testimonials">
    <div class="container">
      <div class="section-header center">
        <span class="section-eyebrow">Testimonials</span>
        <h2 class="section-title">What people say.</h2>
      </div>

      <div class="testimonial-box">
        <div class="quote-mark">&ldquo;</div>

        <!-- EDIT: Replace with real quotes from managers, colleagues, or stakeholders -->
        <div class="testimonial-slide active">
          <p class="testimonial-text">
            [Add a quote from a manager or teammate about how your dashboards, SQL reporting, or attention to detail helped their team make faster, better decisions.]
          </p>
          <div class="testimonial-author">
            <div class="author-initials">JD</div>
            <div>
              <div class="author-name">[Manager / Colleague Name]</div>
              <div class="author-role">[Job Title], [Company Name]</div>
            </div>
          </div>
        </div>

        <div class="testimonial-slide">
          <p class="testimonial-text">
            [Add a second quote—for example from a stakeholder who relied on your automated monthly reports or project presentation.]
          </p>
          <div class="testimonial-author">
            <div class="author-initials">AM</div>
            <div>
              <div class="author-name">[Stakeholder Name]</div>
              <div class="author-role">[Job Title], [Organization]</div>
            </div>
          </div>
        </div>

        <div class="testimonial-controls">
          <button class="t-arrow" id="tPrev" type="button" aria-label="Previous testimonial">&larr;</button>
          <div class="t-dots" id="tDots">
            <button class="t-dot active" type="button" aria-label="Testimonial 1"></button>
            <button class="t-dot" type="button" aria-label="Testimonial 2"></button>
          </div>
          <button class="t-arrow" id="tNext" type="button" aria-label="Next testimonial">&rarr;</button>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== EXPERIENCE SECTION ===== -->
  <section class="content-section alt-bg" id="experience">
    <div class="container">
      <div class="section-header">
        <span class="section-eyebrow">Professional Journey</span>
        <h2 class="section-title">
          Experience. Impact.<br />
          <span class="muted">Continuous growth.</span>
        </h2>
        <p class="section-lead">Roles, analytics deliverables, leadership, and community contributions.</p>
      </div>

      <div class="filter-bar" data-filter-group="experience">
        <button class="filter-btn active" data-filter="all">All Experiences</button>
        <button class="filter-btn" data-filter="work">Work Experience</button>
        <button class="filter-btn" data-filter="leadership">Leadership</button>
        <button class="filter-btn" data-filter="volunteering">Community</button>
      </div>

      <div class="exp-list" id="experienceGrid">

        <!-- EDIT: Experience 1 -->
        <article class="exp-card" data-category="work">
          <div class="exp-header">
            <span class="exp-badge">Full-Time</span>
            <span class="exp-date">2023 &ndash; Present</span>
          </div>
          <h3>Data Analyst</h3>
          <div class="exp-org">[Company Name]</div>
          <ul>
            <li>Designed and maintained automated Power BI dashboards monitoring sales, margins, and operational KPIs.</li>
            <li>Authored clean, reusable SQL queries across multi-table reporting databases for weekly executive reviews.</li>
            <li>Cut manual spreadsheet prep time by migrating recurring packs into refreshable Power Query workflows.</li>
          </ul>
          <div class="tags">
            <span class="tag">SQL</span>
            <span class="tag">Power BI</span>
            <span class="tag">DAX</span>
            <span class="tag">Stakeholder Reporting</span>
          </div>
        </article>

        <!-- EDIT: Experience 2 -->
        <article class="exp-card" data-category="work">
          <div class="exp-header">
            <span class="exp-badge">Full-Time</span>
            <span class="exp-date">2021 &ndash; 2023</span>
          </div>
          <h3>Junior Data &amp; Reporting Analyst</h3>
          <div class="exp-org">[Previous Company]</div>
          <ul>
            <li>Cleaned, audited, and reconciled monthly operational datasets across Excel and BI reporting tools.</li>
            <li>Partnered with department leads to standardize KPI definitions and deliver concise variance commentary.</li>
          </ul>
          <div class="tags">
            <span class="tag">Excel</span>
            <span class="tag">Power Query</span>
            <span class="tag">Data Quality</span>
          </div>
        </article>

        <!-- EDIT: Experience 3 -->
        <article class="exp-card" data-category="leadership">
          <div class="exp-header">
            <span class="exp-badge">Leadership</span>
            <span class="exp-date">[Year]</span>
          </div>
          <h3>Analytics Mentor / Project Lead</h3>
          <div class="exp-org">[Team / Organization]</div>
          <ul>
            <li>Onboarded new analysts on dashboard standards, SQL conventions, and data validation checklists.</li>
            <li>Led cross-functional reporting reviews translating raw metrics into clear action plans.</li>
          </ul>
          <div class="tags">
            <span class="tag">Mentoring</span>
            <span class="tag">Data Storytelling</span>
            <span class="tag">Documentation</span>
          </div>
        </article>

        <!-- EDIT: Experience 4 (Revealed via Show More) -->
        <article class="exp-card" data-extra="true" data-category="volunteering">
          <div class="exp-header">
            <span class="exp-badge">Community</span>
            <span class="exp-date">[Year]</span>
          </div>
          <h3>Volunteer / Community Contributor</h3>
          <div class="exp-org">[Organization or Study Group]</div>
          <ul>
            <li>Supported data literacy workshops, open dataset challenges, or local community events.</li>
          </ul>
          <div class="tags">
            <span class="tag">Community</span>
            <span class="tag">Collaboration</span>
          </div>
        </article>

      </div>

      <div class="show-more-wrap">
        <button class="show-more-btn" type="button" data-toggle-group="experience">Show More &darr;</button>
      </div>

      <!-- EDIT: Highlight Stats Strip -->
      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-number">3+</div>
          <div class="stat-label">Years Experience</div>
        </div>
        <div class="stat-card">
          <div class="stat-number">15+</div>
          <div class="stat-label">Dashboards Delivered</div>
        </div>
        <div class="stat-card">
          <div class="stat-number">5+</div>
          <div class="stat-label">Portfolio Projects</div>
        </div>
        <div class="stat-card">
          <div class="stat-number">3</div>
          <div class="stat-label">Certifications</div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== SCROLLING MARQUEE STRIP ===== -->
  <section class="marquee-section" aria-label="Analytics tools and industries">
    <div class="marquee-intro">
      <!-- EDIT: Change to "Brands & Industries I've supported." or keep as your analytics stack -->
      <h3>Tools &amp; Platforms I work with.</h3>
      <p>From raw SQL databases to executive-ready BI dashboards.</p>
    </div>

    <div class="marquee-wrapper">
      <div class="marquee-track">
        <div class="marquee-group">
          <span class="marquee-item">Power BI</span>
          <span class="marquee-item">SQL</span>
          <span class="marquee-item">PostgreSQL</span>
          <span class="marquee-item">Excel</span>
          <span class="marquee-item">Power Query</span>
          <span class="marquee-item">Tableau</span>
          <span class="marquee-item">Python</span>
          <span class="marquee-item">DAX</span>
          <span class="marquee-item">Looker Studio</span>
          <span class="marquee-item">BigQuery</span>
        </div>
        <!-- Exact duplicate for seamless infinite loop -->
        <div class="marquee-group" aria-hidden="true">
          <span class="marquee-item">Power BI</span>
          <span class="marquee-item">SQL</span>
          <span class="marquee-item">PostgreSQL</span>
          <span class="marquee-item">Excel</span>
          <span class="marquee-item">Power Query</span>
          <span class="marquee-item">Tableau</span>
          <span class="marquee-item">Python</span>
          <span class="marquee-item">DAX</span>
          <span class="marquee-item">Looker Studio</span>
          <span class="marquee-item">BigQuery</span>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== GALLERY SECTION ===== -->
  <section class="content-section" id="gallery">
    <div class="container">
      <div class="section-header">
        <span class="section-eyebrow">Visual Journey</span>
        <h2 class="section-title">Moments that matter.</h2>
        <p class="section-lead">Dashboards, certificates, and project presentations. Click any card to view full screen.</p>
      </div>

      <div class="filter-bar" data-filter-group="gallery">
        <button class="filter-btn active" data-filter="all">All</button>
        <button class="filter-btn" data-filter="dashboards">Dashboards</button>
        <button class="filter-btn" data-filter="certificates">Certificates</button>
        <button class="filter-btn" data-filter="presentations">Presentations</button>
      </div>

      <div class="gallery-grid" id="galleryGrid">

        <div class="gallery-card" data-category="dashboards" onclick="openLightbox(this)">
          <div class="gallery-img-wrap">
            <img
              src="images/churn-dashboard.png"
              alt="Customer Churn Overview Dashboard"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="img-fallback"><code>images/churn-dashboard.png</code></div>
          </div>
          <div class="gallery-body">
            <div class="gallery-meta">
              <span class="gallery-cat">Dashboards</span>
              <span>2026</span>
            </div>
            <h3>Churn Overview Dashboard</h3>
            <p class="gallery-sub">Power BI &middot; Executive Retention View</p>
          </div>
        </div>

        <div class="gallery-card" data-category="certificates" onclick="openLightbox(this)">
          <div class="gallery-img-wrap">
            <img
              src="images/certificate-preview.png"
              alt="Data Analytics Certificate"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="img-fallback"><code>images/certificate-preview.png</code></div>
          </div>
          <div class="gallery-body">
            <div class="gallery-meta">
              <span class="gallery-cat">Certificates</span>
              <span>[Year]</span>
            </div>
            <h3>[Certification Name, e.g., PL-300 / Google Data Analytics]</h3>
            <p class="gallery-sub">[Issuing Organization]</p>
            <a
              href="files/certificate.pdf"
              target="_blank"
              rel="noopener"
              class="gallery-pdf-link"
              onclick="event.stopPropagation();"
            >
              Open Certificate PDF
            </a>
          </div>
        </div>

        <div class="gallery-card" data-category="presentations" onclick="openLightbox(this)">
          <div class="gallery-img-wrap">
            <img
              src="images/sql-report-cover.png"
              alt="Cohort Study Presentation"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="img-fallback"><code>images/sql-report-cover.png</code></div>
          </div>
          <div class="gallery-body">
            <div class="gallery-meta">
              <span class="gallery-cat">Presentations</span>
              <span>2025</span>
            </div>
            <h3>Cohort &amp; Revenue Findings Deck</h3>
            <p class="gallery-sub">Stakeholder Storytelling &middot; SQL</p>
            <a
              href="files/sql-case-study.pdf"
              target="_blank"
              rel="noopener"
              class="gallery-pdf-link"
              onclick="event.stopPropagation();"
            >
              Open Slide Deck PDF
            </a>
          </div>
        </div>

        <!-- Extra card revealed by Show More -->
        <div class="gallery-card" data-extra="true" data-category="dashboards" onclick="openLightbox(this)">
          <div class="gallery-img-wrap">
            <img
              src="images/churn-kpi-view.png"
              alt="KPI Breakdown View"
              onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
            />
            <div class="img-fallback"><code>images/churn-kpi-view.png</code></div>
          </div>
          <div class="gallery-body">
            <div class="gallery-meta">
              <span class="gallery-cat">Dashboards</span>
              <span>2026</span>
            </div>
            <h3>KPI Breakdown Page</h3>
            <p class="gallery-sub">Power BI &middot; Regional Drill-Through</p>
          </div>
        </div>

      </div>

      <div class="show-more-wrap">
        <button class="show-more-btn" type="button" data-toggle-group="gallery">Show More &darr;</button>
      </div>
    </div>
  </section>

  <!-- ===== CONTACT SECTION ===== -->
  <section class="content-section alt-bg" id="contact">
    <div class="container">
      <div class="section-header center">
        <span class="section-eyebrow">Contact</span>
        <h2 class="section-title">
          Let's create something<br />
          <span class="muted">extraordinary.</span>
        </h2>
        <p class="section-lead">Open to Data Analyst, BI Developer, and Reporting Specialist roles.</p>
      </div>

      <div class="contact-cards">
        <!-- EDIT: Your real email address -->
        <a href="mailto:you@example.com" class="contact-card">
          <div class="contact-label">Email</div>
          <div class="contact-value">you@example.com</div>
        </a>

        <!-- EDIT: Your real LinkedIn link -->
        <a href="https://linkedin.com/in/your-profile" target="_blank" rel="noopener" class="contact-card">
          <div class="contact-label">LinkedIn</div>
          <div class="contact-value">in/your-profile</div>
        </a>

        <a href="https://github.com/zawyechris-007" target="_blank" rel="noopener" class="contact-card">
          <div class="contact-label">GitHub</div>
          <div class="contact-value">zawyechris-007</div>
        </a>
      </div>
    </div>
  </section>

  <!-- ===== FOOTER ===== -->
  <footer>
    <div class="footer-links">
      <a href="#about">About</a>
      <a href="#projects">Projects</a>
      <a href="#testimonials">Testimonials</a>
      <a href="#experience">Experience</a>
      <a href="#gallery">Gallery</a>
      <a href="#contact">Contact</a>
      <a href="https://linkedin.com/in/your-profile" target="_blank" rel="noopener">LinkedIn</a>
      <a href="https://github.com/zawyechris-007" target="_blank" rel="noopener">GitHub</a>
    </div>
    <p class="footer-copy">&copy; 2026 Zaw Ye. All rights reserved.</p>
    <p class="footer-note">Crafted with precision. Inspired by clarity.</p>
  </footer>

  <!-- Floating Back-to-Top Button -->
  <button class="back-to-top" id="backToTop" type="button" aria-label="Scroll back to top">&uarr;</button>

  <!-- Project Case Study Modal -->
  <div class="modal-overlay" id="projectModal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="modal-panel">
      <button class="modal-close" type="button" onclick="closeModal('projectModal')" aria-label="Close project details">&times;</button>
      <div class="project-top" style="margin-bottom: 10px;">
        <span class="project-cat-badge" id="modalBadge"></span>
        <span class="project-date" id="modalDate"></span>
      </div>
      <h2 id="modalTitle" style="font-size: 1.7rem; color: var(--headline); margin-bottom: 4px;"></h2>
      <img id="modalImg" class="modal-img" src="" alt="" />
      <div class="modal-block">
        <h4>Problem</h4>
        <p id="modalProblem"></p>
      </div>
      <div class="modal-block">
        <h4>Approach</h4>
        <p id="modalApproach"></p>
      </div>
      <div class="modal-block">
        <h4>Outcome</h4>
        <p id="modalOutcome"></p>
      </div>
      <div class="tags" id="modalTags" style="margin: 18px 0 22px;"></div>
      <div class="project-actions" id="modalActions"></div>
    </div>
  </div>

  <!-- Gallery Lightbox Modal -->
  <div class="modal-overlay" id="lightbox" role="dialog" aria-modal="true" aria-label="Expanded image preview">
    <button class="modal-close" type="button" onclick="closeModal('lightbox')" aria-label="Close image preview">&times;</button>
    <div style="text-align: center;">
      <img id="lightboxImg" class="lightbox-img" src="" alt="Expanded view" />
      <p id="lightboxCaption" class="lightbox-caption"></p>
    </div>
  </div>

  <script>
    // Mobile navbar toggle
    const navToggle = document.getElementById("navToggle");
    const navLinks = document.getElementById("navLinks");
    navToggle.addEventListener("click", () => navLinks.classList.toggle("open"));
    navLinks.querySelectorAll("a").forEach((link) => {
      link.addEventListener("click", () => navLinks.classList.remove("open"));
    });

    // Active nav link highlight on scroll
    const sectionIds = ["about", "projects", "experience", "gallery", "contact"];
    const navAnchors = Array.from(navLinks.querySelectorAll("a"));
    function updateActiveNav() {
      const scrollPos = window.scrollY + 140;
      let current = "";
      sectionIds.forEach((id) => {
        const el = document.getElementById(id);
        if (el && el.offsetTop <= scrollPos) current = id;
      });
      navAnchors.forEach((a) => {
        a.classList.toggle("active", a.getAttribute("href") === `#${current}`);
      });
    }
    window.addEventListener("scroll", updateActiveNav, { passive: true });
    updateActiveNav();

    // Back-to-top button
    document.getElementById("backToTop").addEventListener("click", () => {
      window.scrollTo({ top: 0, behavior: "smooth" });
    });

    // Reusable Filter + Show More controller for Projects, Experience, and Gallery
    const groupConfig = {
      projects: { gridId: "projectsGrid", activeFilter: "all", expanded: false },
      experience: { gridId: "experienceGrid", activeFilter: "all", expanded: false },
      gallery: { gridId: "galleryGrid", activeFilter: "all", expanded: false }
    };

    function renderGroup(groupName) {
      const cfg = groupConfig[groupName];
      const grid = document.getElementById(cfg.gridId);
      const cards = Array.from(grid.children);
      let extraCount = 0;

      cards.forEach((card) => {
        const cats = (card.dataset.category || "").split(/\s+/);
        const matches = cfg.activeFilter === "all" || cats.includes(cfg.activeFilter);
        const isExtra = card.dataset.extra === "true";
        if (matches && isExtra) extraCount++;

        const shouldShow = matches && (cfg.activeFilter !== "all" || cfg.expanded || !isExtra);
        card.classList.toggle("is-hidden", !shouldShow);
      });

      const toggleBtn = document.querySelector(`[data-toggle-group="${groupName}"]`);
      if (toggleBtn) {
        const showToggle = cfg.activeFilter === "all" && extraCount > 0;
        toggleBtn.parentElement.classList.toggle("is-hidden", !showToggle);
        toggleBtn.innerHTML = cfg.expanded ? "Show Less &uarr;" : "Show More &darr;";
      }
    }

    document.querySelectorAll("[data-filter-group]").forEach((bar) => {
      const groupName = bar.dataset.filterGroup;
      bar.querySelectorAll(".filter-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          bar.querySelectorAll(".filter-btn").forEach((b) => b.classList.remove("active"));
          btn.classList.add("active");
          groupConfig[groupName].activeFilter = btn.dataset.filter;
          renderGroup(groupName);
        });
      });
    });

    document.querySelectorAll("[data-toggle-group]").forEach((btn) => {
      btn.addEventListener("click", () => {
        const groupName = btn.dataset.toggleGroup;
        groupConfig[groupName].expanded = !groupConfig[groupName].expanded;
        renderGroup(groupName);
      });
    });

    Object.keys(groupConfig).forEach(renderGroup);

    // Project Case Study Modal
    const projectModal = document.getElementById("projectModal");
    document.querySelectorAll(".view-project-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        const card = btn.closest(".project-card");
        document.getElementById("modalBadge").textContent = card.querySelector(".project-cat-badge").textContent;
        document.getElementById("modalDate").textContent = card.querySelector(".project-date").textContent;
        document.getElementById("modalTitle").textContent = card.querySelector("h3").textContent;
        document.getElementById("modalProblem").textContent = card.dataset.problem || "";
        document.getElementById("modalApproach").textContent = card.dataset.approach || "";
        document.getElementById("modalOutcome").textContent = card.dataset.outcome || "";

        const img = card.querySelector("img");
        const modalImg = document.getElementById("modalImg");
        if (img && img.style.display !== "none" && img.complete && img.naturalWidth > 0) {
          modalImg.src = img.src;
          modalImg.alt = img.alt;
          modalImg.style.display = "block";
        } else {
          modalImg.style.display = "none";
        }

        const tagsWrap = document.getElementById("modalTags");
        tagsWrap.innerHTML = card.querySelector(".tags").innerHTML;

        const actions = document.getElementById("modalActions");
        actions.innerHTML = "";
        if (card.dataset.pdf) {
          actions.innerHTML += `<a href="${card.dataset.pdf}" target="_blank" rel="noopener" class="btn btn-primary" style="padding:10px 20px;font-size:0.85rem;">View PDF Report</a>`;
        }
        if (card.dataset.pbix) {
          actions.innerHTML += `<a href="${card.dataset.pbix}" download class="btn btn-accent-outline" style="padding:10px 20px;font-size:0.85rem;">Download .pbix</a>`;
        }
        if (card.dataset.github) {
          actions.innerHTML += `<a href="${card.dataset.github}" target="_blank" rel="noopener" class="btn btn-ghost" style="padding:10px 20px;font-size:0.85rem;">GitHub Code</a>`;
        }

        projectModal.classList.add("open");
      });
    });

    // Gallery Lightbox
    const lightbox = document.getElementById("lightbox");
    const lightboxImg = document.getElementById("lightboxImg");
    const lightboxCaption = document.getElementById("lightboxCaption");

    function openLightbox(card) {
      const img = card.querySelector("img");
      if (!img || img.style.display === "none" || !img.naturalWidth) return;
      lightboxImg.src = img.src;
      lightboxImg.alt = img.alt;
      lightboxCaption.textContent = card.querySelector("h3").textContent;
      lightbox.classList.add("open");
    }

    // Modal closing helpers
    function closeModal(id) {
      document.getElementById(id).classList.remove("open");
    }

    document.querySelectorAll(".modal-overlay").forEach((overlay) => {
      overlay.addEventListener("click", (e) => {
        if (e.target === overlay) overlay.classList.remove("open");
      });
    });

    document.addEventListener("keydown", (e) => {
      if (e.key === "Escape") {
        document.querySelectorAll(".modal-overlay.open").forEach((m) => m.classList.remove("open"));
      }
    });

    // Testimonials slider
    const slides = Array.from(document.querySelectorAll(".testimonial-slide"));
    const dots = Array.from(document.querySelectorAll(".t-dot"));
    let slideIndex = 0;

    function showSlide(i) {
      slideIndex = (i + slides.length) % slides.length;
      slides.forEach((s, idx) => s.classList.toggle("active", idx === slideIndex));
      dots.forEach((d, idx) => d.classList.toggle("active", idx === slideIndex));
    }

    document.getElementById("tPrev").addEventListener("click", () => showSlide(slideIndex - 1));
    document.getElementById("tNext").addEventListener("click", () => showSlide(slideIndex + 1));
    dots.forEach((d, idx) => d.addEventListener("click", () => showSlide(idx)));
  </script>
</body>
</html>
