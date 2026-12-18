# Design rules

Rules for how this site looks. The home page (`_pages/about.md`) follows them first; other pages move over later. The style is
"editorial minimal": one narrow column, serif titles over a sans body, black and grey only, text only.

Picked by the site owner in pairwise comparisons, informed by a survey of about 40 academic homepages (Jon Barron, Yilun Du,
Rex Cheng, Korean KAIST/SNU/POSTECH grad students) and CV/website guides (Butterick's _Practical Typography_, MIT CommLab, MIT
CAPD, Berkeley Townsend Center, Dartmouth).

## Layout

- One column, no sidebar. Content width stays near 46rem (about 70–80 characters per line).
- Space separates groups; lines are a last resort. The gap between sections is at least twice the gap inside one.
- News and Publications share one left edge: dates and venues sit in a fixed `5.5rem` column, text starts after it. Under
  576px the column stacks above the text. Awards and Education use the timeline instead (date above the text).

## Type

- Two families only. Serif (`Iowan Old Style`, `Palatino`, `Georgia`) for paper titles. Sans (the theme default) for everything
  else.
- Four sizes only:
  - `0.95rem`: body, news text, timeline text.
  - `0.92rem` serif: paper titles.
  - `0.8rem`: metadata (authors, dates).
  - `0.7rem`: paper links (`[paper] [code]`), at opacity 0.5.
  - `1.05rem` bold uppercase, `0.06em` letter-spacing, with a short bar on the left: section labels.
- Bold (`600`) marks only the owner's name in author lists and award or honor names. Never bold and italic together.
- Uppercase is only for section labels.

## Color

- No color accent. Text is near-black `#111827` (light) or `#e5e7eb` (dark), set once as `--accent` and used for section labels,
  their bars, venues, and timeline dots.
- Links keep the text color and are marked with a soft underline.
- Metadata (dates, authors) is muted with `opacity: 0.7`, not a second color.
- No filled boxes, pills, or badges.

## Awards

- Name, rank, competition, date. No prize amounts anywhere on the site or CV.

## Sections (home)

Order: intro and photo, News, Publications, Awards, Education. Everything else (teaching, skills, experience) lives on the CV.

- Section label: bold uppercase sans with a short vertical bar on the left, clearly larger than the body.
- News: date column, then one sentence. Four items show; the rest sit behind "Show more". Link the project page from award news.
- Publications: venue in the date column (`ICLR 2027`, acronym plus year), serif title, author line below with the owner's name in
  bold. No numbers, no thumbnails, no status words ("accepted"). Domestic papers sit under a "Domestic Conferences" subhead with
  English titles.
- Awards and Education: the timeline (thin grey line, small dark dots), newest first.

## Links

- Text links only, never buttons. In-text links keep the text color with a soft underline.
- Paper titles are never links. Links go in the venue column, under the venue, as small grey lowercase text, each in brackets
  (`[paper] [code] [project]`), and only for pages that exist. They never add a line to the entry.

## Checks before merging a design change

- Light and dark mode, 320px width, and desktop.
- `npx prettier --check`, `npm run lint:style-contract`, and a local `jekyll build`.
