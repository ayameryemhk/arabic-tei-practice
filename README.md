# arabic-tei-practice
Basic TEI P5 XML practice repository encoding classical Arabic literary and linguistic texts.
---

## Featured Encodings

### 1. Pre-Islamic Poetry (`data/imru_al_qays.xml`)
An XML digital edition of the opening lines (*mātla'*) of **Mu'allaqat Imru' al-Qays** (*قفا نبك من ذكرى حبيب ومنزل*).

* **Poetic Structure:** Tagged using `<lg type="bayt">` with structural distinction between `<l type="sadr">` (first hemistich) and `<l type="ajuz">` (second hemistich).
* **Geographical Entities:** Explicit entity resolution for desert locations using `<placeName key="...">` (e.g., *Al-Liwa*, *Al-Dakhul*, *Hawmal*).
* **Linguistic Annotations:** Embedded grammatical notes (`<note type="grammatical_commentary">`) and specific verb identification (`<term type="verb">`).

---
