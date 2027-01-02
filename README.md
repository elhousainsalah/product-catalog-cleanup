<p align="center"><img src="assets/banner.svg" alt="E-commerce Product Data Cleanup, Barcode Matching & Image Audit" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets"> <img src="https://img.shields.io/badge/2026-13807A?style=for-the-badge" alt="2026"> <img src="https://img.shields.io/badge/Demo%20data-6E7781?style=for-the-badge" alt="Demo data"></p>

# E-commerce Product Data Cleanup, Barcode Matching & Image Audit

**Google Sheets | 2026 | Freelance, for an online store launch**

Getting a perfume catalog ready for a new online store: from the shop system's raw export to a website upload sheet, with barcode checks, fragrance notes, alternatives and an image audit.

> [!NOTE]
> This is a demo rebuilt with **made-up data**. It shows how the real system was designed and built; no client or employer data is included.

> [!TIP]
> **Live dashboards:** [Sample dashboard](https://elhousainsalah.github.io/p/catalog/) · [Try it yourself](https://elhousainsalah.github.io/p/catalog/try.html) · [Google Sheet](https://docs.google.com/spreadsheets/d/1hPullekIy-rob_9IJnGbzEzIyocTk6cbzMvBIsUz-ro/edit?usp=sharing) · [Make your own copy](https://docs.google.com/spreadsheets/d/1hPullekIy-rob_9IJnGbzEzIyocTk6cbzMvBIsUz-ro/copy)

### Real project vs this demo

| | Real project | This demo |
|---|---|---|
| Products in the business | 3K+ | 50 perfumes from 10 fictional brands |
| Products in the System sheet | 1,280 | 50 |
| Product rows in the 3 website sheets | 1,614 | 50 (17, 17 and 16) |
| Store products checked for hero and box images | 1,629 | 50 |
| Products with image problems found | 1,077 | 37 |
| Image problems fixed so far | 998 | 18 |
| Products correct from the start | 552 | 13 |
| Fragrance notes in the approved list | 936 | 30 |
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

[Problem](#the-problem) · [Questions](#questions-this-project-answers) · [Answers](#how-each-question-is-answered) · [How it works](#how-it-works) · [Walkthrough](#walkthrough-every-tab-in-order) · [How I built it](#how-i-built-it) · [All formulas](#all-formulas) · [Try it](#try-it-yourself) · [Data](#data) · [Limits](#limits) · [What I learned](#what-i-learned)

## The problem

A perfume retailer launching its online store had 3K+ products written differently across the shop system and three website sheets, with wrong prices, quantities and conflicting barcodes, and 1,629 store products whose images had never been checked. Nothing could go live until every product was matched, verified and complete.

## Questions this project answers

1. Which shop system product is the same as which website product?
2. Which barcode (GSN) is right when the sources disagree?
3. Are names, notes, gender and season correct and written the same way everywhere?
4. Which products are originals, and which are alternatives (dupes) of them?
5. Does every live product have a correct hero and box image, and how much is left to fix?

## How each question is answered

### 1. Which shop system product is the same as which website product?

One System sheet holds every product with corrected GSN, name and brand beside the original values, and a checkbox for each website sheet it was matched in. Duplicates are flagged, not deleted.

- **Real project:** 1,280 System rows against 1,614 website rows, with about 145 products that had no direct match and went through external search.
- **This demo:** 50 products against 17, 17 and 16 website rows, and 1 duplicate in the shop export.
- **Where in the sheet:** `1_Shop_System_Export` · `2_System`

### 2. Which barcode (GSN) is right when the sources disagree?

Each product's barcode is taken from 4 sources. If 3 of 4 agree it is confirmed; if not, it goes to an external search and is checked on trusted barcode sites.

- **Real project:** about 45 barcode conflicts settled this way.
- **This demo:** 30 products, 19 confirmed by vote and 11 sent to external search.
- **Where in the sheet:** `7_Barcode_Voting`

### 3. Are names, notes, gender and season correct and written the same way everywhere?

Notes are picked from one approved list with multi-select dropdowns, and gender and season are coloured dropdowns. Every value was confirmed on Fragrantica and other trusted fragrance sources.

- **Real project:** 936 approved notes.
- **This demo:** 30 notes in 11 families.
- **Where in the sheet:** `3_Notes_List` · `4_Website1` to `6_Website3`

### 4. Which products are originals, and which are alternatives (dupes) of them?

Each original (OG) is linked to its alternative (DUPE) with the shared notes that explain the match, and the pair flows into the upload sheet.

- **This demo:** 10 OG and DUPE pairs.
- **Where in the sheet:** `8_Alternatives` · `9_Website_Upload`

### 5. Does every live product have a correct hero and box image, and how much is left to fix?

Every product is checked for a hero image (1254 x 1254) and a box image (544 x 544), once in the store admin and once on the live site as a customer. The statistics update by themselves.

- **Real project:** 1,629 products checked, 552 correct from the start, 1,077 with problems and 998 fixed.
- **This demo:** 50 checked, 13 OK from the start, 37 with problems, 18 fixed and 19 left (5 hero only, 4 box only, 10 both).
- **Where in the sheet:** `10_Image_Audit` · `11_Image_Stats`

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

## All formulas

Every formula in the sheet, in tab order. The same list is in the sheet's `12_Formulas` tab.

| # | Tab | Column | Header | Formula | What it does |
|:---:|---|:---:|---|---|---|
| 1 | 2_System | K | Matched Website1 | `=COUNTIF('4_Website1'!$A:$A,$A2)>0` | Ticks when the SKU is found in website sheet 1. |
| 2 | 2_System | L | Matched Website2 | `=COUNTIF('5_Website2'!$A:$A,$A2)>0` | Ticks when the SKU is found in website sheet 2. |
| 3 | 2_System | M | Matched Website3 | `=COUNTIF('6_Website3'!$A:$A,$A2)>0` | Ticks when the SKU is found in website sheet 3. |
| 4 | 4_Website1, 5_Website2, 6_Website3 | N | Matched with System | `=COUNTIF('2_System'!$A:$A,$A2)>0` | Ticks when the SKU is found in the System sheet. |
| 5 | 7_Barcode_Voting | F | Agreed GSN (3 of 4) | `=IF(COUNTIF(B2:E2,B2)>=3,B2,IF(COUNTIF(B2:E2,C2)>=3,C2,""))` | Returns the barcode that at least 3 of the 4 sources agree on. |
| 6 | 7_Barcode_Voting | G | Result | `=IF(F2<>"","Confirmed by vote","External search needed")` | Confirmed by vote, or External search needed when no 3 agree. |
| 7 | 9_Website_Upload | B | GSN | `=IF(VLOOKUP($A2,'2_System'!$A:$J,8,FALSE)<>"",VLOOKUP($A2,'2_System'!$A:$J,8,FALSE),VLOOKUP($A2,'2_System'!$A:$J,2,FALSE))` | Corrected GSN from the System sheet if there is one, otherwise the original. |
| 8 | 9_Website_Upload | C | Name | `=IF(VLOOKUP($A2,'2_System'!$A:$J,9,FALSE)<>"",VLOOKUP($A2,'2_System'!$A:$J,9,FALSE),VLOOKUP($A2,'2_System'!$A:$J,3,FALSE))` | Corrected name from the System sheet if there is one, otherwise the original. |
| 9 | 9_Website_Upload | E | Size | `=VLOOKUP($A2,'2_System'!$A:$J,5,FALSE)` | Brings the size from the System sheet. |
| 10 | 9_Website_Upload | F | Price | `=VLOOKUP($A2,'2_System'!$A:$J,7,FALSE)` | Brings the selling price from the System sheet. |
| 11 | 9_Website_Upload | G | Brand | `=IF(VLOOKUP($A2,'2_System'!$A:$J,10,FALSE)<>"",VLOOKUP($A2,'2_System'!$A:$J,10,FALSE),VLOOKUP($A2,'2_System'!$A:$J,4,FALSE))` | Corrected brand from the System sheet if there is one, otherwise the original. |
| 12 | 10_Image_Audit | B | Product | `=VLOOKUP($A2,'2_System'!$A:$C,3,FALSE)` | Brings the product name from the System sheet. |
| 13 | 11_Image_Stats | B | Count | `=COUNTA('10_Image_Audit'!A2:A500)` | Total products in the audit. |
| 14 | 11_Image_Stats | B | Count | `=COUNTIFS('10_Image_Audit'!C2:C500,"OK",'10_Image_Audit'!D2:D500,"OK")` | Products with hero and box both OK from the start. |
| 15 | 11_Image_Stats | B | Count | `=B2-B3` | Products that had a problem. |
| 16 | 11_Image_Stats | B | Count | `=COUNTIF('10_Image_Audit'!E2:E500,TRUE)` | Problems fixed (Done ticked). |
| 17 | 11_Image_Stats | B | Count | `=B3+B5` | OK from the start + fixed. |
| 18 | 11_Image_Stats | B | Count | `=B4-B5` | Still with a problem. |
| 19 | 11_Image_Stats | B | Count | `=COUNTIFS('10_Image_Audit'!C2:C500,"<>OK",'10_Image_Audit'!D2:D500,"OK",'10_Image_Audit'!E2:E500,FALSE)` | Remaining: hero only. |
| 20 | 11_Image_Stats | B | Count | `=COUNTIFS('10_Image_Audit'!C2:C500,"OK",'10_Image_Audit'!D2:D500,"<>OK",'10_Image_Audit'!E2:E500,FALSE)` | Remaining: box only. |
| 21 | 11_Image_Stats | B | Count | `=COUNTIFS('10_Image_Audit'!C2:C500,"<>OK",'10_Image_Audit'!D2:D500,"<>OK",'10_Image_Audit'!E2:E500,FALSE)` | Remaining: hero and box. |

## Tools used

`Google Sheets` · `Data validation (coloured and multi-select dropdowns)` · `Checkboxes` · `Text formulas` · `Google Sheets AI function` · `COUNTIF / COUNTIFS` · `Fragrantica and trusted fragrance sources` · `Barcode lookup sites` · `Store admin dashboard`

## Try it yourself

| | Link |
|---|---|
| Sample dashboard, with filters | [Open](https://elhousainsalah.github.io/p/catalog/) |
| Try it yourself: change the rules or edit the data and everything recalculates | [Open](https://elhousainsalah.github.io/p/catalog/try.html) |
| The Google Sheet, view only | [Open](https://docs.google.com/spreadsheets/d/1hPullekIy-rob_9IJnGbzEzIyocTk6cbzMvBIsUz-ro/edit?usp=sharing) |
| Your own editable copy of the sheet | [Make a copy](https://docs.google.com/spreadsheets/d/1hPullekIy-rob_9IJnGbzEzIyocTk6cbzMvBIsUz-ro/copy) |
| The sample as an Excel file | [Download](https://github.com/elhousainsalah/product-catalog-cleanup/raw/main/sample/product_catalog_sample.xlsx) |

## Data

All data in this project is **made up for the demo**. No client or employer data is included.

| Tab | What it holds |
|---|---|
| `1_Shop_System_Export / 2_System` | 50 products as exported from the shop system, then cleaned |
| `3_Notes_List` | 30 fragrance notes used in the product data |
| `4_Website1 / 5_Website2 / 6_Website3` | 50 products found on three outside websites |
| `7_Barcode_Voting` | 30 products with a barcode chosen by vote across the sources |
| `8_Alternatives` | 10 alternative products |
| `9_Website_Upload` | 50 products ready for the website upload |
| `10_Image_Audit / 11_Image_Stats` | 50 products with an image check and its totals |

## Limits

- When the outside websites disagree on a barcode or a name, a person makes the final call.
- The image audit records whether each image link exists and opens. Judging that a picture shows the right product is still done by eye.
- The upload sheet follows one website layout. Another platform needs its columns mapped again.

## Keywords

`product data cleaning` · `catalog management` · `e-commerce data` · `data matching` · `barcode GSN verification` · `data quality` · `product information management` · `image audit` · `Google Sheets` · `Excel`

## What I learned

Data quality at scale: cleaning messy data, settling conflicts between sources with a clear rule, and auditing a live store.

---

<p align="center"><b>Elhousain Salah Moustafa</b> · Operations &amp; Data Analytics · <a href="https://www.linkedin.com/in/elhousain-salah-moustafa">LinkedIn</a> · <a href="https://github.com/elhousainsalah">All projects</a></p>
