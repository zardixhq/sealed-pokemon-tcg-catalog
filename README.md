---
license: cc-by-4.0
pretty_name: Zardix Sealed Pokémon TCG Catalog
language:
- en
tags:
- pokemon
- pokemon-tcg
- trading-cards
- collectibles
- sealed-products
- catalog
size_categories:
- 1K<n<10K
configs:
- config_name: products
  data_files: products.csv
  default: true
- config_name: sets
  data_files: sets.csv
- config_name: reprints
  data_files: reprints.csv
---

# Zardix Sealed Pokémon TCG Catalog

**A reference list of 1,210 sealed Pokémon Trading Card Game products: what each one is, when it came out, what is inside and what it cost new.** Every product has a stable Zardix ID and a link to its page on [zardix.com](https://zardix.com), where its current price, price history and verified eBay and TCGplayer listings are. Release 2026-12 (December 2026), built 2026-12-14.

- **Products:** 1,210 booster boxes, Elite Trainer Boxes, bundles, tins, collections, packs, blisters and sealed cases from 496 sets, in 4 languages (English 989, Japanese 149, Korean 39, Chinese 33).
- **Coverage:** 942 products have a release date, 923 have their contents and 733 have a launch price (MSRP). 8 are announced but not yet released.
- **Reprints:** 13 reprint and restock events, each with its sources.
- **Updates:** a new release every month. IDs never change and are never reused.

## Files

| File | One row per | Columns |
| --- | --- | --- |
| `products.csv` | sealed product | zardix_id, name, set, set_code, series, language, product_type, variant, release_date, status, packs, cards_per_pack, units_per_case, contents, msrp, msrp_currency, spec_confidence, sources, url |
| `sets.csv` | set | set, set_code, series, language, release_date, products, url |
| `reprints.csv` | reprint or restock event | date, sets, event, status, sources |

### products.csv

| Column | Meaning |
| --- | --- |
| zardix_id | Stable Zardix product ID (ZX00001). Use it to join releases and to refer to a product. |
| name | Product name as Zardix shows it: set, product type and variant. |
| set, set_code, series | The set the product belongs to, its code and its series or era. |
| language | English, Japanese, Korean or Chinese. |
| product_type | Booster Box, Elite Trainer Box, Booster Bundle, Tin, Sealed Case and so on. |
| variant | Which version, for products sold in several (a tin's Pokémon, a collection's featured card). Empty when there is one. |
| release_date | US release date for English products, local release date for the others (YYYY-MM-DD). Empty when unknown. |
| status | `released` or `upcoming` on the build date. |
| packs, cards_per_pack | Booster packs in the product and cards in each pack. |
| units_per_case | For sealed cases: how many boxes, Elite Trainer Boxes or bundles the case holds. |
| contents | Other contents: promo cards, sleeves, dice, coins, figures. |
| msrp, msrp_currency | Launch price set by The Pokémon Company or the local publisher. |
| spec_confidence | `high` when an official or clearly reliable source states the contents and MSRP, `medium` when several retailer listings agree. |
| sources | Up to 3 pages the contents and MSRP were taken from, separated by spaces. |
| url | The product's page on zardix.com, with its current price and listings. |

## What is not in it

No prices, sales or listings. Market prices change by the hour and are on each product's zardix.com page (the `url` column), with price history and verified listings. The Zardix MCP server gives AI assistants the same data: https://zardix.com/agents.

## How it is made

Products and their sets come from the Zardix catalog, which tracks every sealed English, Japanese, Korean and Chinese product that sells on eBay and TCGplayer. Contents and launch prices are researched with web search in The Pokémon Company's announcements, Pokémon Center, retailer listings and the collector press; each product lists the pages they came from. Products whose research found no reliable source are left blank rather than guessed. Release dates are corrected against the publisher's announcements where they disagree. Reprint events come from the research behind https://zardix.com/pokemon-reprints: "official" means The Pokémon Company announced it, "reported" means retailers or the press reported it.

Report a wrong or missing product to admin@zardix.com.

## Citation

Zardix (2026). *Zardix Sealed Pokémon TCG Catalog*, release 2026-12. https://zardix.com

## Licence

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Credit "Zardix (zardix.com)" and link to https://zardix.com.

Pokémon and the Pokémon TCG are trademarks of Nintendo, Creatures, GAME FREAK and The Pokémon Company. Zardix is not affiliated with them. Product names are used to identify the products.
