<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Your Name — Data Analyst Portfolio</title>

  <!-- Clean geometric font with safe system fallback -->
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
      --card-bg: rgba(255, 255, 255, 0.04);
      --card-border: rgba(255, 255, 255, 0.11);
      --headline: #eaecdf;
      --text: #f3f5f8;
      --text-muted: #aeb6c2;
      --accent: #38bdf8;
      --accent-hover: #5cc9fa;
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

    /* ===== Light Sticky Top Navbar ===== */
    .navbar {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      height: 58px;
      background: var(--nav-bg);
      color: var(--nav-text);
      border-bottom: 1px solid rgba(0, 0, 0, 0.06);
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
      font-weight: 600;
    }

    .nav-toggle {
      display: none;
      background: none;
      border: none;
      cursor: pointer;
      padding: 6px;
      color: var(--nav-text);
    }

    /* ===== Full-Screen Dark Gradient Hero ===== */
    .hero {
      min-height: 100vh;
      padding: 110px 24px 56px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      position: relative;
      background:
        radial-gradient(ellipse 80% 50% at 50% 0%, rgba(110, 118, 128, 0.28), transparent 65%),
        linear-gradient(180deg, var(--bg-top) 0%, #242930 34%, var(--bg-mid) 68%, var(--bg-deep) 100%);
    }

    .status-pill {
      display: inline-flex;
      align-items:
