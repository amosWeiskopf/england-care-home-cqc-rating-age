# England Care Home CQC Rating Age Dataset (All 152 Local Authorities)

Open Government Licence v3.0 and CC BY 4.0 dataset measuring how old Care Quality Commission (CQC) overall ratings are across every active care home in England.

Published and maintained by [CareKeep.co.uk](https://carekeep.co.uk/) (Tevelis Limited).

## Key Verified Figures (As of 2026-12-16)

1. **14,876** active CQC-registered care homes across all **152** English local authorities (**488,431** registered beds, **1,702** multi-home provider groups), reconciled home by home against live CQC profiles (**14,910** total locations checked).
2. **4,449** active care homes (**29.9%**) hold a latest overall CQC rating published 5 or more years ago, including **1,934** homes rated 7 or more years ago.
3. **3.8 years** national median CQC rating age.
4. **1,185** active care homes (**8.0%**) display an inherited rating from a previous registered owner.
5. **10,440** active care homes matched 1-to-1 with official Food Standards Agency (FSA) food hygiene ratings.

An older CQC rating date does not prove poor care. It records where no full CQC inspection report has been published for years, so families, journalists, and commissioners know when to ask fresher questions.

## Free Embeddable England CQC Inspection-Age and Risk Checker (Zero Cookies)

Check any English postcode, individual care home (`14,876` active homes), local authority (`152` councils), or multi-home care group (`1,702` groups) live at [https://carekeep.co.uk/tools/cqc-rating-age-checker/](https://carekeep.co.uk/tools/cqc-rating-age-checker/).

UK journalists, local charities, and council adult-social-care pages can embed the zero-cookie checker directly with zero tracking scripts, zero login walls, and zero paid rankings:

```html
<iframe src="https://carekeep.co.uk/embed/cqc-rating-age-checker/" title="England Care-Home CQC Inspection Age and Risk Checker (CareKeep.co.uk)" style="width:100%;max-width:700px;height:680px;border:0;" loading="lazy"></iframe>
```

Pre-load any English council or care group directly via query parameters, for example Reading (`?kind=council&slug=reading`) or Barchester (`?kind=provider&slug=barchester-healthcare-homes-limited`):

```html
<iframe src="https://carekeep.co.uk/embed/cqc-rating-age-checker/?kind=council&slug=reading" title="Reading Care-Home CQC Inspection Age and Risk Checker (CareKeep.co.uk)" style="width:100%;max-width:700px;height:680px;border:0;" loading="lazy"></iframe>
```

## Top 10 English Councils by Share of Homes Rated 5+ Years Ago (25+ Active Homes)

| Rank | Local Authority | Region | Active Homes | Beds | Rated 5+ Yrs | Share | Median Age | Live Council Page |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 1 | Wokingham | South East | 45 | 1,362 | 29 | 64.4% | 5.9 yrs | https://carekeep.co.uk/wokingham/ |
| 2 | Reading | South East | 32 | 1,002 | 18 | 56.2% | 5.8 yrs | https://carekeep.co.uk/reading/ |
| 3 | West Berkshire | South East | 44 | 1,201 | 24 | 54.5% | 5.9 yrs | https://carekeep.co.uk/west-berkshire/ |
| 4 | Birmingham | West Midlands | 278 | 7,448 | 141 | 50.7% | 5.6 yrs | https://carekeep.co.uk/birmingham/ |
| 5 | Cambridgeshire | East of England | 138 | 5,609 | 70 | 50.7% | 5.6 yrs | https://carekeep.co.uk/cambridgeshire/ |
| 6 | Telford and Wrekin | West Midlands | 37 | 1,311 | 18 | 48.6% | 5.1 yrs | https://carekeep.co.uk/telford-and-wrekin/ |
| 7 | Solihull | West Midlands | 63 | 2,410 | 30 | 47.6% | 5.0 yrs | https://carekeep.co.uk/solihull/ |
| 8 | Lewisham | London | 49 | 889 | 23 | 46.9% | 5.0 yrs | https://carekeep.co.uk/lewisham/ |
| 9 | Sandwell | West Midlands | 93 | 2,140 | 43 | 46.2% | 5.7 yrs | https://carekeep.co.uk/sandwell/ |
| 10 | Thurrock | East of England | 26 | 676 | 12 | 46.2% | 4.5 yrs | https://carekeep.co.uk/thurrock/ |

## Files Included

1. `england-councils-summary.csv` (all 152 English upper-tier local authorities with active homes, beds, rating breakdown, 5+ year count and share, median rating age, inherited ratings, live council URLs, and zero-cookie embed URLs).
2. `england-councils-summary.json` (machine-readable JSON with national age buckets and provenance metadata).
3. `top-25-oldest-rated-councils.csv` (top 25 local authorities with 25+ active care homes ranked by share of ratings 5+ years old).
4. `CITATION.cff` and `SHA256SUMS.txt`.

## Live Interactive Lookup and Zero-Cookie Embeds

1. Embeddable CQC Inspection-Age and Risk Checker: https://carekeep.co.uk/tools/cqc-rating-age-checker/
2. Live zero-cookie iframe endpoint: https://carekeep.co.uk/embed/cqc-rating-age-checker/
3. National analysis and methodology: https://carekeep.co.uk/state-of-care-home-ratings/
4. All 152 live council directories: https://carekeep.co.uk/councils/
5. Free zero-cookie council rating-age embed widgets: https://carekeep.co.uk/embed/england/
6. Plain-English care home guides for families: https://carekeep.co.uk/guides/

## Attribution and Licence

Contains public sector information from the Care Quality Commission (CQC) and Food Standards Agency (FSA), licensed under the Open Government Licence v3.0. CareKeep is independent, payment-blind (0 paid rankings), and not endorsed by the CQC.

## Permanent Mirrors & Knowledge Graph

1. Zenodo Permanent Academic DOI: https://doi.org/10.5281/zenodo.25325710
2. Kaggle Public Dataset: https://www.kaggle.com/datasets/weiskopf/england-care-home-cqc-rating-age-152-councils
3. HuggingFace Public Dataset: https://huggingface.co/datasets/amoswskpf/england-care-home-cqc-rating-age
4. Wikidata Knowledge Graph Entity: https://www.wikidata.org/wiki/Q142669582
5. Crunchbase Organisation Profile: https://www.crunchbase.com/organization/carekeep
