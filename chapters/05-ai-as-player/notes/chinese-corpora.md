# Chinese-Language Corpora for Model Training

Survey by a Sonnet subagent in one web pass; pages read 2026-12-17. Confidence marks are the agent's and are not re-checked:
**C** = read on the maintainer's page or the paper, **S** = from a third-party page or search result `[verify]`, **U** = `[UNVERIFIED]`.
Sizes are in the units each source gives. What the corpora are for: [doctrine model](doctrine-model.md).

## 1. Findings

- General Chinese web text is openly downloadable at sizes from tens of GB to several TB. The obstacle is terms: several sets are gated, licences are often per-source or non-commercial, and almost none address training use.
- No public Chinese corpus of PLA doctrine exists, and no dataset or paper was found that fine-tuned a model on one.
- Doctrinal material exists as English translations, a few official white papers, institution-only databases, and printed textbooks.
- Published Chinese military-NLP work (CMNEE, MLRIP) uses military news and event data, not doctrine.
- The nearest precedent read is sdLM (arXiv 2601.14862), trained on about 520M tokens of NATO, U.S. and allied doctrine; English-language and not released.

## 2. General Chinese corpora

| Corpus (maintainer) | Size as stated | Content | Access | Licence and training use | Conf. |
|---|---|---|---|---|---|
| CCI3-Data (BAAI) | "about 1000GB"; Hugging Face shows 1.09 TB | Cleaned, deduplicated Chinese web text with quality scores | Gated on Hugging Face; BAAI DataHub needs registration and a survey | Apache-2.0 tag plus a separate CCI 3.0 usage agreement (not read); training use not stated | C |
| CCI3-HQ (BAAI) | "about 500GB"; Hugging Face shows 518 GB | Quality-filtered subset of CCI3 | Gated | No licence field; CCI 3.0 HQ usage agreement | C |
| CCI4.0-M2-Base-v1 (BAAI) | "Total Volume: 3000GB"; Hugging Face shows 5.72 TB | 15% Chinese, 85% English | Gated; also DataHub and ModelScope | Mixed source licences (Apache-2.0, CC-BY-NC-ND-4.0, ODC-BY, CC-BY-4.0); training use not stated | C |
| WuDaoCorpora Text (BAAI) | "over 5TB", of which 200GB is open | Chinese web text | Official page timed out; listed on ScienceDB and OpenDataLab | Conflicting: CC BY-SA 4.0 (ScienceDB), "research use only" (OpenDataLab), CC BY-NC-ND 4.0 (paper) | S |
| MNBVC (LIWU community) | 3.78 TB | News, books, law, forums, Q&A, Wikipedia, government | Open on Hugging Face by subset | MIT tag; training use not stated; card lists 52 models trained on it | C |
| SkyPile-150B (Skywork) | "approximately 150 billion tokens and 620 gigabytes"; 1,764,518 rows | Text from about 233M Chinese web pages | Open | Skywork Community License; card says it "supports commercial use" | C |
| CLUECorpus2020 (CLUE) | 100GB (the application email says "200G"); CLUECorpusSmall over 14G, about 5 billion characters | Cleaned Common Crawl; the small set adds news, community text, Wikipedia, reviews | Full set by email application; small set on Baidu Netdisk | Repository is MIT; page says it can be used for pretraining | C |
| WanJuan 1.0 (OpenDataLab) | Over 2TB in total; text over 1TB and over 500M documents; Chinese-only size not confirmed | English and Chinese web, encyclopedias, books, patents, textbooks, exams | OpenDataLab download (site timed out) | CC BY 4.0, "some subsets may be subject to other agreements" | C; sizes conflict |
| ChineseWebText 2.0 (CASIA-LM) | Card says 3.8 TB; Hugging Face shows 1.77 TB | Chinese web text with quality, domain and toxicity labels | Open | Apache-2.0 tag | C |
| MAP-CC (m-a-p) | "800 billion tokens" | Common Crawl, encyclopedias, papers, books | Open | CC BY-NC-ND 4.0; scholarly research only; the no-derivatives clause is a risk for adaptation | C |
| Chinese FineWeb-Edu V2 (OpenCSG) | 188M entries, "about 420B tokens"; 607 GB | Chinese web text scored for educational value | Open | Apache-2.0 tag plus OpenCSG Community License; commercial use needs permission | C |
| Fineweb-Edu-Chinese V2.1 / V2.2 (OpenCSG) | About 1.5T tokens across score tiers | Chinese | Hugging Face and ModelScope | Card and metadata conflict (community licence against Apache-2.0) | S |
| Ultra-FineWeb, zh subset (OpenBMB) | About 120B tokens | Filtered from the sets above | Open | Apache-2.0, "check the LICENSE of each dataset individually" | C |
| CulturaX, zh (UONLP) | 218,624,604 documents; 227,055,380,882 tokens | Chinese slice of mC4 and OSCAR | Gated | Follows mC4 and OSCAR licences | C |
| Chinese Wikipedia (Wikimedia) | 1.38M rows (20231101.zh); raw dump 3,473,127,205 bytes | Encyclopedia | Open | CC BY-SA 3.0 and GFDL tags | C |
| CC-100 (Chinese); Baidu Baike sets | Not looked up | | | | U |

