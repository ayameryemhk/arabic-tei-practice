# TEI P5 Encoding Guidelines for Classical Arabic Grammar Texts

## 1. Overview & Scope
This document outlines the TEI P5 encoding choices for digital editions of classical Arabic grammatical treatises (e.g., *Awḍaḥ al-Masālik*).

## 2. Terminology Normalization (`xml:id`)
* All grammatical terms (`<term>`) MUST map to a defined category in the taxonomy (`#term_kalam`, `#term_ism`, `#term_fil`, `#term_harf`).
* Attribute usage: `<term ana="#term_ism">الاسم</term>`

## 3. Structural & Poetic Quotes (*Shawahid*)
* Evidentiary verses (*Shawahid*) embedded within prose MUST be wrapped in `<cit><quote><lg>`:
  * `<lg type="bayt">`: Complete verse.
  * `<l type="sadr">`: First hemistich.
  * `<l type="ajuz">`: Second hemistich.

## 4. Entity Linking & Authorities
* **Persons:** Wrap scholars in `<persName corresp="#pers_id">`. All IDs resolved in `<listPerson>` in `<back>`.
* **Places:** Wrap schools/regions in `<placeName corresp="#place_id">`. All IDs resolved in `<listPlace>`.
