# Delia's Styling Salon: demo site

Demo website concept for **Delia's Styling Salon**, 111 N 5th St, Jarrell, TX 76537 · (512) 598-3002 · 4.6★ (27) · Tue–Sat (Wed to 6, others to 7).

Plain HTML, CSS and JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.

## Built in
- **Motion:** staggered scroll reveals and count-up numbers, all off under `prefers-reduced-motion`.
- **Accessibility:** semantic landmarks, skip link, keyboard menu (Escape closes), labelled forms with inline errors, AA contrast. axe-core scan: 0 violations.
- **Security:** strict Content-Security-Policy (no inline script/style, no third-party hosts), self-hosted fonts, headers in `_headers` (Netlify/Cloudflare) and `vercel.json`. Forms have a honeypot and client-side checks and send nothing (demo). Wire to a real endpoint and validate on the server before launch.

## Pain points it answers
- The building still carries a big 'Cougar Country' mural, so the name on the sign is confusing; the site tells people what to look for.
- 15+ years with nothing online but a Maps pin: a simple, warm site with services and a big call button.
- No services or hours anywhere people search: services grid + live open/closed.
- Owner-operator size: no booking software needed, everything routes to the phone.

## Look
Young Serif + Mulish. Lilac, aubergine and marigold, highlighter headline, illustrated hero.

## To confirm (marked * on the site)
- Every service (none listed publicly).
- Team size: reviews mention 'both ladies' and a Spanish-speaking stylist.
- 15+ years (from the lead list).
- Photos are from the public Google listing; the shampoo photo is assumed to be Delia.
