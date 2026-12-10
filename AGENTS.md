# Dreep docs

Mintlify site for docs.dreep.cloud. Pages are MDX with YAML frontmatter, settings live in `docs.json`, and the API reference is generated from `openapi.yaml`.

## Run and check

- `./dev.sh` runs `mint dev` with the API playground pointed at a local dreep_server.
- `npx mint validate` must pass before a change is merged.

## Look and feel

The docs share the landing page's look but stay a plain docs site: no hero, landing-page sections, extra navbar links or footer.

- Colours (`docs.json`): plum `#4A073A` in light mode, emerald `#10B981` in dark mode, magenta `#CC1D86` as the hover accent.
- Canvas: grey `#f4f4f5` page with white cards (dark: `#060607` with `#111113` surfaces), plus a faint glow from `images/background/`.
- Fonts: League Spartan headings at weight 300, Inter body, Fira Code for code.
- Bevels and radius live in `style.css`. Shadow values are copied 1:1 from `constants/bevel.ts` in the landing page and dashboard. Change all three together, and never hand-write a new shadow. Radius is 18px for cards, code and panels, and full pills for buttons and search.
- Target Mintlify's `data-layout-item` and `data-component-item` attributes, not its class names, which change between releases.
- Ask before changing brand colours or fonts.

## Content rules

- Every public route in dreep_server `src/routes/http.routes.ts` needs an entry in `openapi.yaml` and a page under `api-reference/`.
- Transform parameters must match `src/utils/transformParamsSchema.ts` in dreep_server.
- Show examples in curl, Node, Python and Go where an SDK supports the call.

## Writing style

- Second person, active voice, one idea per sentence.
- Sentence case headings, written plainly. No numbered headings and no slogans.
- Error messages are plain sentences, never codes like `TOPUP_BELOW_MINIMUM`.
- Bold for UI elements: click **Settings**.
- Code formatting for file names, commands, paths and parameters.
