<p align="center"><img src="assets/banner.svg" alt="E-commerce Product Data Cleanup, Barcode Matching & Image Audit" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets"> <img src="https://img.shields.io/badge/2026-13807A?style=for-the-badge" alt="2026"> <img src="https://img.shields.io/badge/Demo%20data-6E7781?style=for-the-badge" alt="Demo data"></p>

# E-commerce Product Data Cleanup, Barcode Matching & Image Audit

**Google Sheets | 2026 | Freelance, for an online store launch**

Getting a perfume catalog ready for a new online store: from the shop system's raw export to a website upload sheet, with barcode checks, fragrance notes, alternatives and an image audit.

> [!NOTE]
> This is a demo rebuilt with **made-up data**. It shows how the real system was designed and built; no client or employer data is included.

### Real project vs this demo

| | Real project | This demo |
|---|---|---|
| Products in the business | 3K+ | 24 perfumes from 5 fictional brands |
| Products in the System sheet | 1,280 | 24 |
| Product rows in the 3 website sheets | 1,614 | 24 |
| Store products checked for hero and box images | 1,629 | 24 |
| Products with image problems found | 1,077 | 17 |
| Image problems fixed so far | 998 | 6 |
| Products correct from the start | 552 | 7 |
| Fragrance notes in the approved list | 936 | 18 |
| Sources in the barcode vote | 4 | 4 |

<sub>Real figures are counts only, from the client's sheets and my CV. No prices, products or names are shared.</sub>


### Project details

| | |
|---|---|
| **Role** | Led the product data work for the new online store: cleaning, matching, verifying and the image audit. The website itself was built by another team |
| **Client** | A perfume retail business launching its e-commerce website |
| **Timeline** | About a month of work spread over separate sessions (external research, data cleaning and matching, and images), closed in November 2026 (the date is when the last task was done), followed by the live store image audit |
| **Inputs combined** | The shop system export, three website sheets, the client reference sheets and the live store admin |
| **Rules** | A written rules book with 11 sections (files, names, brands, barcodes and sizes, prices, descriptions, colours, matching and statistics), written before the work started and followed for every product |
| **Verification** | Most products in the shop system were written differently from the website sheets, with wrong prices and quantities. About 145 products had no direct match and went through external search, and about 45 barcode conflicts were settled by the 4-source vote and then checked on trusted barcode sites. Names, notes, gender and season were confirmed on Fragrantica and other trusted fragrance sources |
| **Image audit** | Every product checked for a hero image (1254 x 1254) and a box image (544 x 544), once in the store admin and once on the live site as a customer |

## Contents