## 3. Military, defence and doctrinal text

| Source | Size | Content | Access | Terms | Conf. |
|---|---|---|---|---|---|
| CASI "In Their Own Words" (Air University) | Title count not found; seen: *Science of Campaigns* (2006), *Science of Military Strategy* (2013; 2020, machine-translated per the catalogue), *Science of Second Artillery Campaigns*, *PLA Air Force Tactical Logistics*, *PLA Terms and Concepts* | English translations of full PLA textbooks | Free PDFs; the site returned 403 to the agent | Not stated on anything read | S |
| CMSI Translations (U.S. Naval War College) | 94 entries by the agent's count | English translations of Chinese military maritime articles | Per-item pages | None stated | C |
| CSET translations (Georgetown) | 248 translations | English; mostly AI and technology policy, not PLA doctrine | Per-item pages | "©2026 CSET. All Rights Reserved" | C |
| Interpret: China (CSIS) | Not stated | English translations of Chinese primary sources | Website; "noncommercial, educational access" | "© CSIS. All rights reserved" | C |
| PLA Daily 解放军报 (81.cn, mod.gov.cn) | Not published as a corpus | Simplified Chinese newspaper, 1956 to present | PDF editions and archive pages; bulk use means scraping | Site footer bars download or use without authorisation | S |
| 解放军报图文数据库 | About 80,000 pages, 702M characters, about 138GB | Chinese; offline disc or drive product | Institutional purchase | Commercial; terms not seen | S |
| 中国军事百科全书数据库 | Second edition: 19 volumes, about 30,000 entries, 36M characters | Chinese encyclopedia | Institutional subscription | Not seen | S |
| 战略学 (2013), 战役学 (2006) | About 700 pages for the 2006 volume | Chinese textbooks (Academy of Military Science, National Defense University) | Printed books and English translations only; "free PDF" sites looked pirated | Print copyright | S |
| Defence white papers (State Council Information Office) | 2019 edition and earlier; sizes not stated | Chinese and English, official | Free on state sites | Not stated | S |
| CNKI (中国军事科学, 国防 and other journals) | Not stated | Chinese academic articles | Subscription; foreign users lost some resources from 2023-04-01, the journal database not among them | Whether military journals are restricted: not found | S |
| CMNEE | 17,000 documents, 29,223 events, 68.1 MB | Chinese military news with event annotations; not doctrine | Open | Apache-2.0 (third-party mirror) | C |
| MLRIP (arXiv 2207.13929) | Not stated | Operational and intelligence documents, military books, web data | Corpus not released | | C (abstract) |

## 4. Most usable doctrinal sources, in order

1. CASI translations: free full text of the core textbooks; English, and the 2020 volume is machine-translated.
2. Official defence white papers: free Chinese originals, a few hundred pages in total.
3. CMSI and Interpret: China translations: small and accessible.
4. Chinese originals of 战略学 and 战役学: the highest-value text, in print only; scanning is a purchase and copyright decision.
5. PLA Daily and the encyclopedia database: the largest Chinese holdings; need an institutional licence, or scraping against the site's stated terms.

## 5. Not determined

- CASI's title count, page totals and reuse terms (open the index in a browser).
- WuDao's licence (sources conflict) and WanJuan's Chinese-only size.
- How the doctrinal publishers license reuse of the Chinese texts.
- Whether a library can obtain the PLA Daily database, the encyclopedia database and the military CNKI journals (East View, CNKI overseas, 中国大百科全书出版社).
- How much of this material the lore library already holds.

## 6. Sources

- <https://huggingface.co/datasets/BAAI/CCI3-Data>
- <https://huggingface.co/datasets/BAAI/CCI3-HQ>
- <https://huggingface.co/datasets/BAAI/CCI4.0-M2-Base-v1>
- <https://huggingface.co/datasets/liwu/MNBVC>
- <https://huggingface.co/datasets/Skywork/SkyPile-150B>
- <https://huggingface.co/datasets/opencsg/chinese-fineweb-edu-v2>
- <https://huggingface.co/datasets/CASIA-LM/ChineseWebText2.0>
- <https://huggingface.co/datasets/m-a-p/MAP-CC/blob/main/README.md>
- <https://huggingface.co/datasets/openbmb/Ultra-FineWeb>
- <https://huggingface.co/datasets/uonlp/CulturaX>
- <https://huggingface.co/datasets/wikimedia/wikipedia>
- <https://dumps.wikimedia.org/zhwiki/latest/>
- <https://github.com/CLUEbenchmark/CLUECorpus2020>
- <https://github.com/opendatalab/WanJuan1.0>
- <https://digital-commons.usnwc.edu/cmsi-translations/>
- <https://cset.georgetown.edu/publications/?fwp_content_type=translation>
- <https://interpret.csis.org/about/>
- <https://huggingface.co/datasets/ml-resources/CMNEE>
- <https://arxiv.org/abs/2207.13929>
- <https://arxiv.org/html/2601.14862v1>
- <https://www.timeshighereducation.com/news/china-block-foreign-access-journal-portal-damages-knowledge>
- From search-result snippets only, not opened: the CASI and CNKI pages, the WuDao ScienceDB page, the OpenCSG V2.1 and V2.2 pages, the Chinese-language database and white-paper pages, and the 81.cn footer.
