# Product Catalog Cleanup for E-commerce

**Google Sheets | 2026 | Freelance, for an e-commerce website launch**

> This repository is a demo rebuilt with made-up sample data. It shows the design and logic of the real project; no client or employer data is included.

## The problem
A new online store needed a clean product list, but the source data was typed by different people: mixed upper and lower case, extra spaces, sizes written five ways, prices mixed with text, and the same product entered twice.

## What the cleanup does
- Standardizes **product names and brands** (trim spaces, one case style) without renaming the product itself.
- Puts every **size** in one format, for example `100 ml`.
- Turns **prices** into clean numbers.
- Builds a consistent **SKU** from the brand code, row number and size.
- Builds an **image file name** for each product, ready for the website.
- Flags **duplicates** instead of deleting them, so a person can decide.
- Keeps the **rules** in their own tab so anyone can follow the same standard.

## Sheet structure
| Tab | Purpose |
|---|---|
| Raw_Data | Data as it came in |
| Clean_Catalog | Cleaned, website-ready catalog |
| Brand_Codes | Brand code list used in SKUs |
| Rules | The standard for each field |

## Key formulas
```
Name        =PROPER(TRIM(Raw_Data!B2))
Size        =VALUE(SUBSTITUTE(SUBSTITUTE(UPPER(Raw_Data!D2),"ML","")," ",""))&" ml"
Price       =VALUE(TRIM(SUBSTITUTE(SUBSTITUTE(UPPER(Raw_Data!E2),"EGP",""),",","")))
SKU         =VLOOKUP(B2,Brand_Codes!$A:$B,2,FALSE)&"-"&TEXT(Raw_Data!A2,"0000")&"-"&SUBSTITUTE(C2," ml","")
Image name  =LOWER(SUBSTITUTE(B2&"-"&A2&"-"&C2," ","-"))&".jpg"
Duplicate   =IF(COUNTIFS($A$2:$A$100,A2,$B$2:$B$100,B2,$C$2:$C$100,C2)>1,"Duplicate","Unique")
```
In the live project, **Google Sheets AI functions** helped standardize free-text fields at scale, and every result was checked against the rules before use.

## Sample file
[`sample/product_catalog_sample.xlsx`](sample/product_catalog_sample.xlsx): 31 raw product rows with typical data problems, cleaned into a website-ready catalog.

## Skill this project added
Data cleaning and standardization at scale: turning messy, inconsistent data into a clean catalog with clear rules and AI-assisted checks.
