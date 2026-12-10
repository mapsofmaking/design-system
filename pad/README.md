# pad/ — Maps of Making on pad.mapsofmaking.org

The mom-team collective's pad (nicolasdb/solid-pad, instance `/srv/pad-mom`).

- `compose.override.yml`: mounts `skins/kit/skin.css` and `tokens/fonts/` over the
  pad's default skin, and `landing/site/` as the landing page. How to load it: its header.
- `landing/`: the landing's source, built with nicolasdb/solid-ui (OpenUI Lang, static HTML):
  `brief.md` (what is true, written by a person), `instance.json` (language, title, sign-in
  address, providers offered), `voice.json`, `page.oui` (the reviewed page).
- `landing/site/`: the built page, committed so the server builds nothing. Its skin is
  the pad's own (`/static/skins/solid-pad/styles/skin.css`): one skin for the pad and its door.

## Rebuild the landing

In a solid-ui checkout (`npm install` once):

```sh
node scripts/check.mjs <design-system>/pad/landing/page.oui
node scripts/build.mjs <design-system>/pad/landing <design-system>/skins/kit/skin.css <design-system>/tokens/fonts /tmp/mom-landing
cp /tmp/mom-landing/index.html <design-system>/pad/landing/site/
cp /tmp/mom-landing/styles/{core,ui}.css <design-system>/pad/landing/site/styles/
```

then make the three stylesheet links of `site/index.html` absolute, as they are now
(the page is served at `/signin`, where a relative link would miss):
`styles/core.css` and `styles/ui.css` under `/static/skins/solid-pad/landing/`,
`styles/skin.css` as `/static/skins/solid-pad/styles/skin.css`.

Built 2026-12-10 with solid-ui `33d1fc2` (branch `claude/pad-accounts`: the `#pad-accounts` mount and `/ep_solid_oidc/accounts.js`). Language: English (`instance.json` `lang`;
the lint holds every sentence to it).

## What the skin does not give the landing

MoM's skin has no `--wall` or `--motif` (OpenFab's design system has them): the landing is
plain paper and ink, never broken. A wall for MoM is a later skin choice.
