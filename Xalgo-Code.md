## RATIONALE

When Xalgorithms components are exchanging data with underlying commerce, forms or payment systems, such systems may or may not provide a means of separately coding the fields that transaction parties want. For example: UNSPSC, HS, ISIC and SKU codes. 

The Xalgo Code is a flexible and extensible protocol for use in an "Item Code" field (or similar) to express a concatenated string of codes all in one as follows: ISIC[J6201]UNSPSC[43233500]HS[991999]SKU[...] Such an approach is extensible to any other potential codes the parties may want to include:
UPC (Universal Product Codes)
EAN (International Article Numbers)
GTIN (Global Trade Identification Numbers)

For current prototyping during Xalgorithms Alpha v0.x.x, we use ISIC, UNSPSC, HS and SKU. Following is reference information on each of these:

## INDUSTRY CODE OF SELLER/SUPPLIER

ISIC (Rev.4) has a 4-level tree structure (Section, Division, Group, Class) expressed with one letter and four digits, for example: 
    Section: J - Information and communication
    Division: J62 - Computer programming, consultancy and related activities
    Group: J620 - Computer programming, consultancy and related activities
    Class: J6201 - Computer programming activities

Find ISIC: http://unstats.un.org/unsd/cr/registry/regcs.asp?Cl=27&Lg=1&Co=6201

ISIC Download: http://unstats.un.org/unsd/cr/registry/regdnld.asp?Lg=1

Explanation: http://siccode.com/en/pages/isic

Example, the UNSPSC commodity code for Xalgoritms computer programming activity is:
Class: J6201 Computer programming activities


## COMMODITY CODES

UNSPSC has a 4-level tree structure (Segment, Family, Class and Commodity) expressed with 8 digits, for example:
    Segment 44 000000 Office Equipment and Accessories and Supplies
    Family 44 10 0000 Office machines and their supplies and accessories
    Class 4410 31 00 Printer and facsimile and photocopier supplies
    Commodity 441031 03 Toner

Find UNSPSC: http://www.unspsc.org/search-code

UNSPSC Download: https://www.unspsc.org/codeset-downloads

Explanation: https://www.unspsc.org/Portals/3/Documents/Introduction%20to%20UNSPSC.pdf

Example, the UNSPSC commodity code for Xalgoritms software components is:
43233500 Information exchange software


## HARMONIZED SYSTEM CODE (TRADE AGREEMENTS)

HS a has a 4-level tree structure (Section, Division, Group, Class) expressed with six digits, for example: 
   Chapter 10 (Cereals)
   Heading 1006 (Rice)
   Subheading 100630 (Semi-milled or wholly milled rice, whether or not polished or glazed)

Find HS: http://www.foreign-trade.com/reference/hscode.htm

ISIC Download: https://www.wto.org/english/tratop_e/tariffs_e/database_explanation_e.htm

Explanation: http://www.wcoomd.org/en/topics/nomenclature/overview/what-is-the-harmonized-system.aspx

Example, the UNSPSC commodity code for Xalgoritms computer programming activity is:
991999  Information Retrieval Services


## STOCK KEEPING UNIT (SKU)

Xalgorithms defaults to the INDUSTRY DATA WAREHOUSE (IDW) SKU structure. IDW expresses 43 critical data fields, but we impose a constraint that this must be expressed within varchar(255)  

Explanation: 
http://idea4industry.com/news-events/update-introducing-new-idw-standard-flat-file-specifications
http://idea4industry.com/news-events/update-programming-documentation-available-for-idws-43-critical-fields-comp
On field length, see discussion at https://stackoverflow.com/questions/2089370/size-sku-in-magento