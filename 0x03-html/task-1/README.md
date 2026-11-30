# Task 1: Project Setup & Document Foundations

## Project Plan
- **Chosen Organisation:** Buna & Grain Café — a specialty coffee shop and neighborhood bakery serving Ethiopian single-origin coffee, fresh pastries, and quiet study/work tables.
- **Target Visitors:** Students, exam candidates, remote workers, and neighborhood visitors looking for coffee, bakery items, and a calm space to read or meet.
- **Planned Four Pages:**
  - `index.html` (Home): Introduces Buna & Grain Café, highlights drinks and ordering steps, links to a page section and an external site, and shows local café images.
  - `about.html` (About): Explains the café's mission, bean sourcing, and community role using semantic `<article>`, `<section>`, and `<aside>` elements.
  - `schedule.html` (Schedule): Shows opening hours and tasting/event sessions in a table, plus local audio/video media, a map `<iframe>`, a `<blockquote>`, and a `<pre><code>` sharing snippet.
  - `register.html` (Register): Provides a native-validated membership/tasting registration form (`POST`) and a quick search form (`GET`).

## Questions & Answers
1. **Difference between a tag, an element, and an attribute:**
   A tag is the markup delimiter in angle brackets like `<p>` or `</p>`. An element is the full construct made of the opening tag, content, and closing tag (or a void element by itself). An attribute is a `name="value"` pair inside an opening tag that adds metadata or behavior, such as `lang="en"` or `src="images/coffee.jpg"`.
2. **Void elements used and why they have no closing tag:**
   I used `<meta>`, `<hr>`, and `<img>`. Void elements cannot hold text or nested elements inside them, so a closing tag is not needed.
3. **What `rel="noopener"` protects against:**
   When a link uses `target="_blank"`, `rel="noopener"` stops the new page from accessing `window.opener` to redirect or manipulate the original page (reverse tabnabbing) and keeps browsing contexts separate.
4. **Differences between written HTML and the DevTools Elements panel:**
   The Elements panel displays the parsed live DOM, so browsers may auto-close tags, insert implied elements like `<tbody>`, or adjust markup compared to the raw source file.