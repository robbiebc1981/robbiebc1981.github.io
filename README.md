# This website has moved

The current website is https://agribio4crops.github.io/. This repository is retained for path-preserving redirects and old Google verification. Do not rebuild or republish the legacy source on main. Original website backup: `pre-agribio4crops-migration`.

# AgriBio4Crops — Tan Boon Chin Lab

Academic website of Assoc. Prof. Dr. Tan Boon Chin, Universiti Malaya.

Website: https://robbiebc1981.github.io/

## Maintenance with Codex

This is a free static GitHub Pages site, deployed from the main branch's `docs/` directory. All site content is generated from `content/site.json` with Python 3 (standard library only). Source assets live in `assets/`.

To update publications, research projects, people or news, change the matching data in `content/site.json`. The `people` object contains postdocs, featured alumni, student statuses, interns and group photographs; `engagement_photos` contains dated events, with optional `additional_photos` for a multi-photo event. Ask Codex to verify bibliographic details and DOI from authoritative sources before adding anything. Do not include private or unapproved information.

Rebuild and check:
```bash
python3 scripts/build.py
python3 scripts/check.py
```

The build generates `docs/` and an offline preview outside the repository. Review a preview before approving changes. Commit updated source and generated docs together only after review. GitHub Pages automatically publishes commits to the configured main/docs source.

Suggested Codex prompts:
- Add my attached publication, verify the DOI, check for duplicates, and update the publication list. Build a private preview before publishing.
- Add the attached research photo with its caption and credit, without changing other content.
- Update the team with the following approved information and create a preview.

For Search Console, use the exact HTTPS URL-prefix property. Google’s public HTML ownership verification file is maintained under `verification/` and copied to the website root by the build. Keep that file in place to preserve Search Console ownership. Sitemap: https://robbiebc1981.github.io/sitemap.xml .

## Content and source verification

- Original portrait and three authentic scientific image montages recovered from https://boonchintan.weebly.com/ and https://boonchintan.weebly.com/research-interest.html. The original tobacco expression image is included on the molecular farming research page; banana stress figures are credited to their source publications. The photograph of Dr Tan from the old academic site is used on Home and About, with social metadata.
- Five authentic engagement photographs were retrieved from https://cebar.um.edu.my/2026-activities (NAIST, durian field visit, molecular farming symposium, UPM banana workshop, FRIM). The event descriptions identify Dr Tan as a participant. The website owner confirmed authorization to reuse the event photographs on 27 December 2026. Three additional photographs were incorporated: two supplied by Dr Tan from the MoU signing ceremony between Universiti Malaya and BioApplications Inc. on 30 November 2026 in Pohang, Korea; and the group photograph from the CEBAR LinkedIn post at https://lnkd.in/p/g--xkVkS describing the BioSpectrum Asia Excellence Awards in Singapore on 4 December 2026. The official awards page https://www.biospectrumasia.com/excellence-awards2026 confirms Dr Tan’s jury role. Homepage features four photographs in a balanced two-column grid: the signing photograph, awards group photograph, NAIST academic engagement and PMF symposium. The delegation group photo is included in Insights. The engagement photographs were not AI-generated. The People page uses two user-approved portrait edits (Yvonne Liew: frame removal; Wong Ru Shen: neutral gray background). Other portraits and group photos are genuine photographs. The three additional engagement records (HAST, Agroz EduFarm, and UM Innovation Economy Summit) use four owner-supplied photographs and dates verified against the CEBAR 2026 activities page.
- People roster: previously published Weebly People page, owner-confirmed student status updates and supplied group photographs. Four historical Master’s candidate records are listed without asserting current enrolment; no private CVs or review controls are published. All People assets are optimized WebP files without original embedded metadata.
- The Site listing returned custom access with owner-only membership, although the user had reported making it public. Unauthenticated web retrieval of the original home, robots and sitemap failed; no platform-wide indexing conclusion is possible from that alone.
- Academic profile/qualifications: https://umexpert.um.edu.my/boonchin.html and https://cebar.um.edu.my/meet-our-team
- Publication metadata: DOI links in the website, including the legacy bibliography at https://boonchintan.weebly.com/publications.html. Some missing DOI fields were supplemented from publisher or institutional records; older citation formatting follows the source. BrMYB2: publisher https://link.springer.com/article/10.1007/s00344-026-12178-z and UM repository https://knova.um.edu.my/research_publications_2026_2030/1658/ ; Portulaca: https://pubmed.ncbi.nlm.nih.gov/40663252/ ; biostimulants: https://www.sciopen.com/article/10.32604/phyton.2025.059930 ; pandan: https://umexpert.um.edu.my/boonchin.html ; expression systems: DOI 10.1007/s12033-020-00242-2.
- Research directions are based on the existing site and verified academic profile; no grant values, awards, metrics, funding promises, member names or partnership claims were invented. The bibliography was reconciled on 27 December 2026 with UMExpert, UM KNOVA, publishers, journal archives and scholarly indexes: 82 records, including 8 publications dated 2026 (18 records added to the previous 64). There are 74 DOI-bearing records and 8 without located DOIs. See content/publication-audit.csv for per-item evidence and DOI metadata checks. A DOI metadata match is not a live redirect test; direct resolution could not be confirmed individually, including the 2026 rice sORF paper, which links to the institutional repository instead. Google Scholar denied automated access, so a BibTeX/CSV export from the profile is required for a final independent reconciliation. One 2024 zerumbone publication is recorded by UM but the complete author order and DOI could not be located. Both BioApplications MoU photographs were supplied by Dr Tan and the BioSpectrum group photograph was retrieved from the linked CEBAR post; the website owner confirmed authorization for public reuse on 27 December 2026. No unrelated photo has been substituted. Patent and copyright notices are not included in the publication tally, because they are not scholarly publications and current legal status was not verified. The People page lists only the PI pending an approved roster. Review the wording, current roles, research priorities, and publication author spellings before publishing.
- Technical checks: scripts/check.py verifies all built page titles, meta descriptions, URLs, link resolution, JSON-LD parsing, sitemap coverage, robots and offline preview anchors. Public accessibility and Search Console verification are performed after deployment.


Additional open-access research figures: Teoh et al. (2024), PeerJ Fig. 3, https://doi.org/10.7717/peerj.17285 (CC BY 4.0); Lau et al. (2022), Discover Food Fig. 3, https://doi.org/10.1007/s44187-022-00009-5 (CC BY 4.0); Tan et al. (2015), Evidence-Based Complementary and Alternative Medicine Fig. 1, https://doi.org/10.1155/2015/451870 (Creative Commons Attribution License). Images reproduced unchanged.
