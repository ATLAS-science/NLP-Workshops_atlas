# Language Technology Workshops: Authors Atlases

**Open the list: https://atlas-science.github.io/NLP-Workshops_atlas/**

Maps of the people of 169 workshops on computers and human language: translation, dialogue, questions and answers,
grammar, medicine and more. These workshops travel: one year they meet with ACL, another year with EMNLP, NAACL, EACL,
COLING or another conference. Each workshop has its own organizers, so each has a map of its own.

- Every circle is a person who wrote a paper, gave a talk or was an organizer at the workshop.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.

The list of the workshops is in [WORKSHOPS.md](WORKSHOPS.md). Workshops that were held only together with ACL are in
[ACL_atlas](https://github.com/ATLAS-science/ACL_atlas), only with EMNLP in [EMNLP_atlas](https://github.com/ATLAS-science/EMNLP_atlas), and those shared with NeurIPS, ICLR or ICML in
[ML-Workshops_atlas](https://github.com/ATLAS-science/ML-Workshops_atlas).

## What is inside

The editions held together with ACL and EMNLP (1993-2026), two held with AAAI (2021, 2026), those held with IJCAI (2001-2024), and those of SIGDIAL,
IWSLT and SLPAT held with INTERSPEECH (2004-2019): papers, invited talks and organizers.
The invited talks are those with a printed abstract; for the editions held with EMNLP since 2018 also those named on the first pages of the book.

## Where the data come from

- [ACL Anthology](https://aclanthology.org/), the open library of the Association for Computational Linguistics
  ([its data](https://github.com/acl-org/acl-anthology), read 2026-12-23 and 2027-01-01).
- [ISCA Archive](https://www.isca-archive.org/), the library of the International Speech Communication Association: SLPAT 2016 (read 2027-01-01).
- [dblp](https://dblp.org/), the computer science bibliography (dumps of 2026-12-22 and 2026-12-28, licence CC0). It gives every author an id of
  their own, so two people with the same name stay two circles.

## What is missing

- The editions held with other conferences than ACL, EMNLP, AAAI, IJCAI and INTERSPEECH.
- The organizers of some old editions (the page of the workshop says which years).
- Some names fit no single person in dblp and are written as printed.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page of the workshop, or open an
[issue](https://github.com/ATLAS-science/NLP-Workshops_atlas/issues).

## Files

| File | What it is |
|---|---|
| `docs/<workshop>/` | the page of one workshop |
| `<workshop>/data/` | its data: papers, talks, organizers, dates, places |
| `data/sources/` | the tables: the workshops and what was given there |
| `tools/import_workshops.py` | writes the data of the workshops from the tables |
| `tools/build_workshops.sh` | checks and builds all workshops |

To rebuild: `pip install -r requirements.txt`, then `sh tools/build_workshops.sh`.