[Problem](#the-problem-it-solved) · [Before and after](#before-and-after) · [How it works](#how-it-works) · [Walkthrough](#walkthrough-every-tab-in-order) · [How I built it](#how-i-built-it) · [Key formulas](#key-formulas) · [Try it](#try-the-sample)

## The problem it solved

- The shop system's export was messy: names in mixed case, prices typed as text, duplicated item codes.
- Product data had to be matched across three website sheets and the System sheet, and barcodes did not always agree.
- Notes, gender and season had to follow one approved list, and many products had missing or broken images.

## Before and after

| Before | After |
|---|---|
| Raw export with text prices and duplicates. | One System sheet with every correction marked and kept. |
| Website sheets filled in different ways. | Notes, gender and season picked from coloured dropdowns fed by one list. |
| Barcodes that disagree between sources. | A 3-of-4 vote confirms the barcode or sends it to an external search. |
| Missing and broken images. | Every image tracked until it is live, with totals that update by themselves. |

## How it works

```mermaid
flowchart LR
    A["1 Shop system export"] --> B["2 System"]
    N["3 Notes list"] --> W["4-6 Website sheets"]
    B --> W
    W --> V["7 Barcode voting"]
    W --> L["8 Alternatives"]
    V --> U["9 Website upload"]
    L --> U
    U --> I["10 Image audit"]
    I --> S["11 Image stats"]
    classDef hub fill:#0B2545,color:#fff,stroke:#13807A
    class B,U,S hub
```

| Tab | What it holds |
|---|---|
| 1_Shop_System_Export | The raw export from the shop system |
| 2_System | The master product list with corrections marked in yellow |
| 3_Notes_List | The approved fragrance notes that feed every notes dropdown |
| 4_Website1, 5_Website2, 6_Website3 | Product data prepared for the website, matched against the System sheet |
| 7_Barcode_Voting | Each barcode from four sources and the agreed value |
| 8_Alternatives | Original products (OG) linked to their alternatives (DUPE) |
| 9_Website_Upload | The final sheet in the layout the website import needs |
| 10_Image_Audit | Hero and box image status per product |
| 11_Image_Stats | Totals: OK, fixed, and what is left by type |

## Walkthrough: every tab in order

The same order the work is done in. All data is made up.

**1. Shop system export**

The raw export from the shop's point-of-sale system: names in mixed case, prices typed as text ("EGP 1,400"), and a duplicated item code.

<img src="assets/walkthrough/01-shop-system-export.png" alt="1. Shop system export" width="100%">

**2. System sheet**

The master product list. Yellow cells are corrections (GSN, name, brand) with the corrected value kept beside the original. Checkboxes show which website sheet each product was matched in.

<img src="assets/walkthrough/02-system.png" alt="2. System sheet" width="100%">

**3. Notes list**

The approved list of fragrance notes and their family. Every notes dropdown in the website sheets reads from this list, so spelling stays the same everywhere.

<img src="assets/walkthrough/03-notes-list.png" alt="3. Notes list" width="100%">

**4. Website sheet 1**

Product data prepared for the website: description, top, middle and base notes, gender and season as coloured dropdown chips.

<img src="assets/walkthrough/04-website1.png" alt="4. Website sheet 1" width="100%">

**Gender dropdown**

One colour per value: Male, Female, Unisex.

<img src="assets/walkthrough/04b-website1-gender-dropdown.png" alt="Gender dropdown" width="100%">

**Notes dropdown (multi-select)**

Several notes can be picked per product, all from the Notes list.

<img src="assets/walkthrough/04c-website1-notes-dropdown.png" alt="Notes dropdown (multi-select)" width="100%">

**5. Website sheet 2**

The second batch, same layout, so all three sheets can be matched against the System sheet.

<img src="assets/walkthrough/05-website2.png" alt="5. Website sheet 2" width="100%">

**6. Website sheet 3**

The third batch. Yellow cells mark values that were corrected after checking.

<img src="assets/walkthrough/06-website3.png" alt="6. Website sheet 3" width="100%">

**7. Barcode voting**

Each product's barcode from four sources. If three of four agree, it is confirmed; otherwise it goes to an external search.

<img src="assets/walkthrough/07-barcode-voting.png" alt="7. Barcode voting" width="100%">

**8. Alternatives**

Original products (OG) linked to their alternatives (DUPE), with the shared notes that make them an alternative.

<img src="assets/walkthrough/08-alternatives.png" alt="8. Alternatives" width="100%">

**9. Website upload sheet**

The final sheet in the exact layout the website import needs: SKU, GSN, hero image name, size, price, brand, quantity, gender, notes, season, OG or DUPE, and alternatives.

<img src="assets/walkthrough/09-website-upload.png" alt="9. Website upload sheet" width="100%">

**10. Image audit**

Hero and box image status per product, checked in the store admin and again on the live site. Done is ticked when the fix is live.

<img src="assets/walkthrough/10-image-audit.png" alt="10. Image audit" width="100%">

**Image status dropdown**

OK, Missing, Broken Link, Wrong Size, each in its own colour.

<img src="assets/walkthrough/10b-image-audit-dropdown.png" alt="Image status dropdown" width="100%">

**11. Image statistics**

Totals that update by themselves: products, OK from the start, fixed, OK now, still with a problem, and what is left split by hero only, box only, or both.

<img src="assets/walkthrough/11-image-stats.png" alt="11. Image statistics" width="100%">

## How I built it

| Step | What I did | Tools |
|:---:|---|---|
| **1** | Pulled the raw export from the shop system and kept it untouched as the starting point | Shop system export, Google Sheets |
| **2** | Built the System sheet: cleaned names, brands and prices, marked every correction in yellow and kept the original beside it | TRIM, PROPER, SUBSTITUTE, VALUE |
| **3** | Flagged duplicates for a person to decide, and said where each one is duplicated (System sheet or website sheets) | COUNTIF, COUNTIFS |
| **4** | Made one approved notes list and fed every notes dropdown from it, so spelling is the same everywhere | Data validation (multi-select chips) |
| **5** | Filled the website sheets with description, notes, gender and season, then matched each product with the System sheet | Checkboxes, coloured dropdowns |
| **6** | Settled barcodes with a 3-of-4 vote across sources; the rest went to an external search | COUNTIF, barcode lookup sites |
| **7** | Completed notes, season and gender from trusted fragrance sources and checked them against the description | Google Sheets AI function, Fragrantica and other trusted sources |
| **8** | Linked original products to their alternatives by shared notes | Google Sheets |
| **9** | Built the website upload sheet in the exact layout the import needs | Google Sheets |
| **10** | Checked every hero and box image in the store admin and again on the live site as a customer, and tracked each one until it was fixed | Store admin dashboard, Chrome, COUNTIFS |

## Outcome

- One clean System sheet, with every change visible and the original kept.
- A website upload sheet ready to import, with notes, gender and season from one approved list.
- Barcode conflicts settled by a clear rule, and image problems counted until they were fixed.

## Key formulas

```
Agreed barcode     =IF(COUNTIF(B2:E2,B2)>=3,B2,IF(COUNTIF(B2:E2,C2)>=3,C2,""))
Vote result        =IF(F2<>"","Confirmed by vote","External search needed")
OK from the start  =COUNTIFS(Image_Audit!C2:C500,"OK",Image_Audit!D2:D500,"OK")
Fixed              =COUNTIF(Image_Audit!E2:E500,TRUE)
Left: hero only    =COUNTIFS(Image_Audit!C2:C500,"<>OK",Image_Audit!D2:D500,"OK",Image_Audit!E2:E500,FALSE)
```

## Tools used

`Google Sheets` · `Data validation (coloured and multi-select dropdowns)` · `Checkboxes` · `Text formulas` · `Google Sheets AI function` · `COUNTIF / COUNTIFS` · `Fragrantica and trusted fragrance sources` · `Barcode lookup sites` · `Store admin dashboard`

## Try the sample

Download [`sample/product_catalog_sample.xlsx`](sample/product_catalog_sample.xlsx): 11 tabs in the order the work is done, 24 made-up perfumes from five fictional brands.

## Skill this project added

Data quality at scale: cleaning messy data, settling conflicts between sources with a clear rule, and auditing a live store.

---

<p align="center"><b>Elhousain Salah Moustafa</b> · Operations &amp; Data Analytics · <a href="https://www.linkedin.com/in/elhousain-salah-moustafa">LinkedIn</a> · <a href="https://github.com/elhousainsalah">All projects</a></p>
