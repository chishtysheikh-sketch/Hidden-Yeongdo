# Hidden Yeongdo – small-group tours on Yeongdo, Busan

Fully static website for GitHub Pages: HTML + CSS + vanilla JavaScript, no build step,
**no database, no server, no login**. Everything runs in the visitor's browser.

## Pages
- `index.html` – hero, trip overview, three destinations, sunset widget, top questions
- `about.html` – story, founder, values
- `packages.html` – 1-Day Tour (hour-by-hour timeline), Half-day Sunset Walk, prices, booking terms
- `gallery.html` – filterable photo gallery, lightbox, media, OpenStreetMap (Leaflet)
- `faq.html` – common questions (accordion + search) and an "Ask your own question" form
- `contact.html` – booking form with live estimated total, plus phone / KakaoTalk / email

Every page has the top contact bar, a day/night toggle, the mobile menu, a **Book** button in the
header and a floating **Contact us** button (bottom-right) that opens call / KakaoTalk / email links.

## Files
```
css/style.css      all styles (part 14 = night mode, part 16 = floating Contact us button)
js/main.js         all scripts; every part checks if its element exists, so one file works on all pages
images/, videos/   media
site-info.json     your business details  →  tools/fill-info.py writes them into the pages
sitemap.xml, robots.txt
```

## Forms (simulated sending)
GitHub Pages only serves static files, so there is nowhere to send form data. As the project brief
asks, both forms (`contact.html` booking, `faq.html` question) **simulate** sending
(`js/main.js` part 8):
1. JavaScript checks every field and shows a clear error under the field.
2. When everything is valid, the visitor sees e.g. "Thank you, Mina! Your request is ready. We will
   reply to … within 24 hours." and the form is cleared.
3. **No data is sent or stored anywhere.** Under each form the visitor can contact you directly:
   call 010-4329-4220, KakaoTalk ID `chishty`, or email chishtysheikh@gmail.com.

Messages are written with `textContent` (never `innerHTML`). A hidden honeypot field catches simple bots.

## Live chat (removed)
The Tawk.to live chat was removed; the floating button now only shows call / KakaoTalk / email.
To bring Tawk.to back, paste this snippet before `</body>` on every page and remove the `.fab` block:

<!--
<script type="text/javascript">
var Tawk_API = Tawk_API || {}, Tawk_LoadStart = new Date();
(function () {
  var s1 = document.createElement("script"), s0 = document.getElementsByTagName("script")[0];
  s1.async = true;
  s1.src = "https://embed.tawk.to/6b07f23e8d60633cf9bf527d/1k8bgkhqj";
  s1.charset = "UTF-8";
  s1.setAttribute("crossorigin", "*");
  s0.parentNode.insertBefore(s1, s0);
})();
</script>
-->
(The snippet is inside an HTML comment above – open README.md as text to copy it.)

## Your business details (one place)
Contact details, prices and links that are not decided yet appear as `{{TOKENS}}` in the pages.
Fill in `site-info.json` and run `python3 tools/fill-info.py` – it writes the filled-in fields into every
page and lists what is still missing. You can run it again after filling in more fields.
Prices, phone, KakaoTalk ID and Gmail are already in the pages.

Search the project for `TODO` to find everything that still needs your decision.

## Adding a FAQ question
Copy one `<li class="faq-item">…</li>` block in `faq.html`,
change the text and ids, and add the same question to the FAQPage JSON-LD in the page's `<head>`.

## Exchange rate
The "approx. US$" prices use `KRW_PER_USD` in `js/main.js` (part 13). Update it now and then.

## Deploy on GitHub Pages
Push this folder to a repository → Settings → Pages → Deploy from branch `main` / root.
Then submit `sitemap.xml` in Google Search Console.
