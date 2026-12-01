# META Reporting 7.3 — Content and Audience Intelligence

Complete static website replacement for the existing `meta-reporting-demo` GitHub Pages repository.

## Installation

1. Extract the ZIP and upload **all files from this folder** to the **root** of `j1997sh/meta-reporting-demo` on the `main` branch, replacing the existing version.
2. Preserve `.nojekyll` alongside `index.html`, `app.js`, `styles.css`, `editorial-theme.css`, `intelligence-v73.css`, `demo-fallback.js`, `jszip.min.js`, and `pptxgen.min.js`.
3. The GitHub Pages publication URL remains `https://j1997sh.github.io/meta-reporting-demo/`.
4. The existing Supabase project's database migrations, seeded fictional data, and enrichment function have already been installed through ChatGPT. Do not rerun SQL in the repository.
5. Use a hard refresh if your browser cached the old CSS/JS.

## New in 7.3

- **Post explorer:** Previous/next carousel of real stored post imagery where a source URL exists. If it does not exist, the mock artwork is explicitly labelled as illustrative. Latest, views, interactions, shares, video, Reels and photo filters. Post details include a link to the original post when provided.
- **Featured report posts:** Feature or remove posts directly from the detail dialogue. The next visual post report section uses those selections (browser storage).
- **Follower geography:** Aggregate city/country distribution, platform selector, ranked locations, and schematic UK city positions. Follower geography is not precise constituency residency or verified location of individual people.
- **Video intelligence:** Video/Reel library with views, interactions and additional watch statistics where collected. Platform meanings differ.
- **Instagram:** Photo/video/Reels grid with dates, captions and recorded metrics.
- **Advertising breakdowns:** Country, region, placement, device and age-band tabs, with spend, impressions, link clicks and cost per link click. Only eligible breakdowns can be combined; do not sum separate breakdown dimensions.
- **Advertising creative gallery:** Thumbnail and copy where authorised source fields exist; illustrative preview for fictional creatives.
- **Community conversations:** Weekly brief, recurring themes, question classification and post-linked comment samples (not a population survey).
- **Publishing calendar:** Ten-week publishing activity calendar with per-day drilldown to the loaded post sample.
- **Metric explorer:** Search the metrics catalogue, see source, availability and aggregation semantics, and export raw recorded observation rows for a metric.
- **Report Studio:** Six new detailed report sections, including a visual post gallery; new PowerPoint table sections for recorded content/geography/video/conversations/paid breakdowns/calendar. Print/PDF includes visual featured post cards. Source and limitations remain explicit.

## Data sources and reality checks

**Demonstration:** All 8 members and their social content are fictional. Fake thumbnails are illustrative artwork, not photographs of real MPs. The demo contains 3,328 sample organic posts, 624 follower-location snapshot rows, 3,500 sample post comments, 6,762 example video insight fields, and 25,296 individual ad breakdown rows (summarised in the web UI). The historical data was simulated, not imported from Meta.

**Live:** No real Meta Business Portfolio is authorised yet; no live data collection is occurring. An Edge Function called `meta-v73-enrich` is deployed and can run **only** after a private Meta connection is configured with its approved credentials in Supabase. The collection attempts Page posts, Instagram media, sample authorised comments (with a limited, rule-based local-service topic categorisation and no stored author names), eligible follower geographic aggregates, optional media insights and Marketing API ad breakdowns / creatives. API calls are isolated, and unsupported fields remain absent. Business Manager access is not a guarantee that every available Meta field can be read.

**Refresh:** The web page checks Supabase every 10 minutes. The V7 asset sync queue checks every 10 minutes. The new richer media/geo/ad enrichment check is scheduled every 20 minutes, but remains dormant without an active private Meta connection. Meta may update underlying metrics more slowly than either poll.

**Scope and privacy:** Database Row Level Security is enabled. Public visitors can only read rows explicitly labelled fictional. Private assets are governed by assigned portfolio member/HQ permissions. Real commenter names are not stored by the enrichment function. Content and comments in a public platform should be used for aggregate reporting, not individual profiling or constituency-wide opinion claims.

## Limits and next operational steps

- To connect a real portfolio, an approved Meta app and authorised business asset access are still required. **Never put page, business or ad tokens in this public repository.** Set up server-side credential storage and verify all permissions on one real asset first.
- Instagram follower demographics may require minimum account/audience eligibility; Page geographic Insight fields can change between API versions; unsupported data is not replaced with a zero.
- Advertisement results depend on campaign objective, attribution and valid breakdown combinations. Reach is non-additive across accounts.
- Additional browsing/exploration functions have been function-tested in a JavaScript VM. Interactive browser screenshots were blocked by the test environment; please verify the visual deployment on GitHub Pages.
- The old separate Supabase automated PDF/PPTX worker is not the same as the browser Report Studio engine. Scheduled exports will need unification with the 7.3 browser templates.
