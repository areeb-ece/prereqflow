# PrereqFlow

Course prerequisite flowcharts in the browser: every course is a card and every prerequisite is a link.

**Live:** [areeb-ece.github.io/prereqflow](https://areeb-ece.github.io/prereqflow/)

## Table of Contents

- [About](#about)
- [Screenshots](#screenshots)
- [Features](#features)
- [Technologies](#technologies)
- [Setup](#setup)
- [Usage](#usage)
- [Project Status](#project-status)
- [Credits](#credits)
- [Author](#author)
- [License](#license)

## About

PrereqFlow maps a program's course structure and the prerequisite tree behind every course, so you can see what a course needs and what it unlocks. All **16 Ontario Tech University engineering program maps (2026-2027)** are built in (158 courses and 266 prerequisite links), and you can bring your own courses too. I made it to make my course planning easier: courses in my program often depend on several others, and planning is much simpler when I can see those trees.

University program maps list courses by semester but hide the dependency structure. You can't see at a glance that a fourth-year course sits at the end of a five-course chain that starts in first year. PrereqFlow draws that structure.

## Screenshots

![The Mechatronics Engineering program map, with the prerequisite tree of METE 4280U Robotics & Automation traced on hover](docs/images/screenshot.webp)

## Features

- All 16 Ontario Tech engineering program maps (2026-2027) built in, or your own courses as typed lines or a JSON / CSV file
- Prerequisite trees
  - Hover a course to trace what it needs and what it unlocks
  - Shift-click to highlight its whole prerequisite tree
- Plan mode
  - Mark completed courses and see what's available next
  - Set goal courses and see the courses still needed to reach them
- Two layouts
  - **Semesters:** the program map's semester columns
  - **Free flow:** columns built from the prerequisite graph
- Engineering electives chosen from each program's list
- Grades from [GPA Tools](https://areeb-ece.github.io/GPATools/) shown on the cards and in the plan panel
- Export the chart as PNG (up to 6x) or SVG, and course data as JSON, CSV or text

It is a static site with no build step, no framework and no server. Other things it helps with:

- check whether a missed or failed course delays later semesters
- compare programs and specializations that share courses
- export a clean, high-resolution flowchart for planning or presentation

### Privacy

The session (courses, layout mode, filter and highlights) is saved in `localStorage` in your browser only, and so is the plan (completed and goal courses, under its own key so starting over never clears it) and the display settings (shared with the other sites on areeb-ece.github.io). Grades from GPA Tools are read from the same browser storage and never changed. Nothing is uploaded anywhere.

## Technologies

- JavaScript (browser, plus Node for tests and scripts), HTML, CSS
- Python 3, only as a simple static server
- No runtime dependencies (`package.json`, version 2.0.0)
- Optional, installed with `--no-save`:
  - Playwright 1.56.1, for the browser tests
  - [pdfjs-dist](https://mozilla.github.io/pdf.js/) 4.10.38, for `scripts/apply-program-maps.js`. The app loads the same version from a CDN only if `PDF_IMPORT` is enabled, and it is `false` in `js/app.js`
- Node.js 22 (the version CI uses; `package.json` has no `engines` field)
- Shared design system from `/design/` (areeb-ece.github.io), with an offline fallback at `css/fallback.css`
- Fonts: mononoki and Libre Franklin

### How it's put together

```text
index.html                    page shell: toolbar, chart stage, dialogs
css/fallback.css              offline copy of the shared design system (generated, npm run sync:design)
css/style.css                 the page's layout, the chart's colour roles and figure sizes, motion
js/theme.js                   offline fallback: remembered light/dark sheet and motion
js/chrome.js                  the phone menu sheet and focus kept inside dialogs (no app state)
js/parser.js        PF        course text / PDF table → course records
js/layout.js        PFLayout  course records → card positions + routed links
js/plan.js          PFPlan    completed + goal courses → availability and goal path
js/electives.js     PFElectives  elective slots + electives lists → choices on the sheet
js/image.js         PFImage   drawing ops → high-res PNG canvas or SVG
js/app.js                     state, import, rendering, zoom, highlights, plan, export
data/*.json                   built-in Ontario Tech data (PrereqFlow export format)
data/*.js                     the same data wrapped for <script> loading (generated)
assets/fonts/                 mononoki and Libre Franklin (SIL Open Font License)
scripts/sync-design.js        copies the shared design system into css/fallback.css
scripts/build-data.js         regenerates data/*.js from data/*.json
scripts/apply-program-maps.js per-program semesters and elective slots from the map PDFs
scripts/apply-electives.js    the electives lists from sources/engineering-electives-*.json
sources/                      the official program-map PDFs and the electives list
tests/                        node:test suites for the parser, layout, planner and electives, and a
                              browser check that drives every feature (browser-check.js)
```

#### Parsing (`js/parser.js`)

Requirement text is split into prerequisite, corequisite and ignored segments (restrictions, exclusions, recommendations). Each segment is parsed with a small boolean grammar in which `or` binds tighter than `,` / `and`, and the result is converted to **CNF**: a list of groups that are all required, where each group is a set of alternatives. Program-map PDFs are rebuilt from pdf.js text items by clustering lines into table cells and matching each cell to its semester row label. When the same course appears in several programs, the records are merged. Each program keeps its own semester for the course (Thermodynamics and Heat Transfer is Year 2 Sem 1 in Automotive but Year 3 Sem 1 in Mechatronics), and when one map lists only a subset of alternatives, the fuller either/or group wins.

#### Semesters per program

A course's `semester` is where it sits with all programs shown: the earliest of its programs. `semesters` (when present) maps each program to its own semester, and a program view, the planner's "years one through three" rule and the course panel all use that program's value. JSON exports carry `semesters`; CSV exports carry a `Program semesters` column (`Program = 3-1; …`); both import back. Editing a course's semester inside a program view changes only that program.

#### Electives (`js/electives.js`)

The data's `electives` holds `slots` (program → the semesters of its elective boxes) and `courses` (each elective's requirements, the `programs` that list it, the ones where it needs special `permission`, and the term it's `offered` in, per program where the list differs). Choosing one adds the program to the course's `programs`, sets its semester there to the slot's, and records the program in `electiveIn`; other programs that take the same course keep their own semester. Removing it undoes exactly that, and a course no program lists any more leaves the sheet. In the semester layout, open slots are passed to the layout as link-free placeholder cards, kept at the foot of their column above Capstone, whose links run along the bus.

#### Layout (`js/layout.js`)

Both views use a Sugiyama-style layered graph drawing:

1. **Columns.** In semester view, the column is the semester. In free flow, **longest-path layering** puts each course one column right of its latest prerequisite. Courses that unlock more than they require are then **pulled right**, next to their earliest dependent, which shortens links without ever moving a course left of a prerequisite. Cycles in user data (for example mutual corequisites) are broken by DFS back-edge removal and drawn as dashed backward links.
2. **Lanes.** A link that spans several columns passes through thin lane slots in the columns between its ends. Lanes are **bundled per source course**, so a course with many dependents sends a single trunk across the sheet that branches where needed, and links run through the gaps between cards instead of behind them.
3. **Ordering.** Barycentre sweeps alternate left-to-right and right-to-left, and adjacent swaps refine the order. The ordering with the fewest crossings is kept.
4. **Vertical placement.** Each column is placed by weighted **isotonic regression** (pool-adjacent-violators). Cards move as close as possible to the mean height of their linked neighbours while keeping their order and minimum spacing. A pull towards a tight, centred stack stops the sheet from drifting taller than needed.
5. **Routing.** Link ends are spread along card edges in the order of the other end, and links are drawn as horizontal-tangent cubic curves through their lanes.

Capstone's years 1-3 links are **bus links**: they count for free-flow columns (so Capstone stays right of everything it needs) but take no part in lanes, ordering, crossings or placement. They're routed last as right angles with rounded corners: a riser in the gutter right of each source column, one bus below the lowest card, and a rise into the target from the gutter on its left.

The tests check the free-flow guarantee (prerequisites strictly left) against all 16 programs, the combined view, and data containing corequisites and cycles.

#### Look

The default sheets, night (dark) and paper (light), use warm neutrals instead of pure black and white, one periwinkle/apricot pair for tracing needs/unlocks, and six pastel hues for tree highlights. The interface is set in Libre Franklin, like the portfolio; course codes, the chart's cards, the wordmark and exported images use mononoki.

Everything else comes from the shared design system of [areeb-ece.github.io](https://areeb-ece.github.io/), OTU Calendar and Satisfactory Tools, kept in the portfolio repo under `public/design/` and served at `/design/`: the themes and the type, spacing, control, motion and layer scales (`tokens.css`), the `sd-` components the page's buttons, fields, segmented controls, tabs, tables and dialogs use, the settings panel and the night sky (`ui.css`, `ui.js`), the script that applies saved settings before the page paints (`theme.js`) and the text face (`fonts.css`). Changing them there restyles every site. `css/style.css` uses only those tokens; what it adds is the chart's own colour roles (needs, unlocks, goal, links), mixed from each theme's colours so every theme gets them, and the chart cards' figure sizes, which match the image export.

The page loads `css/fallback.css` first, a copy of the night and paper themes, the scales and the components, so the live `/design/` files override it whenever they load. Offline, from disk or against an older `/design/`, the copy keeps the page whole and a light/dark button replaces the settings panel. `npm run sync:design` refreshes the copy from `../areeb-ece.github.io/public/design`; `npm run check:design` says when it has drifted. Image export reads the current theme, or the night or paper sheet.

#### Ambient motion

Each card runs a Web Animations float (a sum of whole-number harmonics of one 11 s cycle, sampled into keyframes) pinned to the document clock, so the browser's compositor moves the cards without layout work. A light timer reads the same clock and shifts only the end points of each link, which keeps links attached to their cards; the lanes between columns stay put. To keep it cheap, only cards in or near the visible area float, and when zoomed far out (where the float is about a pixel on screen) link ends stop following.

#### Zoom

The chart is scaled with a single CSS transform. Wheel input sets a target zoom, and each animation frame closes part of the gap, so a burst of wheel notches becomes one smooth glide anchored at the pointer. Moves such as "fit", "zoom to chain" and search results tween the zoom (in log space) and the camera centre together.

#### Rendering and export

The chart is HTML cards over one SVG link layer, scaled with a single CSS transform for zoom. Column headers sit outside the scaled layer and are repositioned on every scroll and zoom, so they stay readable at any zoom level. Image export builds a flat list of drawing operations from a layout (re-running the layout for subsets) and renders it either to a `<canvas>` at the chosen scale or to SVG.

## Setup

### Prerequisites

- Python 3 (to serve the site), or any static server
- A modern browser
- Node.js 22 for the tests and scripts (the version CI uses)

### Run it

```bash
git clone https://github.com/areeb-ece/prereqflow.git
cd prereqflow
python3 -m http.server 8080      # or: npm run serve
# open http://localhost:8080
```

There is no build step. You can also open `index.html` directly from disk. Everything works that way except embedding the font into SVG exports, because browsers block `fetch()` on `file://` (the SVG then falls back to the viewer's monospace font).

The live site is at [areeb-ece.github.io/prereqflow](https://areeb-ece.github.io/prereqflow/).

### Input data

The built-in data is `data/ontario-tech-engineering-2026-2027.json` (format `prereqflow`, version 1). To use your own courses, type lines into **Line input** (see [Line input format](#line-input-format)) or load a `.json`, `.csv` or `.txt` file exported from PrereqFlow. PDFs aren't imported.

### Tests and development

```bash
npm test               # parser, layout, planner + electives tests (node:test, no dependencies)
npm run build:data     # regenerate data/*.js after editing data/*.json
npm run check:data     # verify data/*.js matches data/*.json (run in CI)
npm run sync:design    # copy the shared design system into css/fallback.css
npm run check:design   # say whether css/fallback.css still matches it
npm run test:browser   # drive every feature in Chromium at desktop and phone width
```

The browser check needs Playwright:

```bash
npm i --no-save playwright@1.56.1
npx playwright install chromium
```

It serves the page at `/prereqflow/` and, by default, no `/design/`, so it tests the offline fallback; `DESIGN_DIR=../areeb-ece.github.io/public/design npm run test:browser` tests it with the shared design system, and `BROWSER=firefox` runs it in Firefox. Screenshots go to `test-results/screenshots/`.

### Rebuilding the data

To set every program's own semesters from the official program maps, put the 16 PDFs in one folder and run:

```bash
npm i --no-save pdfjs-dist@4.10.38
node scripts/apply-program-maps.js path/to/maps --dry-run   # see what would change
node scripts/apply-program-maps.js path/to/maps
npm run build:data
```

It changes only the per-program semesters and the elective slots (each map's Engineering Elective boxes), and lists every change plus anything that doesn't line up between the maps and the data. The courses that can fill the slots come from the faculty's electives list:

```bash
node scripts/apply-electives.js sources/engineering-electives-2026-2027.json
npm run build:data
```

Its program names (no year, "(AI Specialization)") must each match one built-in program, or nothing is written.

To rebuild the built-in programs from scratch (new courses or requirements): set `PDF_IMPORT = true` in `js/app.js` (the PDF reader is kept but switched off), load the new program-map PDFs in the app, export JSON, replace `data/ontario-tech-engineering-2026-2027.json` and run `npm run build:data`. Then add back the credit-hour notes on ENGR 3360U and ENGR 4760U if the maps still leave them out, and switch `PDF_IMPORT` off again.

## Usage

### Start screen

Each visit opens on a start screen. If a previous session is saved in the browser, **Resume last session** comes first, and it's the button that has focus, so pressing Enter picks up where you left off. Below it are two ways in:

- **Ontario Tech Engineering**: load the 16 built-in program maps. You can start with all of them or pick a single program.
- **Your own courses**: open **Line input**, or load a `.json` / `.csv` / `.txt` (for example one you exported from PrereqFlow earlier).

Every Ontario Tech engineering program map is built in, so PDFs aren't imported. For other course lists, paste the text into Line input; its **Line format** section lists the syntax below.

### Line input format

One course per line:

```text
1-1
MATH 1010U Calculus I
PHY 1010U Physics I
1-2
MATH 1020U Calculus II (MATH 1010U)
PHY 1020U Physics II (PHY 1010U; Coreq: MATH 1020U)
2-2
MECE 2430U Dynamics (MECE 2230U, MATH 2860U or MATH 2050U)
```

| Text | Meaning |
| --- | --- |
| `A, B` / `A and B` | both required |
| `A or B` / `A/B` | either one is enough (drawn dashed) |
| `Coreq: C` | corequisite, drawn like a prerequisite |
| `Credit restrictions: …`, `Exclusions: …` | kept as a note, not drawn |
| `2-1`, `Year 2 Semester 1`, `S3` | sets the semester for the lines below it |
| no semester given | a first guess from the course level (2000-level → 2-1), flagged in the import summary; move it with Edit |

You can paste many lines at once, including text that wraps across lines when copied out of a PDF. Each course ends up on its own row and is checked as you type.

### Layouts

- **Semesters**: columns are the semesters listed in the program map (Year 1 Sem 1 … Year 4 Sem 2).
- **Free flow**: semesters are ignored, and the columns come from the prerequisite graph. **Every prerequisite is always placed left of the courses that need it.** This shows how deep each chain really is, independent of when the program schedules the course.

### Reading the chart

| Action | Result |
| --- | --- |
| hover a course | trace its prerequisite chain (needs) and what it unlocks |
| click | pin it and open the detail panel |
| **shift + click** | highlight that course's prerequisite **tree** |
| double-click | edit the course |
| `/` | search by code or name |
| `p` | switch between Explore and Plan |

**Controls**, at the right end of the bar under the toolbar (in the ☰ menu on a phone), lists every gesture, key and colour in one place.

Three requirements aren't plain course lists, and are shown on the card as a small tag:

- **Capstone Systems Design I** (`Y1–3`) needs every program course in years 1-3. Every year 1-3 course shown (all of them in the all-programs view) links to it. So that those links don't tangle with the rest, they leave each card into the gap on its right, drop to a bus that runs under the whole sheet, and rise into Capstone, which sits at the bottom of its column.
- **Engineering Economics** (`54 cr`) needs at least 54 credit hours and **Ethics, Law and Professionalism** (`84 cr`) at least 84. These have no links, since no fixed set of courses makes up the credits; every course counts as 3 credit hours. (Computer Networks' "54 credit hours" note is read the same way.)

### Engineering electives

Each program map leaves boxes for engineering electives, and the built-in data keeps them where the map puts them (for example two in Year 4 Sem 1 and one in Year 4 Sem 2 for Mechatronics; none for the railway specializations or IoT). With one program shown in the **Semesters** layout, each box still to fill is a dashed **Engineering elective** card in its semester. Click one, or **Electives** in the strip, to choose:

- Only that program's electives list is offered (from the faculty's 2026-2027 electives list, in `sources/`), and only courses offered in the slot's term: Sem 1 of a year is fall, Sem 2 winter. A course the program already requires isn't offered again.
- An elective that needs special permission in the program says so, and so does one whose prerequisites the program doesn't take before that semester (chosen electives count, and so do completed courses). Both can still be chosen.
- A semester with one slot swaps its elective; with more, untick one to choose another.
- A chosen elective joins the sheet in the slot's semester, tagged **elective**, with its prerequisite links. From then on it works like any other course: hover, highlights, **Mark completed**, **Set a goal** and the path to it, image export and the JSON / CSV exports, which carry the choice (`electiveIn`) and the electives lists. Its details have **Change** and **Remove elective** (with Undo).

Liberal studies and science electives aren't chosen here. Mechanical Engineering's Aerospace Specialization has an elective box, but the electives list names no course for it, so its slot says none are listed.

### Plan mode

**Explore / Plan**, next to the name in the toolbar, switches between analysing the program maps and planning. Turning plan mode off only hides the plan; nothing is cleared. In plan mode, **Click a course to** sets what a click on the chart does:

- **Mark completed** (the default): click a course to mark it completed, and again to unmark it. Courses you can take now get a blue ring and an **available** tag; locked courses fade back. A course is available when every prerequisite group has a completed course (one is enough for either/or), each corequisite is completed or available, the credit threshold is met (completed courses × 3) and, for Capstone, every year 1-3 course is done.
- **Set a goal**: click a course to make it a goal (◎). The courses still needed for all goals are marked **step 1, step 2, …** and their links light up. Step 1 is what you can take now; each later step only needs earlier ones (corequisites can share a step). For an either/or requirement a completed option counts; otherwise an option in the program shown comes first (in the all-programs view, the one sharing the most programs with the course that needs it), then one the path already takes, then the one with the fewest courses left. The plan panel lists every either/or pick it made. A course with a credit threshold moves back until enough courses come before it.
- **Show details**: click to open a course's details, which also have **Mark completed** and **Set as goal** buttons.

The **plan panel** lists your goals, the path to them step by step, and every course available now. Completions count everywhere: a course marked in Mechanical is also completed in Electrical and the all-programs view. For Capstone, the program shown decides which year 1-3 courses count; in the all-programs view it's the program with the fewest left. The plan is saved in the browser, separately from the sheet, so it survives reloads, the **Start screen** and program switches, and a JSON export carries it too.

### GPA Tools

PrereqFlow shows the grades you track in [GPA Tools](https://areeb-ece.github.io/GPATools/), which is served from the same address and so shares the browser's `localStorage`. It only reads them (`otu.grades.v1`) and never writes GPA Tools' data.

- **Cards**: a course with a grade shows its letter after the code. A final grade is solid, a failed (F) one is tinted red, and one still in progress has a dashed outline and a trailing "…" (for example `B+…`, "B+ so far"). The **Grades** button in the toolbar hides or shows them; the choice is saved (`prereqflow.grades`). PNG and SVG exports show the badges only while they are shown.
- **Plan panel**: shows your cGPA with a link to GPA Tools. It also lists courses passed there (D or better, final) that aren't marked completed, with a **Mark done** button, and completed courses that have a final F there, with an **Unmark** button. Both can be undone.
- With no grades stored, the plan panel shows a one-line link to GPA Tools and nothing else changes.
- Grades update when you change them in another tab.

In the other direction, GPA Tools reads PrereqFlow's saved chart and plan (`prereqflow.session.v2`, `prereqflow.plan.v1`) to list the courses you have left. Both tools share `js/suite.js`.

### Zoom and navigation

- **scroll**: zoom in and out around the pointer, with eased motion
- **drag**: pan (a sideways trackpad swipe or **shift + scroll** also pans)
- **pinch** (trackpad or touch screen): zoom
- **shift + drag**: draw a box and zoom into that part of the chart
- `+` / `-` / `0` (fit) / `1` (100%), or the zoom control at the bottom right
- **Zoom to chain** (detail panel) and **Zoom to trees** (highlight bar) frame just the courses involved

### Motion

The sheet is never still:

- Every course card floats on a slow wave that ripples across the sheet, plus a small wobble of its own. Links stay attached to the cards as they move.
- A faint light and a field of stars drift slowly behind the sheet.
- Traced and highlighted links carry small particles that flow towards the course they unlock.
- Cards fade in when a sheet loads and glide to their new places when you switch layouts or programs.

**Animations** in the settings menu turns all of this off (it applies to every site; opened offline, a **Motion** button in the zoom control does it instead). If your system asks for reduced motion, the sheet holds still: no float or particles, and zooming jumps instead of gliding.

### Themes and settings

The gear icon at the top right opens the settings shared by [areeb-ece.github.io](https://areeb-ece.github.io/), PrereqFlow and [OTU Calendar](https://areeb-ece.github.io/otucalendar/): a theme (Night, Paper, Void, Console, Amber and more, or follow the system), an accent colour, corner style, motion, and the night sky behind the sheet (number of stars, size, brightness, blur, colour, drift speed and direction, glow). Choices are saved in your browser and apply on all three sites.

### Tree highlights

You can highlight any number of trees, each in its own muted colour. Use the detail panel to choose **prereqs**, **unlocks** or **both**, or shift-click a card for its prerequisite tree. The highlight bar lists the active trees and lets you dim everything else, zoom to the trees, or clear them. Highlights are saved with the session.

### Export

**Export → Image** draws a high-resolution flowchart:

- **Courses**: everything shown, only the highlighted trees, the pinned course's chain, the **goal path** (goals, the courses still needed and the completed courses leading in), or exactly the visible area. Trees, chains and the goal path get a fresh compact layout of their own.
- **Show the plan**: draws the sheet as plan mode does: completed courses in green, available ones ringed, goals and path courses with their step numbers, the path's links lit, and credit/Capstone progress on locked courses. A band under the chart lists the goal path step by step, the title line counts the completed and available courses among those in the image, and the legend explains the marks. It's on by default in plan mode and works with every course choice, PNG or SVG.
- **Resolution**: 2×, 3×, 4× or 6× PNG. The scale steps down automatically if it would exceed the browser's canvas limits. **SVG** gives a vector copy with the font embedded.
- **Current theme**, **dark** or **light / print** sheet, with an optional title block and legend.
- Every image carries a credit (`made by areeb · areeb-ece.github.io/prereqflow`), shown as a badge in the title block and in the footer.

**Export → JSON / CSV / Text lines** saves the course data. All three import back into PrereqFlow. A JSON export also carries your plan (completed and goal courses), which is added to the current plan on import, so it's how you move a plan to another browser.

## Project Status

**Complete**, and still updated when something should be added or changed.

Next up:

- Reading course codes and course structures that don't follow Ontario Tech's format.
- Built-in program maps for more programs and universities. Larger, more popular
  universities come first, along with whether a program has a set prerequisite structure
  at all, or a flexible curriculum where students pick their own courses instead of
  following a set schedule (such as U of T's ECE flexible curriculum).
- Support for credit-based prerequisites.

## Credits

- Typefaces: [mononoki](https://github.com/madmalik/mononoki) by Matthias Tellen, SIL Open Font License 1.1 (`assets/fonts/OFL-mononoki.txt`), and [Libre Franklin](https://github.com/googlefonts/Libre-Franklin) by the Libre Franklin Project Authors, SIL Open Font License 1.1 (`assets/fonts/OFL-LibreFranklin.txt`).
- PDF reading (switched off; used to build the data): [pdf.js](https://mozilla.github.io/pdf.js/), loaded from a CDN only if `PDF_IMPORT` is enabled.
- Course data: Ontario Tech University program maps, 2026-2027. Always check the official academic calendar before you plan.

## Author

Made by areeb ([areeb-ece.github.io](https://areeb-ece.github.io), [GitHub](https://github.com/areeb-ece)).

## License

MIT. See [LICENSE](LICENSE).
