# FERIT — Hand Woven Silk (demo storefront)
Built 2026-12-10. Original brand/copy (inspired by genre of a reel Mohd sent; no copied name/logo/text).
Sections: sticky header+bag, hero, Six Moods collections, Try the Look (5 colourways, selective hue-shifted model), Pick a Silk (6 weaves), product rail (10 products ₹24,900–₹88,330, quick-view modal), editorial, Bridal Collection, Three Silks customizer (live price), cart drawer + demo WhatsApp checkout, footer.
Images: 4 AI-generated originals (boutique hero, red model, silk flat-lay, bridal editorial) in assets_src/; derive.py crops + selective red-hue shifts -> 19 JPEGs (49–212 KB each) embedded as base64 data URIs in a JS IMG map in index.html (2.7 MB total, text-only push safe). template.html is the source without embedded assets; rebuild: python inject assets.json.
Repo: mubashirari1/resham-silk (GitHub Pages-ready index.html at root).
