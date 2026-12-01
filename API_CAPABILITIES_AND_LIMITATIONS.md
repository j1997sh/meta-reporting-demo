# Data collection reference — META Reporting 7.3

These are *candidate* Meta API resources, **not assertions that all metrics work on every connection**. Authenticate a real eligible portfolio to verify permission, field name, retention period, valid metric/period/breakdown combination and freshness.

| Feature | Potential Meta source | Collection status |
|---|---|---|
| Facebook Page posts and attached imagery | Graph API Page posts, `full_picture`, `permalink_url`, `message`, creation time | Enrichment worker deployed; access test pending |
| Instagram media and Reels thumbnail | Instagram media edge with `media_url`, `thumbnail_url`, `media_product_type`, `permalink` | Enrichment worker deployed; access test pending |
| Page comments | Authorised post comments edge | Samples collected without names when permissions allow; actual test pending |
| Instagram comments | Media comments edge | To verify and add for eligible account |
| Facebook follower location | Relevant Page Insights country/city aggregate metrics | Candidate API fields attempted; availability may be deprecated/restricted |
| Instagram follower location | `follower_demographics` breakdown, where supported | Candidate call deployed; eligibility and suppression apply |
| Video and Reels insights | Per-media Insights | Candidate per-media views; retention/watch metrics vary; many remain pending |
| Ads campaign and creative discovery | Marketing API Ad Account/Campaign/Ad Set/Ad endpoints | Partial asset and creative collection worker deployed |
| Paid placement and country | Marketing Insights with permitted `breakdowns` | Candidate calls deployed, valid combinations required |
| Device, age, gender and regional paid breakdowns | Marketing Insights breakdowns | Fictional UI; collection still needs field-by-field testing |
| Publishing calendar | Post timestamps | Functional from stored content |
| Metric Explorer | META Reporting metric catalogue | 37 metrics registered; each has explicit availability and provenance |

## Definitions that should not be collapsed

- **Paid reach** and **organic reach** are scope-specific estimates of people; summing across campaigns or accounts can double count.
- **Views** and **engaged video views** are source-defined; don't compare different definitions as if they were interchangeable.
- **Follower geography** describes available aggregate audience locations, not constituency residency or individual addresses.
- **Comment topics** describe available posts' commenters, not the beliefs of an entire population.
- **Ad click types** differ. CPC must name the denominator (e.g., link clicks vs all clicks).
- **Unavailable** is not **zero**.

Meta official documentation: Graph API Page Insights, Insights API overview and Instagram Insights reference; Marketing API Insights / breakdowns. Recheck these on the active Meta API version before approving production metric definitions.
