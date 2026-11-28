<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Stitch &amp; Teach · Cairo University Veterinary Medicine</title>
  <style>
    :root {
      --navy: #0a2342;
      --blue: #16417a;
      --teal: #0e8a96;
      --gold: #c8a04a;
      --gold-soft: #f0d58a;
      --ink: #14243b;
      --mute: #55657d;
      --line: #dde5ef;
      --bg: #f3f6fa;
      --paper: #ffffff;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
      background: var(--bg);
      color: var(--ink);
      line-height: 1.6;
    }

    .serif, h1, h2, h3 {
      font-family: Georgia, "Times New Roman", serif;
    }

    .top {
      background: linear-gradient(135deg, var(--navy) 0%, var(--blue) 100%);
      color: #ffffff;
      padding: 40px 20px 36px;
      border-bottom: 4px solid var(--gold);
    }

    .container {
      max-width: 960px;
      margin: 0 auto;
    }

    .badge {
      display: inline-block;
      background: rgba(240, 213, 138, 0.16);
      color: var(--gold-soft);
      border: 1px solid rgba(200, 160, 74, 0.45);
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 0.82rem;
      letter-spacing: 0.4px;
      margin-bottom: 12px;
    }

    .top h1 {
      font-size: clamp(1.9rem, 4vw, 2.7rem);
      font-weight: 700;
      letter-spacing: 0.3px;
      margin-bottom: 8px;
    }

    .top p.subtitle {
      color: #dce7f5;
      font-size: 1.02rem;
      max-width: 680px;
    }

    .welcome-banner {
      background: var(--paper);
      border: 1px solid var(--line);
      border-right: 5px solid var(--teal);
      border-radius: 14px;
      padding: 24px 26px;
      margin: -22px auto 28px;
      box-shadow: 0 10px 25px rgba(10, 35, 66, 0.07);
      position: relative;
      z-index: 2;
    }

    .welcome-banner h2 {
      color: var(--navy);
      font-size: 1.35rem;
      margin-bottom: 8px;
    }

    .welcome-banner p {
      color: var(--ink);
      font-size: 0.98rem;
      margin-bottom: 10px;
    }

    .welcome-banner .encouragement {
      color: var(--teal);
      font-weight: 600;
      font-size: 0.95rem;
    }

    .section-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 16px;
    }

    .section-header h2 {
      color: var(--navy);
      font-size: 1.45rem;
    }

    .section-header span {
      color: var(--mute);
      font-size: 0.9rem;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(265px, 1fr));
      gap: 18px;
      margin-bottom: 36px;
    }

    .card {
      background: var(--paper);
      border: 1px solid var(--line);
      border-radius: 14px;
      padding: 20px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
    }

    .card:hover {
      transform: translateY(-3px);
      box-shadow: 0 12px 24px rgba(10, 35, 66, 0.08);
      border-color: var(--teal);
    }

    .card-tag {
      display: inline-block;
      font-size: 0.76rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.6px;
      color: var(--teal);
      background: rgba(14, 138, 150, 0.1);
      padding: 3px 9px;
      border-radius: 6px;
      margin-bottom: 10px;
      width: fit-content;
    }

    .card h3 {
      color: var(--navy);
      font-size: 1.18rem;
      margin-bottom: 8px;
    }

    .card p {
      color: var(--mute);
      font-size: 0.93rem;
    }

    .cta-box {
      background: var(--navy);
      color: #ffffff;
      border-radius: 16px;
      padding: 28px 24px;
      text-align: center;
      margin-bottom: 32px;
      border-bottom: 4px solid var(--gold);
    }

    .cta-box h2 {
      color: var(--gold-soft);
      font-size: 1.4rem;
      margin-bottom: 8px;
    }

    .cta-box p {
      color: #dce7f5;
      max-width: 620px;
      margin: 0 auto 18px;
      font-size: 0.96rem;
    }

    .btn {
      display: inline-block;
      background: var(--gold);
      color: var(--navy);
      font-weight: 700;
      text-decoration: none;
      padding: 11px 22px;
      border-radius: 10px;
      font-size: 0.95rem;
      transition: background 0.2s ease, transform 0.2s ease;
    }

    .btn:hover {
      background: var(--gold-soft);
      transform: translateY(-1px);
    }

    footer {
      text-align: center;
      padding: 22px 16px 34px;
      color: var(--mute);
      font-size: 0.88rem;
      border-top: 1px solid var(--line);
    }
  </style>
</head>
<body>
  <header class="top">
    <div class="container">
      <div class="badge">Cairo University · Veterinary Surgery &amp; Anesthesia</div>
      <h1>Stitch &amp; Teach</h1>
      <p class="subtitle">
        A structured practical reference for veterinary surgical suturing — built to make every technique clear, repeatable, and shareable.
      </p>
    </div>
  </header>

  <main class="container">
    <section class="welcome-banner" aria-label="Welcome message">
      <h2>Welcome to Stitch &amp; Teach — أهلاً بك في رحلة الإتقان العملي</h2>
      <p>
        Every confident surgeon starts with steady hands, clear principles, and consistent practice. This space brings together core surgical suture patterns in one clean reference so you can review faster before labs, exams, and clinical cases.
      </p>
      <p class="encouragement">
        لا تتردد في البدء خطوة بخطوة، وانشر الفائدة مع زملائك — فالعلم الذي يُشارَك يثبت ويُلهِم غيرك.
      </p>
    </section>

    <section aria-label="Core suture patterns">
      <div class="section-header">
        <h2>Core Suturing Modules</h2>
        <span>7 Essential Patterns</span>
      </div>

      <div class="grid">
        <article class="card">
          <div>
            <span class="card-tag">Appositional</span>
            <h3>Simple Interrupted</h3>
            <p>Individual stitches providing secure wound edge alignment and independent holding strength.</p>
          </div>
        </article>

        <article class="card">
          <div>
            <span class="card-tag">Appositional</span>
            <h3>Simple Continuous</h3>
            <p>Efficient running suture for rapid closure along uniform tissue margins with even tension.</p>
          </div>
        </article>

        <article class="card">
          <div>
            <span class="card-tag">Tension</span>
            <h3>Horizontal Mattress</h3>
            <p>Distributes tension across wound edges and supports eversion or clean tissue apposition.</p>
          </div>
        </article>

        <article class="card">
          <div>
            <span class="card-tag">Tension</span>
            <h3>Vertical Mattress</h3>
            <p>Combines deep and superficial bites to relieve tension and align skin edges precisely.</p>
          </div>
        </article>

        <article class="card">
          <div>
            <span class="card-tag">Reinforced</span>
            <h3>Cruciate (Cross-Stitch)</h3>
            <p>Adds extra resistance against tension while remaining quick to place and inspect.</p>
          </div>
        </article>

        <article class="card">
          <div>
            <span class="card-tag">Inverting</span>
            <h3>Lembert &amp; Cushing</h3>
            <p>Inverts seromuscular layers cleanly for hollow organ closure without penetrating the lumen.</p>
          </div>
        </article>
      </div>
    </section>

    <section class="cta-box" aria-label="Share and publish">
      <h2>Ready to Practice &amp; Share?</h2>
      <p>
        Bookmark this page for quick lab revision, share the link with your study group, and keep building your clinical precision one stitch at a time.
      </p>
      <a class="btn" href="#top" onclick="window.scrollTo({top: 0, behavior: 'smooth'}); return false;">Back to Top</a>
    </section>
  </main>

  <footer>
    Designed by TIBA DESIGNS · Stitch &amp; Teach · Veterinary Surgical Reference
  </footer>
</body>
</html>
