# TEI P5 Encoding Guidelines for Classical Arabic Texts

## 1. Overview & Scope

This document describes the basic TEI P5/XML encoding decisions used in the practice projects in this repository.

The repository currently contains examples from two types of classical Arabic texts:

- Classical Arabic poetry, represented through selections from *Mu'allaqat Imru' al-Qays*.
- Classical Arabic linguistic and grammatical prose, represented through a passage from *Awdah al-Masalik ila Alfiyyat Ibn Malik*.

These guidelines document the current encoding practices used in the repository. They may be refined as my understanding of TEI P5 and digital text modeling develops.

## 2. TEI Document Structure

Each encoded text follows the general TEI document structure:

- `<TEI>` serves as the root element.
- `<teiHeader>` contains metadata and information about the source and encoding.
- `<text>` contains the encoded textual content.
- `<body>` contains the main body of the text.

The `xml:lang` attribute is used to identify Arabic text:

```xml
<text xml:lang="ara" dir="rtl">
