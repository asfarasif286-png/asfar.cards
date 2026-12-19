# Asfar AI Studio – Animated Greeting Cards

Five animated card themes you personalise and send as a link. Plain HTML/CSS/JS: no build step, no accounts, no paid services.

| Theme key | Look |
|---|---|
| `emerald` | Luxury Emerald & Gold: ornate gold frame, italic serif, book-style opening |
| `snow` | Magical Snowfall: frosted glass, glowing lights, slow flip |
| `silver` | Minimal White & Silver: thin type, cover slides up |
| `corporate` | Premium Corporate: left-aligned, monogram of the sender's company, fade-through opening |
| `newyear` | New Year 2027: fireworks, gold sparkles, live countdown to 1 Jan 2027 |

## Files
```
index.html      Card Studio (the editor you use for customers)
card.html       The page the recipient opens
bulk.html       Many links from a spreadsheet
tools/record.py Makes MP4 + GIF files of a card
assets/         engine.js (themes + effects), card.css, editor.js/.css, bulk.js
```

## 1. Try it on your computer
You need Python (already on Mac/Linux; on Windows install from python.org).
1. Open a terminal in this folder and run `python3 -m http.server 8000` (Windows: `python -m http.server 8000`).
2. Open http://localhost:8000 in Chrome, Edge, Safari or Firefox.

## 2. Make a card for a customer
1. On **Card Studio** type the recipient, your customer's name as sender, and the message (max 300 characters).
2. Pick a theme. Optional: change colours, set Animation to Calm/Off, untick the small "Crafted by Asfar AI Studio" line for white-label orders.
3. On a phone use the **Edit** and **Preview & share** tabs at the top.
4. **Customer preview** shows exactly what the recipient will see. Use it for client approval.

## 3. Get the personal link
Under the preview: **Copy link**, **Open card**, **WhatsApp**, **Email** (and **Share** on phones). The link looks like
`https://yoursite.netlify.app/card.html?t=corporate&to=Ahmed&from=Northwind&msg=Happy%20holidays`
Options: `t` theme, `to`, `from` (40 chars), `msg` (300), `fx` full|calm|off, `b1` `b2` `ac` colours (hex, no `#`), `br=0` hides the studio line, `embed=1` auto-opens and hides buttons (for recording).
Links made on localhost only work on your computer. Deploy first (step 4), then create links.

## 4. Put it online with Netlify (free, no coding)
1. Create a free account at https://app.netlify.com
2. Go to https://app.netlify.com/drop
3. Drag this whole folder onto the page. Wait ~20 seconds.
4. Netlify shows your address (e.g. `https://happy-card-123.netlify.app`). Open `/index.html` on it to use the studio.
5. Optional: Site settings > Change site name, or add your own domain.
To update later, drag the folder onto the same site's **Deploys** page.
Note: WhatsApp/Facebook link previews show a generic title, not the recipient's name (static hosting limitation).

## 5. Make MP4 and GIF videos
Videos are silent. One-time setup: install Python, ffmpeg (https://ffmpeg.org), then
`pip install playwright` and `playwright install chromium`.
Then, using the customer's **deployed** link:
```
python3 tools/record.py "https://yoursite.netlify.app/card.html?t=emerald&to=Sara&from=Ali" sara --seconds 14
```
This creates `sara.mp4` (720x1280, vertical, good for WhatsApp/Instagram stories) and `sara.gif`. Option `--size 1080x1920` for larger output (the page is captured at half that size and upscaled, so the 720x1280 default is the sweet spot). Use `--seconds 18` for longer messages.
No setup alternative: open the link with `&embed=1`, and use your phone/PC screen recorder.

## 6. Add a theme
Open `assets/engine.js`, copy one entry in the `T` object, give it a new key and change: `n` (name), `bg` (2 colours), `ac` (accent), `tx` (text), `font`, `fx` (any of `snow lights tree spark fireworks count`), `title`, `sign`, `snow` colour, `def` (default message). It appears in the editor automatically. For a unique layout add rules starting `[data-t=yourkey]` in `assets/card.css` (copy the `corporate` block as a starting point).

## 7. Bulk cards for companies
1. Make a spreadsheet with columns `to,from,msg,t` (optional `b1,b2,ac,fx,br`). Export as CSV.
2. Open `bulk.html`, put your deployed `card.html` address in the first box, paste the CSV, click **Generate links**, then **Download CSV**.
3. Send each person their link (mail-merge works with the downloaded file).

## Quality notes
Tested in headless Chromium (desktop and a 390x844 touch phone): all editor controls, all five themes, links, copy, customer preview, bulk CSV, sound button, replay, share fallback, URL-injection attempts, reduced-motion, and the recorder. Not tested: Safari, Firefox, real phones, actual audio output, the browser's native Share sheet, WhatsApp/mail apps. Open one card on your own phone before delivering to a client.
Accessibility: respects "reduce motion"; text is rendered as plain text only; sound only starts when the user taps the button.
