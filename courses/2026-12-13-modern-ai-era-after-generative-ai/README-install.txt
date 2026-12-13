Modern AI Era After Generative AI: My Notes from the Spark to the Horizon (Hugo / Wowchemy course folder)

INSTALL
  Copy this folder to:  content/courses/2026-12-13-modern-ai-era-after-generative-ai/
  (next to your 2026-12-12-aws-cloud-four-peak-expedition and 2026-01-01-llm-multimodal courses)
  _index.md = course landing page; lecture-XX-*.md = chapters (weights 10..170).

REQUIREMENTS
  - Wowchemy `spoiler` and `icon` shortcodes (same as the AWS course)
  - markup.goldmark.renderer.unsafe = true   (diagrams are inline HTML + <style>)
  - MATH: every page has `math: true` in its front matter. Wowchemy loads KaTeX for those pages.
    Equations are written as $$ ... $$ inside <div class="aq-eq"> boxes (raw HTML, so Markdown cannot mangle them).
    Inline math uses $...$ with HTML entities for backslash/underscore so Goldmark does not eat them.
    If your theme version renders $$ differently, enable math site-wide in config/_default/params.yaml
    (`math.enable: true`) or check your KaTeX auto-render delimiters.

NOTES
  - Diagrams, equation boxes, chat bubbles (Lionel / Teacher Kao), heatmaps, bar charts and timelines are pure HTML/CSS, light/dark friendly.
  - Course text is English (technical terms match papers and model cards).
  - Model names, versions and benchmark numbers are illustrative and dated; verify against current model cards and papers.
  - Code snippets are teaching code (PyTorch); run the Hands-on labs to confirm versions on your machine.
