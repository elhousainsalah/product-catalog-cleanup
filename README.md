<p align="center"><img src="assets/banner.svg" alt="E-commerce Product Data Cleanup, Barcode Matching & Image Audit" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets"> <img src="https://img.shields.io/badge/2026-13807A?style=for-the-badge" alt="2026"> <img src="https://img.shields.io/badge/Demo%20data-6E7781?style=for-the-badge" alt="Demo data"></p>

# E-commerce Product Data Cleanup, Barcode Matching & Image Audit

**Google Sheets | 2026 | Freelance, for an online store launch**

Getting a product catalog ready for a new online store: cleaning the data, settling barcode conflicts between source files, and checking that every product has the right images.

> [!NOTE]
> This is a demo rebuilt with **made-up data**. It shows how the real system was designed and built; no client or employer data is included.

## Contents

[Problem](#the-problem-it-solved) · [Before and after](#before-and-after) · [How it works](#how-it-works) · [Preview](#preview) · [How I built it](#how-i-built-it) · [Key formulas](#key-formulas) · [Try it](#try-the-sample)

## The problem it solved

- Product data came from several files typed by different people: mixed case, extra spaces, sizes written many ways, prices mixed with text.
- The same product could appear twice, and barcodes did not agree between files.
- Many products on the store had missing or broken images.

## Before and after

| Before | After |
|---|---|
| Names, sizes and prices typed many different ways. | One standard for every field, ready to upload. |
| Duplicates and barcodes that disagree between files. | Barcode conflicts settled by a 3-of-4 rule. |
| Missing and broken product images. | Image problems counted and tracked until fixed. |

## How it works

```mermaid
flowchart LR
    S0["Raw_Data"] --> H["Clean_Catalog + Barcode_Voting + Image_Audit"]
    S1["Brand_Codes + Rules"] --> H["Clean_Catalog + Barcode_Voting + Image_Audit"]
    S2["4 source files"] --> H["Clean_Catalog + Barcode_Voting + Image_Audit"]
    S3["Store admin + live site"] --> H["Clean_Catalog + Barcode_Voting + Image_Audit"]
    H --> Z["Image_Stats"]
    classDef hub fill:#0B2545,color:#fff,stroke:#13807A
    class H,Z hub
```

| Tab / File | What it holds |
|---|---|
| Clean_Catalog | The cleaned, website-ready catalog |
| Raw_Data | The data as it came in |
| Brand_Codes | Brand codes used to build SKUs |
| Rules | The standard for every field |
| Barcode_Voting | Each product's barcode from four sources and the agreed value |
| Image_Audit | Hero and box image status per product |
| Image_Stats | Totals: OK, fixed, and what is left by type |

## Preview

**Clean catalog: names, sizes, prices, SKUs, image names and duplicate check**

<img src="assets/clean-catalog.png" alt="Clean catalog: names, sizes, prices, SKUs, image names and duplicate check" width="100%">

**Barcode voting across four sources**

<img src="assets/barcode-voting.png" alt="Barcode voting across four sources" width="100%">

**Image audit totals**

<img src="assets/image-stats.png" alt="Image audit totals" width="100%">

## How I built it

| Step | What I did | Tools |
|:---:|---|---|
| **1** | Wrote one standard for each field (name, brand, size, price, SKU, image name) in a Rules tab | Google Sheets |
| **2** | Cleaned names and brands without renaming the product itself | TRIM, PROPER, SUBSTITUTE |
| **3** | Put every size in one format and turned prices into numbers | SUBSTITUTE, VALUE |
| **4** | Built a consistent SKU and image file name for each product | VLOOKUP, TEXT, LOWER |
| **5** | Flagged duplicates for a person to decide instead of deleting them | COUNTIFS |
| **6** | Compared each barcode across four source files: 3 of 4 agreeing is accepted, the rest go to external search | COUNTIF, barcode lookup sites |
| **7** | Completed notes, season and gender from trusted fragrance sources and checked them against the description | Fragrantica and other trusted sources, Google Sheets AI functions |
| **8** | Checked every product's hero and box image in the store admin and again on the live site as a customer | Store admin dashboard, Chrome |
| **9** | Tracked each image as OK, Missing, Broken Link or Wrong Size and counted what was fixed and what is left | Dropdowns, COUNTIFS |

## Outcome

- A clean catalog ready to upload, with one standard for every field.
- Barcode conflicts settled by a clear rule, not by guessing.
- Image problems measured and tracked until they are fixed.

## Key formulas

```
Name            =PROPER(TRIM(Raw_Data!B2))
Size            =VALUE(SUBSTITUTE(SUBSTITUTE(UPPER(Raw_Data!D2),"ML","")," ",""))&" ml"
Duplicate       =IF(COUNTIFS($A$2:$A$100,A2,$B$2:$B$100,B2,$C$2:$C$100,C2)>1,"Duplicate","Unique")
Agreed barcode  =IF(COUNTIF(B2:E2,B2)>=3,B2,IF(COUNTIF(B2:E2,C2)>=3,C2,""))
```

## Tools used

`Google Sheets` · `Google Sheets AI functions` · `Text formulas` · `COUNTIF / COUNTIFS` · `Data validation` · `Fragrantica and trusted fragrance sources` · `Barcode lookup sites` · `Store admin dashboard`

## Try the sample

Download [`sample/product_catalog_sample.xlsx`](sample/product_catalog_sample.xlsx): 31 raw product rows, 20 products matched across four sources, and an image audit of 40 products.

## Skill this project added

Data quality at scale: cleaning messy data, settling conflicts between sources with a clear rule, and auditing a live store.

---

<p align="center"><b>Elhousain Salah Moustafa</b> · Operations &amp; Data Analytics · <a href="https://www.linkedin.com/in/elhousain-salah-moustafa">LinkedIn</a> · <a href="https://github.com/elhousainsalah">All projects</a></p>
