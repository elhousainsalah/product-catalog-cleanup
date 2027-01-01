# E-commerce Product Data & Image Audit

**Google Sheets | 2026 | Freelance, for an online store launch**

> This repository is a demo rebuilt with made-up sample data. It shows the design and logic of the real project; no client or employer data is included.

## The problem
A new online store needed a clean, complete product list. The data came from several files typed by different people: mixed case, extra spaces, sizes written five ways, prices mixed with text, the same product entered twice, and barcodes that did not agree between files. Many products on the store also had missing or broken images.

## What the work covers
**1. Cleaning and standardizing the data**
- Standardizes **product names and brands** (trim spaces, one case style) without renaming the product itself.
- Puts every **size** in one format, for example `100 ml`, and turns **prices** into clean numbers.
- Builds a consistent **SKU** and an **image file name** for each product.
- Flags **duplicates** instead of deleting them, so a person can decide.

**2. Matching products across sources**
- Compares the same product in **four source files**. A barcode that appears in at least three of the four is accepted; anything else goes to external search on trusted sources.
- Product details (notes, season, gender) are completed from trusted fragrance sources and checked against the product description.

**3. Image audit**
- Every product needs two images, in order: a **hero image** and a **box image**, each at the store's required size.
- Each product is checked in the store admin and again on the live site as a customer would see it, and marked **OK, Missing, Broken Link or Wrong Size**.
- A stats tab shows the totals: OK from the start, fixed, still open, and what is left split by hero only, box only or both.

## Sheet structure
| Tab | Purpose |
|---|---|
| Clean_Catalog | Cleaned, website-ready catalog |
| Raw_Data | Data as it came in |
| Brand_Codes | Brand code list used in SKUs |
| Rules | The standard for each field |
| Barcode_Voting | Barcode from four sources and the agreed value |
| Image_Audit | Hero and box image status per product |
| Image_Stats | Image audit totals |

## Key formulas
```
Name            =PROPER(TRIM(Raw_Data!B2))
Size            =VALUE(SUBSTITUTE(SUBSTITUTE(UPPER(Raw_Data!D2),"ML","")," ",""))&" ml"
Price           =VALUE(TRIM(SUBSTITUTE(SUBSTITUTE(UPPER(Raw_Data!E2),"EGP",""),",","")))
SKU             =VLOOKUP(B2,Brand_Codes!$A:$B,2,FALSE)&"-"&TEXT(Raw_Data!A2,"0000")&"-"&SUBSTITUTE(C2," ml","")
Duplicate       =IF(COUNTIFS($A$2:$A$100,A2,$B$2:$B$100,B2,$C$2:$C$100,C2)>1,"Duplicate","Unique")
Agreed barcode  =IF(COUNTIF(B2:E2,B2)>=3,B2,IF(COUNTIF(B2:E2,C2)>=3,C2,""))
Hero-only open  =COUNTIFS(Image_Audit!C2:C500,"<>OK",Image_Audit!D2:D500,"OK",Image_Audit!E2:E500,"<>Yes",Image_Audit!A2:A500,"<>")
```
In the live project, **Google Sheets AI functions** helped standardize free-text fields at scale, and every result was checked against the rules before use.

## Sample file
[`sample/product_catalog_sample.xlsx`](sample/product_catalog_sample.xlsx): 31 raw product rows, 20 products matched across four sources, and an image audit of 40 products.

## Skill this project added
Data quality at scale: cleaning messy data, settling conflicts between sources with a clear voting rule, and auditing a live store's images with measurable results.
