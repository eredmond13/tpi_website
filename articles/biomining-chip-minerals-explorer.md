---
title: "Biomining and U.S. Minerals: An Interactive Explorer"
date: 2026-12-02
category: Policy infographic
author: "Siva Selvam"
summary: An interactive guide to where biomining could, and could not, reduce U.S. reliance on China for five minerals that chipmaking depends on.
image: /pictures/publications/biomining-chip-minerals-explorer.jpg
imageAlt: A chart asking three questions of cobalt, nickel, rare earths, gallium and germanium, with cobalt the only mineral answering yes to all three
hubs: ["critical-infrastructure"]
hideFeatureImage: true
pdf: /files/biomining-explorer/biomining-compendium.pdf
pdfTitle: "Compendium of Summer 2026 Biomining Work"
pdfPages: 47
pdfSize: 0.8 MB
---

<p><a href="{{ '/files/biomining-explorer/biomining-compendium.pdf' | url }}" target="_blank" rel="noopener">Read the full compendium (PDF)</a></p>

Can biomining, the use of microbes to extract metals, reduce U.S. reliance on China for the minerals
that go into chips? This interactive explorer works through the answer for five of them: cobalt,
nickel, rare earths, gallium and germanium.

It asks the same three questions of each. Can biomining extract it? Can it produce real volume? And
would that volume replace supply China controls? Only cobalt clears all three, and only narrowly. The
explorer then shows how much difference different levels of investment would make, and how biomining
compares with stockpiles, allied sourcing and recycling. It is adapted for a general audience from the
institute's Summer 2026 biomining compendium.

<div class="bm-embed" style="width:min(62rem, calc(100vw - 2.5rem));">
<iframe id="bm-explorer" src="{{ '/files/biomining-explorer/index.html' | url }}" title="Interactive explorer: biomining and U.S. minerals" style="display:block;width:100%;height:2600px;border:0;"></iframe>
</div>

<script>
(function () {
  var frame = document.getElementById("bm-explorer");
  if (!frame) return;
  window.addEventListener("message", function (e) {
    if (e.source !== frame.contentWindow || !e.data) return;
    if (e.data.bmHeight) frame.style.height = e.data.bmHeight + "px";
    if (typeof e.data.bmScrollTo === "number") {
      var header = document.querySelector(".site-header");
      var offset = (header ? header.offsetHeight : 90) + 16;
      var top = frame.getBoundingClientRect().top + window.scrollY + e.data.bmScrollTo - offset;
      window.scrollTo({ top: top, behavior: "smooth" });
    }
  });
})();
</script>

[Open the explorer in its own window]({{ '/files/biomining-explorer/index.html' | url }})
