---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: default
title: "Full-Stack Ruby on Rails Developer"
---

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Source+Serif+4:opsz,wght@8..60,600;8..60,700&display=swap" rel="stylesheet">

<style>
:root {
  --rails-red: #cc0000;
  --ink: #1f2328;
  --muted: #6b7280;
  --bg: #ffffff;
  --surface: #f8f9fa;
  --border: #e5e7eb;
}

body {
  background: var(--bg);
  color: var(--ink);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

main.page-content { padding-top: 0; }

.container {
  max-width: 1040px;
  margin: 0 auto;
  padding: 3.5rem 1.25rem 4.5rem;
  display: grid;
  gap: 2.25rem;
}

.hero {
  display: grid;
  gap: 0.75rem;
}

.eyebrow {
  font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial;
  text-transform: uppercase;
  letter-spacing: 0.16em;
  font-size: 0.75rem;
  color: var(--muted);
  font-weight: 600;
}

.hero h1 {
  font-family: "Source Serif 4", ui-serif, Georgia, Cambria, Times, serif;
  font-weight: 700;
  font-size: clamp(2.25rem, 6vw, 3.25rem);
  line-height: 1.2;
  margin: 0.25rem 0 0.5rem;
}

.lede {
  font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial;
  font-size: 1.05rem;
  max-width: 65ch;
  color: #374151;
  margin: 0.25rem 0 0.75rem;
}

.actions { display: flex; flex-wrap: wrap; gap: 0.75rem; }

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 2.5rem;
  padding: 0 1.1rem;
  border-radius: 10px;
  font-weight: 600;
  text-decoration: none;
  border: 1px solid var(--border);
  box-shadow: 0 1px 0 rgba(0,0,0,0.03);
  transition: background .15s ease, color .15s ease, border-color .15s ease;
}

.btn.primary {
  background: var(--rails-red);
  border-color: #a80000;
  color: #fff;
}
.btn.primary:hover { background: #b50000; border-color: #8f0000; }

.btn.secondary { color: var(--ink); background: #fff; }
.btn.secondary:hover { background: #f3f4f6; }

.section {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 1.5rem 1.25rem;
}

.section h2 {
  font-family: "Source Serif 4", ui-serif, Georgia, Cambria, Times, serif;
  font-weight: 700;
  font-size: 1.5rem;
  margin: 0 0 0.75rem;
}

.prose { font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial; }
.prose p { margin: 0; color: #374151; }
.prose ul { margin: 0.5rem 0 0; padding-left: 1.1rem; }
.prose li { margin: 0.25rem 0; }

.tags { display: flex; flex-wrap: wrap; gap: 0.5rem; margin-top: 0.5rem; }
.tag {
  font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial;
  font-size: 0.9rem;
  padding: 0.35rem 0.6rem;
  border-radius: 999px;
  background: #ffffff;
  border: 1px solid var(--border);
}

.code-block {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
  background: #fff;
  border: 1px solid var(--border);
  border-left: 4px solid var(--rails-red);
  border-radius: 8px;
  padding: 1rem 1rem 1rem 0.85rem;
  font-size: 0.95rem;
}

.steps { counter-reset: step; padding-left: 1rem; }
.steps li { margin: 0.35rem 0; }

.cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 0.75rem; margin-top: 0.75rem; }
.card {
  background: #fff;
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 1rem;
}
.card h3 { margin: 0 0 0.25rem; font-size: 1rem; }
.card a { color: var(--rails-red); text-decoration: none; font-weight: 600; }
.card a:hover { text-decoration: underline; }

@media (max-width: 720px) {
  .container { padding: 2rem 1rem 3rem; }
  .hero h1 { font-size: 2rem; }
}

/* Mobile-first refinements */
@media (max-width: 640px) {
  .container { padding: 1.5rem .9rem 2.25rem; }
  .section { padding: 1.1rem .9rem; }
  .hero h1 { font-size: 1.75rem; line-height: 1.25; }
  .lede { font-size: 1rem; }
  .actions { gap: .6rem; }
  .actions .btn { width: 100%; height: 2.75rem; font-size: 1rem; }
  .cards { grid-template-columns: 1fr; gap: .6rem; }
  .tags { gap: .4rem; }
  .tag { font-size: .95rem; padding: .45rem .65rem; }
  .code-block { overflow-x: auto; }
  pre, code { white-space: pre-wrap; word-break: break-word; }
}
</style>

<div class="container">
  <section class="hero">
    <p class="eyebrow">Ruby on Rails Developer</p>
    <h1>Designing and shipping reliable Rails applications.</h1>
    <p class="lede">I focus on clear architecture, fast feedback, and a polished UX—so your product feels great and scales with confidence.</p>
    <div class="actions">
      <a class="btn primary" href="https://t.me/erh_19" target="_blank" rel="noopener">Start a project</a>
      <a class="btn secondary" href="https://github.com/amsak1983" target="_blank" rel="noopener">GitHub</a>
    </div>
  </section>

  <section class="section">
    <h2>Profile</h2>
    <div class="prose">
      <p>I'm a <strong>full‑stack Rails engineer</strong> building maintainable, production‑ready web apps. I value simplicity, performance, and thoughtful developer experience.</p>
    </div>
  </section>

  <section class="section">
    <h2>Capabilities</h2>
    <div class="prose">
      <ul>
        <li>API‑first backend with robust domain modeling</li>
        <li>Hotwire/Stimulus interfaces that feel instant</li>
        <li>PostgreSQL design, indexing, and query tuning</li>
        <li>RSpec, CI, and pragmatic observability</li>
        <li>Dockerized deploys to AWS or YC</li>
      </ul>
    </div>
  </section>

  <section class="section">
    <h2>Selected Stack</h2>
    <div class="tags">
      <span class="tag">Ruby</span>
      <span class="tag">Rails</span>
      <span class="tag">Hotwire</span>
      <span class="tag">Stimulus</span>
      <span class="tag">PostgreSQL</span>
      <span class="tag">Redis</span>
      <span class="tag">RSpec</span>
      <span class="tag">Docker</span>
      <span class="tag">Kubernetes</span>
      <span class="tag">AWS</span>
    </div>
  </section>

  <section class="section">
    <h2>Philosophy</h2>
    <div class="code-block">
<pre><code class="language-ruby">class ProfessionalDeveloper
  def values
    %w[Clarity Reliability Performance Empathy]
  end

  def deliver
    iterate until solution.elegant?
  end
end</code></pre>
    </div>
  </section>

  <section class="section">
    <h2>Approach</h2>
    <ol class="steps">
      <li>Align on goals and constraints</li>
      <li>Model the domain and boundaries</li>
      <li>Ship vertical slices with tests</li>
      <li>Measure, iterate, simplify</li>
    </ol>
  </section>

  <section class="section" id="contact">
    <h2>Let’s connect</h2>
    <div class="prose">
      <p>Have a project in mind or need help leveling up an existing app?</p>
      <div class="cards">
        <div class="card">
          <h3>Email</h3>
          <a href="mailto:CHANGE_THIS@amsak1983.dev">CHANGE_THIS@amsak1983.dev</a>
        </div>
        <div class="card">
          <h3>GitHub</h3>
          <a href="https://github.com/amsak1983" target="_blank" rel="noopener">github.com/amsak1983</a>
        </div>
        <div class="card">
          <h3>LinkedIn</h3>
          <a href="https://www.linkedin.com/in/amsak1983/" target="_blank" rel="noopener">linkedin.com/in/amsak1983</a>
        </div>
      </div>
    </div>
  </section>
</div>
