# AI Cyber News public dataset

A public-source dataset of AI and cyber security intelligence, and a static dashboard over it. Public sources only. Not an official product of any organisation.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The dashboard. Reads `data/items.json`. |
| `data/items.json` | Every item, with a `meta` block describing the fields. |
| `data/items.csv` | The same items as CSV (UTF-8 with BOM, opens in Excel). |
| (dashboard) Download report | Plain-text report for internal analysis: every News item between two dates, numbered, with no analysis. Built in the browser on the Download report tab (for example for the monthly bulletin). Not stored in the repo. |
| `data/models.json`, `data/models.csv` | Frontier AI models by jurisdiction, weights, access, place in the developer's range (`position`, levels defined under `positions`), the developer's CEO (`developers`) and published cyber evidence. |
| `data/agents.json`, `data/agents.csv` | AI agents and assistants: who makes them, which models they run on, what they can act on, access, and published security evidence. `explainer` holds the model-versus-agent notes shown on the page. |
| `data/benchmarks.json`, `data/benchmarks.csv` | Published benchmark and evaluation results, with who measured them and whether they are self-reported. |
| `data/regulation.json`, `data/regulation.csv` | Regulatory landscape for AI, cyber and digital health assurance, with status and change log. |
| `data/wider.json` | Wider AI news: significant AI news that fails the cyber inclusion test. Shown on its own tab; not in items, reports or CSVs. |
| `data/glance.json` | Hand-written content for the At a glance page: the six NCSC/AISI themes, the diagram text, key defences, routes in, anticipated timeline, models and tracker. Not edited by the daily update. |
| `data/defence.json` | AI for defence programmes (UK government and industry), shown on the Defence tab. Not edited by the daily update. |
| `data/sources.json` | The sources monitored, why each is used, and a log of changes to them. |

## Fields

`items.csv` starts with `row_number` and `rows_in_file`, so anyone reading it can check they have read every row.


Columns describing the source: `id`, `published`, `reporting_period`, `collected`, `item_type`, `title`, `publisher`, `url`, `source_relation`, `source_category`, `source_says`, `key_findings`, `evidence_links`, `health_named`.

`source_relation` is **Original source** (published by the organisation that did the work or holds the evidence) or **Third-party report** (reported by someone else; used only where no original was found). `source_category` is one of UK government, AI developer, Independent evaluator, Legal and policy analysis, News and model trackers.

AI-assigned categorisation (not findings): `tag_themes`, `tag_rating` (Red, Amber, Green), `tag_rating_reason`, `related_ids`. Claude sets `tag_rating` and `tag_rating_reason` against the criteria in `data/items.json` under `meta.rating_criteria`; every Red records which criterion it meets. Items the routine leaves unrated default to Amber, never Red. `source_relation` is set by a fixed rule in `tools/rebuild.py`: the organisation's own website (or its model card on a model hub) is Original source; news sites and others are Third-party report.

