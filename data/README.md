# Data snapshot

Generated **2027-01-02T12:35:56+00:00** from the [Conference Partner API](https://www.myhuiban.com/developers). Refreshed daily by [CI](../.github/workflows/snapshot.yml).

Every file here comes from the API's **anonymous tier** — the same rows anyone can fetch without credentials. Per-venue detail (CFP full text, acceptance-rate history, edition history, ratings, the organiser's own website URL) is not included; it needs a free credential and lives behind the API. See [../docs/data.md](../docs/data.md).

## Files

| Dataset | Rows | JSON | CSV |
|---|---|---|---|
| **Upcoming submission deadlines**<br><sub>Every conference whose submission deadline has not passed, soonest first.</sub> | 998 ⚠️ partial | [upcoming-deadlines.json](upcoming-deadlines.json) | [upcoming-deadlines.csv](upcoming-deadlines.csv) |
| **CCF-ranked conferences**<br><sub>Every conference carrying a CCF rank, whether or not a call is open. CORE and QUALIS ranks are on the same row where the venue has them.</sub> | 392 | [ccf-conferences.json](ccf-conferences.json) | [ccf-conferences.csv](ccf-conferences.csv) |
| **CORE-ranked conferences**<br><sub>Every conference carrying a CORE rank, whether or not a call is open.</sub> | 796 | [core-conferences.json](core-conferences.json) | [core-conferences.csv](core-conferences.csv) |
| **QUALIS-ranked conferences**<br><sub>Every conference carrying a QUALIS rank (A1 through B5), whether or not a call is open.</sub> | 705 | [qualis-conferences.json](qualis-conferences.json) | [qualis-conferences.csv](qualis-conferences.csv) |
| **Ranked conferences with a call open now**<br><sub>The subset of the catalogues you can still submit to today — CCF, CORE and QUALIS lists merged.</sub> | 227 ⚠️ partial | [open-calls-by-rank.json](open-calls-by-rank.json) | [open-calls-by-rank.csv](open-calls-by-rank.csv) |
| **CCF-ranked journals**<br><sub>Journals in the CCF catalogue, with impact factor, publisher and ISSN.</sub> | 291 | [ccf-journals.json](ccf-journals.json) | [ccf-journals.csv](ccf-journals.csv) |
| **Journals with an open special-issue call**<br><sub>Journals currently carrying a special-issue call for papers.</sub> | 49 | [journal-special-issues.json](journal-special-issues.json) | [journal-special-issues.csv](journal-special-issues.csv) |
| **Top journals by impact factor**<br><sub>The 300 highest reported impact factors. Figures are as published by the journal and may lag the latest JCR.</sub> | 296 | [top-impact-factor-journals.json](top-impact-factor-journals.json) | [top-impact-factor-journals.csv](top-impact-factor-journals.csv) |

Site totals on the day of generation: **5984** conferences, **1248** journals.

## Prefer live data

A snapshot is stale the moment a deadline is extended, which happens daily in submission season. For anything that has to be right, call the API — it needs no key for exactly the data in this directory:

```bash
curl "https://www.myhuiban.com/api/conferences?field=ai&submission_date_start=$(date +%F)"
```

Or mirror it incrementally with `updated_since` — see [../docs/rest-api.md](../docs/rest-api.md#incremental-sync).

## Deadlines in the next 90 days (726)

| Deadline | Conference | CCF | CORE | QUALIS | Held | Location |
|---|---|---|---|---|---|---|
| 2027-01-02 *(extended)* | [ACSIT](https://www.myhuiban.com/conference/3007) | - | - | - | 2027-02-27 | Vancouver, British Columbia, Canada |
| 2027-01-02 *(extended)* | [BDHI](https://www.myhuiban.com/conference/3884) | - | - | - | 2027-01-23 | Zurich, Switzerland |
| 2027-01-02 *(extended)* | [CSML](https://www.myhuiban.com/conference/4486) | - | - | - | 2027-01-23 | Zurich, Switzerland |
| 2027-01-02 *(extended)* | [CoNeCo](https://www.myhuiban.com/conference/3012) | - | - | - | 2027-02-27 | Vancouver, British Columbia, Canada |
| 2027-01-02 *(extended)* | [DNLP](https://www.myhuiban.com/conference/3879) | - | - | - | 2027-01-23 | Zurich, Switzerland |
| 2027-01-02 *(extended)* | [FCST](https://www.myhuiban.com/conference/3006) | - | - | - | 2027-02-27 | Vancouver, British Columbia, Canada |
| 2027-01-02 *(extended)* | [MLIOB](https://www.myhuiban.com/conference/3887) | - | - | - | 2027-01-23 | Zurich, Switzerland |
| 2027-01-02 *(extended)* | [SAIM](https://www.myhuiban.com/conference/3985) | - | - | - | 2027-02-27 | Vancouver, British Columbia, Canada |
| 2027-01-02 *(extended)* | [SIPM](https://www.myhuiban.com/conference/3009) | - | - | - | 2027-02-27 | Vancouver, British Columbia, Canada |
| 2027-01-03 *(extended)* | [AIAP](https://www.myhuiban.com/conference/3208) | - | - | - | 2027-03-27 | Sydney, Australia |
| 2027-01-03 *(extended)* | [CCSEIT](https://www.myhuiban.com/conference/3205) | - | - | - | 2027-03-27 | Sydney, Australia |
| 2027-01-03 *(extended)* | [DMML](https://www.myhuiban.com/conference/3811) | - | - | - | 2027-03-20 | Vienna, Austria |
| 2027-01-03 *(extended)* | [NIAI](https://www.myhuiban.com/conference/3913) | - | - | - | 2027-03-27 | Sydney, Australia |
| 2027-01-03 | [PETGS](https://www.myhuiban.com/conference/5226) | - | - | - | 2027-01-15 | Quanzhou, China |
| 2027-01-03 *(extended)* | [SEAS](https://www.myhuiban.com/conference/3571) | - | - | - | 2027-03-20 | Vienna, Austria |
| 2027-01-04 | [ACL](https://www.myhuiban.com/conference/411) | A | A* | A1 | 2027-08-17 | Japan |
| 2027-01-04 | [CIISC](https://www.myhuiban.com/conference/5955) | - | - | - | 2027-06-21 | Hefei, China |
| 2027-01-04 | [CLOSER](https://www.myhuiban.com/conference/2911) | - | C | - | 2027-04-17 | Rome, Italy |
| 2027-01-04 *(extended)* | [CSEDU](https://www.myhuiban.com/conference/5600) | - | B | - | 2027-04-16 | Rome, Italy |
| 2027-01-04 *(extended)* | [ENASE](https://www.myhuiban.com/conference/254) | - | B | B4 | 2027-04-20 | Rome, Italy |
| 2027-01-04 *(extended)* | [ICEIS](https://www.myhuiban.com/conference/182) | - | - | B1 | 2027-04-20 | Rome, Italy |
| 2027-01-04 | [ICIMCIS](https://www.myhuiban.com/conference/5770) | - | - | - | 2027-11-03 | Jakarta, Indonesia |
| 2027-01-04 *(extended)* | [ICT4AWE](https://www.myhuiban.com/conference/1796) | - | C | - | 2027-04-19 | Rome, Italy |
| 2027-01-04 | [IJCAI](https://www.myhuiban.com/conference/405) | B | A* | A1 | 2027-08-07 | Kyoto, Japan |
| 2027-01-04 | [IoTBDS](https://www.myhuiban.com/conference/5612) | - | C | - | 2027-04-18 | Rome, Italy |
| 2027-01-04 | [NFM](https://www.myhuiban.com/conference/1830) | - | - | - | 2027-05-11 | Houston, Texas, USA |
| 2027-01-04 *(extended)* | [VEHITS](https://www.myhuiban.com/conference/5601) | - | C | - | 2027-04-16 | Rome, Italy |
| 2027-01-04 *(extended)* | [WISTP](https://www.myhuiban.com/conference/785) | - | C | - | 2027-03-19 | Djerba, Tunisia |
| 2027-01-05 | [AIGT](https://www.myhuiban.com/conference/6029) | - | - | - | 2027-05-14 | Nanjing, China |
| 2027-01-05 *(extended)* | [AIPE](https://www.myhuiban.com/conference/4759) | - | - | - | 2027-02-26 | Nanjing, China |
| 2027-01-05 *(extended)* | [CSP](https://www.myhuiban.com/conference/3334) | - | - | - | 2027-03-27 | Nagoya, Japan |
| 2027-01-05 | [EAI Mobiquitous](https://www.myhuiban.com/conference/918) | C | C | B1 | 2027-06-25 | New York City, New York, USA |
| 2027-01-05 | [ECCS](https://www.myhuiban.com/conference/4926) | - | - | - | 2027-06-02 | Vienna, Austria |
| 2027-01-05 | [ICCTA''](https://www.myhuiban.com/conference/4108) | - | - | - | 2027-06-02 | Vienna, Austria |
| 2027-01-05 *(extended)* | [ICECRF](https://www.myhuiban.com/conference/6054) | - | - | - | 2027-01-29 | Gwalior, India |
| 2027-01-05 *(extended)* | [ICMIP](https://www.myhuiban.com/conference/3335) | - | - | - | 2027-03-27 | Nagoya, Japan |
| 2027-01-05 *(extended)* | [ICMSS](https://www.myhuiban.com/conference/3394) | - | - | - | 2027-03-19 | Hong Kong, China |
| 2027-01-05 *(extended)* | [ICNLP](https://www.myhuiban.com/conference/3366) | - | - | - | 2027-04-16 | Zhenjiang, China |
| 2027-01-05 *(extended)* | [ICRIC](https://www.myhuiban.com/conference/5565) | - | - | - | 2027-02-17 | Milan, Italy |
| 2027-01-05 | [ICSGGE](https://www.myhuiban.com/conference/4990) | - | - | - | 2027-03-19 | Hong Kong, China |
| 2027-01-05 | [ICSREE](https://www.myhuiban.com/conference/4241) | - | - | - | 2027-05-25 | Madrid, Spain |
| 2027-01-05 | [KALINGACONF](https://www.myhuiban.com/conference/5334) | - | - | - | 2027-06-01 | Naya Raipur, India |
| 2027-01-05 | [SRSE](https://www.myhuiban.com/conference/4850) | - | - | - | 2027-05-28 | Shanghai, China |
| 2027-01-06 | [BIC](https://www.myhuiban.com/conference/5409) | - | - | - | 2027-04-09 | Shenzhen, China |
| 2027-01-06 | [CyCon](https://www.myhuiban.com/conference/1370) | - | - | - | 2027-05-25 | Tallinn, Estonia |
| 2027-01-06 | [ICDCS](https://www.myhuiban.com/conference/193) | B | A | A1 | 2027-07-05 | Melbourne, Australia |
| 2027-01-06 | [RFIC](https://www.myhuiban.com/conference/4749) | - | - | - | 2027-05-23 | San Antonio, Texas, USA |
| 2027-01-08 | [CAIC'](https://www.myhuiban.com/conference/5160) | - | - | - | 2027-01-22 | Sanya, China |
| 2027-01-08 | [DDECS](https://www.myhuiban.com/conference/1275) | - | C | B3 | 2027-05-03 | Berlin, Germany |
| 2027-01-08 | [ISSTA](https://www.myhuiban.com/conference/177) | A | A | A2 | 2027-09-07 | Singapore |
| 2027-01-08 *(extended)* | [IWCN](https://www.myhuiban.com/conference/6033) | - | - | - | 2027-04-19 | Hsinchu, Taiwan |
| 2027-01-09 | [EDUPT](https://www.myhuiban.com/conference/4430) | - | - | - | 2027-04-24 | Copenhagen, Denmark |
| 2027-01-09 | [I&CPS](https://www.myhuiban.com/conference/5376) | - | - | - | 2027-05-17 | Ottawa, Ontario, Canada |
| 2027-01-09 | [ICISS'''](https://www.myhuiban.com/conference/5830) | - | - | - | 2027-04-01 | Tirunelveli, India |
| 2027-01-09 | [IPDL](https://www.myhuiban.com/conference/4995) | - | - | - | 2027-04-23 | Xi an, China |
| 2027-01-09 | [SIP''](https://www.myhuiban.com/conference/3827) | - | - | - | 2027-04-24 | Copenhagen, Denmark |
| 2027-01-09 | [SOFTFM](https://www.myhuiban.com/conference/4435) | - | - | - | 2027-04-24 | Copenhagen, Denmark |
| 2027-01-09 | [WiMNET](https://www.myhuiban.com/conference/2450) | - | - | - | 2027-04-24 | Copenhagen, Denmark |
| 2027-01-10 *(extended)* | [AAME](https://www.myhuiban.com/conference/2483) | - | - | - | 2027-03-26 | Ningbo, China |
| 2027-01-10 | [APDSP](https://www.myhuiban.com/conference/5161) | - | - | - | 2027-05-28 | Xining, China |
| 2027-01-10 | [BIS](https://www.myhuiban.com/conference/237) | - | - | B2 | 2027-06-23 | Poznan, Poland |
| 2027-01-10 | [CCGIV](https://www.myhuiban.com/conference/2617) | - | - | - | 2027-04-09 | Hangzhou, China |
| 2027-01-10 *(extended)* | [CSECS](https://www.myhuiban.com/conference/4610) | - | - | - | 2027-04-09 | Hangzhou, China |
| 2027-01-10 | [FCCM](https://www.myhuiban.com/conference/351) | C | - | A2 | 2027-05-09 | Provo, Utah, USA |
| 2027-01-10 | [ICAIM](https://www.myhuiban.com/conference/5004) | - | - | - | 2027-03-12 | Changsha, China |
| 2027-01-10 *(extended)* | [ICAPM](https://www.myhuiban.com/conference/3400) | - | - | - | 2027-04-16 | Kyoto, Japan |
| 2027-01-10 *(extended)* | [ICARA](https://www.myhuiban.com/conference/1587) | - | - | - | 2027-02-25 | Paris, France |
| 2027-01-10 *(extended)* | [ICBCB](https://www.myhuiban.com/conference/4943) | - | - | - | 2027-03-26 | Xi an, China |
| 2027-01-10 *(extended)* | [ICBDA](https://www.myhuiban.com/conference/2289) | - | - | - | 2027-04-26 | Bangkok, Thailand |
| 2027-01-10 | [ICBDT](https://www.myhuiban.com/conference/2432) | - | - | - | 2027-05-21 | Chengdu, China |
| 2027-01-10 *(extended)* | [ICCDE'](https://www.myhuiban.com/conference/2332) | - | - | - | 2027-02-17 | Phuket, Thailand |
| 2027-01-10 *(extended)* | [ICCGV](https://www.myhuiban.com/conference/4906) | - | - | - | 2027-03-27 | Sapporo, Japan |
| 2027-01-10 | [ICDEL](https://www.myhuiban.com/conference/4773) | - | - | - | 2027-06-25 | Wuhu, China |
| 2027-01-10 *(extended)* | [ICIET](https://www.myhuiban.com/conference/3544) | - | - | - | 2027-04-09 | Osaka, Japan |
| 2027-01-10 | [ICMDRSE](https://www.myhuiban.com/conference/5946) | - | - | - | 2027-07-08 | Pune, India |
| 2027-01-10 *(extended)* | [ICMLT](https://www.myhuiban.com/conference/2456) | - | - | - | 2027-05-21 | Stockholm, Sweden |
| 2027-01-10 | [ICMVA](https://www.myhuiban.com/conference/2434) | - | - | - | 2027-06-03 | Singapore |
| 2027-01-10 | [ICOWC](https://www.myhuiban.com/conference/1860) | - | - | - | 2027-05-21 | Shenzhen, China |
| 2027-01-10 | [IEEE VNC](https://www.myhuiban.com/conference/1096) | - | - | B4 | 2027-05-12 | Fukuoka, Japan |
| 2027-01-10 | [ITS](https://www.myhuiban.com/conference/513) | - | B | - | 2027-06-14 | Roma, Italy |
| 2027-01-10 | [MDTS](https://www.myhuiban.com/conference/4072) | - | - | - | 2027-05-17 | Albany, New York, USA |
| 2027-01-10 | [SEAI](https://www.myhuiban.com/conference/4774) | - | - | - | 2027-06-18 | Quanzhou, China |
| 2027-01-10 | [SECA](https://www.myhuiban.com/conference/5392) | - | - | - | 2027-03-26 | Changsha, China |
| 2027-01-11 | [AMA21](https://www.myhuiban.com/conference/3560) | - | - | - | 2027-03-14 | Online |
| 2027-01-11 | [CISCE](https://www.myhuiban.com/conference/4054) | - | - | - | 2027-03-26 | Guangzhou, China |
| 2027-01-11 | [CIbSE](https://www.myhuiban.com/conference/2958) | - | - | - | 2027-05-10 | Vina del Mar, Chile |
| 2027-01-11 | [CSW'](https://www.myhuiban.com/conference/5966) | - | - | - | 2027-06-15 | Venice, Italy |
| 2027-01-11 | [DIPCA](https://www.myhuiban.com/conference/5030) | - | - | - | 2027-03-26 | Urumqi, China |
| 2027-01-11 | [DIS](https://www.myhuiban.com/conference/1413) | C | A | A2 | 2027-06-28 | Stockholm, Sweden |
| 2027-01-11 | [ETHICS](https://www.myhuiban.com/conference/5953) | - | - | - | 2027-06-25 | Durham, North Carolina, USA |
| 2027-01-11 | [HPDC](https://www.myhuiban.com/conference/332) | A | A | A1 | 2027-06-07 | Atlanta, Georgia, USA |
| 2027-01-11 | [IC-EpsMsO](https://www.myhuiban.com/conference/5888) | - | - | - | 2027-07-07 | Loutraki, Greece |
| 2027-01-11 *(extended)* | [ICEduTech](https://www.myhuiban.com/conference/3558) | - | - | - | 2027-03-13 | Porto, Portugal |
| 2027-01-11 | [ICMPME](https://www.myhuiban.com/conference/2309) | - | - | - | 2027-03-26 | Shenyang, China |
| 2027-01-11 | [ICPAMI](https://www.myhuiban.com/conference/5067) | - | - | - | 2027-06-11 | China |
| 2027-01-11 | [IGARSS](https://www.myhuiban.com/conference/5319) | - | C | - | 2027-07-11 | Reykjavík, Iceland |
| 2027-01-11 *(extended)* | [IS'](https://www.myhuiban.com/conference/2964) | - | - | - | 2027-03-13 | Porto, Portugal |
| 2027-01-11 | [ISCRAM](https://www.myhuiban.com/conference/6035) | - | - | - | 2027-06-06 | Perth, Australia |
| 2027-01-11 *(extended)* | [ML](https://www.myhuiban.com/conference/2972) | - | - | - | 2027-03-13 | Porto, Portugal |
| 2027-01-11 | [NEMD](https://www.myhuiban.com/conference/5444) | - | - | - | 2027-03-26 | Shenyang, China |
| 2027-01-11 | [NOSSDAV](https://www.myhuiban.com/conference/315) | B | B | A2 | 2027-04-02 | Ghent, Belgium |
| 2027-01-11 | [SIGMETRICS](https://www.myhuiban.com/conference/327) | B | A* | A1 | 2027-06-07 | Atlanta, Georgia, USA |
| 2027-01-11 | [WiOpt](https://www.myhuiban.com/conference/930) | - | B | B1 | 2027-04-19 | Sophia-Antipolis, France |
| 2027-01-11 *(extended)* | [e-Society](https://www.myhuiban.com/conference/2963) | - | - | - | 2027-03-13 | Porto, Portugal |
| 2027-01-12 | [ICAACE](https://www.myhuiban.com/conference/4497) | - | - | - | 2027-03-26 | Hangzhou, China |
| 2027-01-12 | [ICECET](https://www.myhuiban.com/conference/4103) | - | - | - | 2027-07-09 | Seoul, South Korea |
| 2027-01-12 | [ICICT'](https://www.myhuiban.com/conference/2265) | - | - | - | 2027-04-19 | Lalitpur, Nepal |
| 2027-01-12 | [INDIN](https://www.myhuiban.com/conference/112) | - | C | B3 | 2027-05-10 | Lisbon, Portugal |
| 2027-01-12 | [MEMA](https://www.myhuiban.com/conference/3313) | - | - | - | 2027-03-26 | Beijing, China |
| 2027-01-13 | [ICT4S](https://www.myhuiban.com/conference/1479) | - | - | - | 2027-06-21 | Paris, France |
| 2027-01-14 | [ICML](https://www.myhuiban.com/conference/406) | A | A* | A1 | 2027-07-31 | Rio de Janeiro, Brazil |
| 2027-01-14 | [IEEE RFID](https://www.myhuiban.com/conference/4735) | - | - | - | 2027-06-14 | Memphis, Tennessee, USA |
| 2027-01-14 | [LICS](https://www.myhuiban.com/conference/167) | A | A* | A2 | 2027-06-21 | Montreal, Quebec, Canada |
| 2027-01-14 | [MVA](https://www.myhuiban.com/conference/5886) | - | - | - | 2027-05-12 | Fukuoka, Japan |
| 2027-01-14 | [SIGIR](https://www.myhuiban.com/conference/141) | A | A* | A1 | 2027-07-18 | San Jose, California, USA |
| 2027-01-15 | [ASENS](https://www.myhuiban.com/conference/5031) | - | - | - | 2027-03-26 | Xi an, China |
| 2027-01-15 | [BMSB](https://www.myhuiban.com/conference/1197) | - | - | - | 2027-07-07 | Sydney, Australia |
| 2027-01-15 | [DSDE](https://www.myhuiban.com/conference/79) | - | - | B4 | 2027-07-09 | Tokyo, Japan |
| 2027-01-15 | [EASE](https://www.myhuiban.com/conference/1151) | C | A | B4 | 2027-06-15 | Hanoi, Vietnam |
| 2027-01-15 *(extended)* | [EECR](https://www.myhuiban.com/conference/2857) | - | - | - | 2027-04-23 | Shenzhen, China |
| 2027-01-15 | [FICC](https://www.myhuiban.com/conference/2264) | - | - | - | 2027-10-14 | to be updated |
| 2027-01-15 | [FIST](https://www.myhuiban.com/conference/5923) | - | - | - | 2027-08-27 | New Delhi, India |
| 2027-01-15 | [FTC](https://www.myhuiban.com/conference/1909) | - | - | - | 2027-10-14 | to be updated |
| 2027-01-15 | [FUZZ-IEEE](https://www.myhuiban.com/conference/435) | - | B | A2 | 2027-07-10 | Sydney, Australia |
| 2027-01-15 | [ICALT](https://www.myhuiban.com/conference/494) | - | B | B1 | 2027-07-19 | Dortmund, Germany |
| 2027-01-15 *(extended)* | [ICCCBDA](https://www.myhuiban.com/conference/3371) | - | - | - | 2027-04-23 | Chengdu, China |
| 2027-01-15 | [ICCCM](https://www.myhuiban.com/conference/4045) | - | - | - | 2027-07-09 | Tokyo, Japan |
| 2027-01-15 | [ICCSS](https://www.myhuiban.com/conference/2553) | - | - | - | 2027-06-25 | Da Nang, Vietnam |
| 2027-01-15 *(extended)* | [ICECC](https://www.myhuiban.com/conference/679) | - | - | - | 2027-03-18 | Tokyo, Japan |
| 2027-01-15 *(extended)* | [ICEDS](https://www.myhuiban.com/conference/5400) | - | - | - | 2027-04-15 | Glasgow, UK |
| 2027-01-15 *(extended)* | [ICEEE'](https://www.myhuiban.com/conference/2393) | - | - | - | 2027-04-16 | Ankara, Turkey |
| 2027-01-15 *(extended)* | [ICFST](https://www.myhuiban.com/conference/3232) | - | - | - | 2027-03-18 | Tokyo, Japan |
| 2027-01-15 | [ICGCET](https://www.myhuiban.com/conference/2426) | - | - | - | 2027-04-28 | Kathmandu, Nepal |
| 2027-01-15 | [ICIME](https://www.myhuiban.com/conference/4084) | - | - | - | 2027-07-09 | Seoul, South Korea |
| 2027-01-15 *(extended)* | [ICINT](https://www.myhuiban.com/conference/2388) | - | - | - | 2027-03-05 | Melbourne, Australia |
| 2027-01-15 | [ICMSSM](https://www.myhuiban.com/conference/1955) | - | - | - | 2027-04-25 | Sanya, China |
| 2027-01-15 | [ICWSM](https://www.myhuiban.com/conference/526) | B | A | B1 | 2027-05-27 | Edinburgh, UK |
| 2027-01-15 *(extended)* | [IEEA](https://www.myhuiban.com/conference/3493) | - | - | - | 2027-02-24 | Tokyo, Japan |
| 2027-01-15 | [IMI](https://www.myhuiban.com/conference/5894) | - | - | - | 2027-01-29 | Xiamen, China |
| 2027-01-15 | [IT'](https://www.myhuiban.com/conference/4983) | - | - | - | 2027-02-24 | Zabljak, Montenegro |
| 2027-01-15 | [IWBBIO](https://www.myhuiban.com/conference/5430) | - | - | - | 2027-07-14 | Gran Canaria, Spain |
| 2027-01-15 | [IWBF](https://www.myhuiban.com/conference/6002) | - | - | - | 2027-04-01 | Melbourne, Australia |
| 2027-01-15 | [IWCMC](https://www.myhuiban.com/conference/913) | - | B | B1 | 2027-06-13 | Barcelona, Spain |
| 2027-01-15 | [LSSC](https://www.myhuiban.com/conference/2066) | - | - | - | 2027-06-14 | Sozopol, Bulgaria |
| 2027-01-15 | [NetSoft](https://www.myhuiban.com/conference/1633) | - | B | - | 2027-06-28 | Seoul, South Korea |
| 2027-01-15 | [Networking](https://www.myhuiban.com/conference/304) | C | B | B1 | 2027-06-13 | Dublin, Ireland |
| 2027-01-15 | [Petri Nets](https://www.myhuiban.com/conference/805) | - | B | - | 2027-06-21 | Rennes, France |
| 2027-01-15 *(extended)* | [RSSM](https://www.myhuiban.com/conference/5387) | - | - | - | 2027-01-16 | Chongqing, China |
| 2027-01-15 | [RobCE](https://www.myhuiban.com/conference/3738) | - | - | - | 2027-05-20 | Shenzhen, China |
| 2027-01-15 | [SSIP](https://www.myhuiban.com/conference/2755) | - | - | - | 2027-06-09 | Ostrava, Czech Republic |
| 2027-01-15 | [SeGAH](https://www.myhuiban.com/conference/1791) | - | - | - | 2027-06-23 | Osaka, Japan |
| 2027-01-15 | [WPTCE](https://www.myhuiban.com/conference/5959) | - | - | - | 2027-07-02 | Chongqing, China |
| 2027-01-15 | [WSES](https://www.myhuiban.com/conference/3849) | - | - | - | 2027-06-11 | Nanjing, China |
| 2027-01-16 *(extended)* | [ARIN](https://www.myhuiban.com/conference/3619) | - | - | - | 2027-06-26 | Copenhagen, Denmark |
| 2027-01-16 *(extended)* | [CSITA](https://www.myhuiban.com/conference/3621) | - | - | - | 2027-01-30 | Copenhagen, Denmark |
| 2027-01-16 | [SVCC](https://www.myhuiban.com/conference/4760) | - | - | - | 2027-06-21 | San Jose, California, USA |
| 2027-01-17 | [EuroCG](https://www.myhuiban.com/conference/5658) | - | C | - | 2027-04-07 | Norrkoping, Sweden |
| 2027-01-17 *(extended)* | [ICFEC](https://www.myhuiban.com/conference/2386) | - | C | - | 2027-05-24 | Dallas-Fort Worth, Texas, USA |
| 2027-01-18 | [CF](https://www.myhuiban.com/conference/1170) | C | - | B1 | 2027-05-25 | Trento, Italy |
| 2027-01-18 | [EAI MONAMI](https://www.myhuiban.com/conference/1304) | - | - | - | 2027-04-18 | Chongqing, China |
| 2027-01-18 | [GECCO](https://www.myhuiban.com/conference/433) | C | A | A1 | 2027-07-12 | Krakow, Poland |
| 2027-01-19 | [ACM SIGOPS ATC](https://www.myhuiban.com/conference/5446) | A | - | - | 2027-06-28 | Rennes, France |
| 2027-01-19 | [USENIX Security](https://www.myhuiban.com/conference/292) | A | A* | A1 | 2027-08-11 | Denver, Colorado, USA |
| 2027-01-20 | [AAIP](https://www.myhuiban.com/conference/5046) | - | - | - | 2027-06-25 | Shanghai, China |
| 2027-01-20 | [CAV](https://www.myhuiban.com/conference/243) | A | A* | A1 | 2027-07-19 | Amsterdam, the Netherlands |
| 2027-01-20 | [CBMS](https://www.myhuiban.com/conference/483) | - | B | B1 | 2027-06-23 | Rome, Italy |
| 2027-01-20 | [CEEGE](https://www.myhuiban.com/conference/2551) | - | - | - | 2027-05-07 | Suzhou, China |
| 2027-01-20 *(extended)* | [CVIPPR](https://www.myhuiban.com/conference/4499) | - | - | - | 2027-04-16 | Xi an, China |
| 2027-01-20 | [DCOSS-IoT](https://www.myhuiban.com/conference/4477) | - | - | - | 2027-06-21 | Montreal, Quebec, Canada |
| 2027-01-20 *(extended)* | [ICCRE](https://www.myhuiban.com/conference/4925) | - | - | - | 2027-05-07 | Hong Kong, China |
| 2027-01-20 | [ICCSM](https://www.myhuiban.com/conference/1106) | - | - | - | 2027-07-01 | Paris, France |
| 2027-01-20 | [ICEDL](https://www.myhuiban.com/conference/5411) | - | - | - | 2027-07-01 | Paris, France |
| 2027-01-20 *(extended)* | [ICIM](https://www.myhuiban.com/conference/2376) | - | - | - | 2027-03-19 | Cambridge, UK |
| 2027-01-20 | [ICKEA](https://www.myhuiban.com/conference/2454) | - | - | - | 2027-06-09 | London, UK |
| 2027-01-20 *(extended)* | [ICMENS](https://www.myhuiban.com/conference/5227) | - | - | - | 2027-03-28 | Osaka, Japan |
| 2027-01-20 *(extended)* | [ICPST](https://www.myhuiban.com/conference/4961) | - | - | - | 2027-05-14 | Zhengzhou, China |
| 2027-01-20 | [ICRAS](https://www.myhuiban.com/conference/2277) | - | - | - | 2027-06-04 | Nagoya, Japan |
| 2027-01-20 *(extended)* | [ICRCA](https://www.myhuiban.com/conference/4886) | - | - | - | 2027-03-26 | Aizuwakamatsu, Japan |
| 2027-01-20 | [IFSP](https://www.myhuiban.com/conference/4907) | - | - | - | 2027-07-09 | Chengdu, China |
| 2027-01-20 | [MAI](https://www.myhuiban.com/conference/5348) | - | - | - | 2027-04-23 | Shanghai, China |
| 2027-01-20 | [MCNA](https://www.myhuiban.com/conference/3327) | - | - | - | 2027-05-19 | Austin, Texas, USA |
| 2027-01-20 | [MLANN](https://www.myhuiban.com/conference/4500) | - | - | - | 2027-04-16 | Xi an, China |
| 2027-01-20 | [SACI](https://www.myhuiban.com/conference/3118) | - | - | - | 2027-05-24 | Visegrad, Hungary and Timisoara, Romania |
| 2027-01-21 | [ACNS](https://www.myhuiban.com/conference/360) | C | B | B1 | 2027-06-28 | Egham, UK |
| 2027-01-21 | [EMAS](https://www.myhuiban.com/conference/5606) | - | B | - | 2027-05-03 | Hanoi, Vietnam |
| 2027-01-21 | [IMX](https://www.myhuiban.com/conference/4321) | - | C | - | 2027-06-15 | Madrid, Spain |
| 2027-01-21 | [SPIN](https://www.myhuiban.com/conference/267) | C | - | - | 2027-04-14 | Copenhagen, Denmark |
| 2027-01-21 | [TENSYMP](https://www.myhuiban.com/conference/2130) | - | - | - | 2027-05-12 | Kandy, Sri Lanka |
| 2027-01-22 | [AIED](https://www.myhuiban.com/conference/492) | - | A | B1 | 2027-07-18 | Adelaide, Australia |
| 2027-01-22 | [BDCTA](https://www.myhuiban.com/conference/5015) | - | - | - | 2027-02-26 | Beijing, China |
| 2027-01-22 | [CIEEC](https://www.myhuiban.com/conference/6042) | - | - | - | 2027-05-14 | Chongqing, China |
| 2027-01-22 | [FLAIRS](https://www.myhuiban.com/conference/6013) | - | - | - | 2027-05-24 | St. Pete Beach, Florida, USA |
| 2027-01-22 | [ISPP](https://www.myhuiban.com/conference/5344) | - | - | - | 2027-04-09 | Guilin, China |
| 2027-01-22 | [JCSSE](https://www.myhuiban.com/conference/5961) | - | - | - | 2027-06-16 | Chiang Rai, Thailand |
| 2027-01-22 | [PADS](https://www.myhuiban.com/conference/577) | - | B | B1 | 2027-06-09 | Atlanta, Georgia, USA |
| 2027-01-22 | [QIQT](https://www.myhuiban.com/conference/6040) | - | - | - | 2027-03-26 | Changsha, China |
| 2027-01-22 | [RAMiCS](https://www.myhuiban.com/conference/5625) | - | C | - | 2027-08-16 | Hoedspruit, South Africa |
| 2027-01-22 | [SPAA](https://www.myhuiban.com/conference/326) | B | B | A2 | 2027-06-05 | Atlanta, Georgia, USA |
| 2027-01-22 | [UMAP](https://www.myhuiban.com/conference/563) | - | A | B1 | 2027-06-09 | Chicago, Illinois, USA |
| 2027-01-23 *(extended)* | [ADCOM](https://www.myhuiban.com/conference/3519) | - | - | - | 2027-02-20 | Chennai, India |
| 2027-01-23 | [ASUC](https://www.myhuiban.com/conference/3750) | - | - | - | 2027-05-22 | Vancouver, British Columbia, Canada |
| 2027-01-23 | [CCSEA](https://www.myhuiban.com/conference/3562) | - | - | - | 2027-05-29 | Zurich, Switzerland |
| 2027-01-23 | [CLOUD'](https://www.myhuiban.com/conference/3467) | - | - | - | 2027-05-29 | Zurich, Switzerland |
| 2027-01-23 | [EMSA](https://www.myhuiban.com/conference/3646) | - | - | - | 2027-05-29 | Zurich, Switzerland |
| 2027-01-23 | [ICCECT](https://www.myhuiban.com/conference/5368) | - | - | - | 2027-04-28 | Jilin, China |
| 2027-01-23 | [ISSAC](https://www.myhuiban.com/conference/462) | - | B | - | 2027-07-12 | Tsukuba, Japan |
| 2027-01-23 | [MLNN](https://www.myhuiban.com/conference/4996) | - | - | - | 2027-04-09 | Beijing, China |
| 2027-01-23 *(extended)* | [NATP](https://www.myhuiban.com/conference/3520) | - | - | - | 2027-02-20 | Chennai, India |
| 2027-01-23 | [NCO](https://www.myhuiban.com/conference/3645) | - | - | - | 2027-05-22 | Vancouver, British Columbia, Canada |
| 2027-01-23 | [NCOM](https://www.myhuiban.com/conference/3468) | - | - | - | 2027-05-29 | Zurich, Switzerland |
| 2027-01-23 | [SIPRO](https://www.myhuiban.com/conference/3564) | - | - | - | 2027-05-29 | Zurich, Switzerland |
| 2027-01-23 | [Signal](https://www.myhuiban.com/conference/3469) | - | - | - | 2027-05-22 | Vancouver, British Columbia, Canada |
| 2027-01-24 | [EIPHCI](https://www.myhuiban.com/conference/6060) | - | - | - | 2027-03-26 | Guangzhou, China |
| 2027-01-24 | [EMBC](https://www.myhuiban.com/conference/5339) | - | - | - | 2027-07-11 | Singapore |
| 2027-01-24 | [FPL](https://www.myhuiban.com/conference/352) | C | B | A2 | 2027-08-30 | Lyon, France |
| 2027-01-24 | [GIIS](https://www.myhuiban.com/conference/1790) | - | - | - | 2027-04-27 | Shenzhen, China |
| 2027-01-24 | [ICISAS](https://www.myhuiban.com/conference/6005) | - | - | - | 2027-04-09 | Chongqing, China |
| 2027-01-24 | [MABS](https://www.myhuiban.com/conference/581) | - | C | B3 | 2027-05-03 | Hanoi, Vietnam |
| 2027-01-24 | [RADIOELEKTRONIKA](https://www.myhuiban.com/conference/5986) | - | - | - | 2027-04-28 | Zilina, Slovakia |
| 2027-01-24 | [XP](https://www.myhuiban.com/conference/5213) | - | B | - | 2027-05-31 | Tampere, Finland |
| 2027-01-25 | [ACMLC](https://www.myhuiban.com/conference/5222) | - | - | - | 2027-07-23 | Suzhou, China |
| 2027-01-25 | [AEMST](https://www.myhuiban.com/conference/5069) | - | - | - | 2027-04-15 | Bangkok, Thailand |
| 2027-01-25 | [AEMT](https://www.myhuiban.com/conference/5010) | - | - | - | 2027-04-09 | Xi an, China |
| 2027-01-25 | [AI+E](https://www.myhuiban.com/conference/5399) | - | - | - | 2027-03-26 | Yueyang, China |
| 2027-01-25 | [AIITA](https://www.myhuiban.com/conference/4080) | - | - | - | 2027-04-09 | Suzhou, China |
| 2027-01-25 | [AINIT](https://www.myhuiban.com/conference/4465) | - | - | - | 2027-04-09 | Beijing, China |
| 2027-01-25 *(extended)* | [AITC](https://www.myhuiban.com/conference/3372) | - | - | - | 2027-05-07 | Lianyungang, China |
| 2027-01-25 | [ICASIS](https://www.myhuiban.com/conference/4527) | - | - | - | 2027-05-21 | Kuala Lumpur, Malaysia |
| 2027-01-25 | [ICBIP](https://www.myhuiban.com/conference/3735) | - | - | - | 2027-07-16 | Jeju Island, South Korea |
| 2027-01-25 *(extended)* | [ICCMS](https://www.myhuiban.com/conference/3481) | - | - | - | 2027-05-07 | Beijing, China |
| 2027-01-25 | [ICCRI](https://www.myhuiban.com/conference/6028) | - | - | - | 2027-06-24 | Milan, Italy |
| 2027-01-25 | [ICET](https://www.myhuiban.com/conference/3566) | - | - | - | 2027-05-14 | Chengdu, China |
| 2027-01-25 *(extended)* | [ICMRE](https://www.myhuiban.com/conference/4942) | - | - | - | 2027-03-03 | Grimstad, Norway |
| 2027-01-25 | [IEEE BigDataService](https://www.myhuiban.com/conference/1623) | - | - | - | 2027-06-08 | Oxford, UK |
| 2027-01-25 | [IEEE JCC](https://www.myhuiban.com/conference/3496) | C | - | - | 2027-06-08 | Oxford, UK |
| 2027-01-25 | [IWQoS](https://www.myhuiban.com/conference/302) | B | B | A2 | 2027-06-07 | Atlanta, Georgia, USA |
| 2027-01-25 | [MDM](https://www.myhuiban.com/conference/152) | C | B | A2 | 2027-06-28 | Hamilton, New Zealand |
| 2027-01-25 | [Spower](https://www.myhuiban.com/conference/6021) | - | - | - | 2027-03-26 | Fuzhou, China |
| 2027-01-26 | [IVPAI](https://www.myhuiban.com/conference/2676) | - | - | - | 2027-05-09 | Singapore |
| 2027-01-26 | [PCS](https://www.myhuiban.com/conference/4666) | - | C | - | 2027-06-07 | Mexico City, Mexico |
| 2027-01-26 | [SMAM](https://www.myhuiban.com/conference/5027) | - | - | - | 2027-05-12 | Kuala Lumpur, Malaysia |
| 2027-01-28 | [CHIWORK](https://www.myhuiban.com/conference/5745) | - | - | - | 2027-06-22 | Aalborg, Denmark |
| 2027-01-28 | [COORDINATION](https://www.myhuiban.com/conference/252) | - | C | - | 2027-06-14 | Augsburg, Germany |
| 2027-01-28 | [CSF](https://www.myhuiban.com/conference/297) | B | A | - | 2027-07-26 | Tokyo, Japan |
| 2027-01-28 | [DAIS](https://www.myhuiban.com/conference/247) | - | C | B2 | 2027-06-14 | Augsburg, Germany |
| 2027-01-28 | [DisCoTec](https://www.myhuiban.com/conference/1632) | - | - | - | 2027-06-14 | Augsburg, Germany |
| 2027-01-28 | [EAI BICT](https://www.myhuiban.com/conference/1100) | - | - | - | 2027-07-06 | Shanghai, China |
| 2027-01-28 | [FORTE](https://www.myhuiban.com/conference/251) | C | C | B1 | 2027-06-14 | Augsburg, Germany |
| 2027-01-28 | [HCW](https://www.myhuiban.com/conference/5667) | - | C | - | 2027-06-01 | Seattle, Washington, USA |
| 2027-01-28 | [ICAIL](https://www.myhuiban.com/conference/5671) | - | C | - | 2027-07-05 | Vienna, Austria |
| 2027-01-28 | [SIGGRAPH](https://www.myhuiban.com/conference/270) | A | A* | - | 2027-08-08 | Anaheim, California, USA |
| 2027-01-29 | [COLT](https://www.myhuiban.com/conference/415) | B | A* | A2 | 2027-06-28 | Tokyo, Japan |
| 2027-01-29 | [WHC](https://www.myhuiban.com/conference/4051) | C | - | - | 2027-07-12 | Boston, Massachusetts, USA |
| 2027-01-30 *(extended)* | [AAIEE](https://www.myhuiban.com/conference/4936) | - | - | - | 2027-04-23 | Guangzhou, China |
| 2027-01-30 | [ASSETech](https://www.myhuiban.com/conference/5965) | - | - | - | 2027-06-11 | Hanoi, Vietnam |
| 2027-01-30 | [BDCI](https://www.myhuiban.com/conference/5230) | - | - | - | 2027-06-25 | Seoul, South Korea |
| 2027-01-30 | [CCRIS](https://www.myhuiban.com/conference/3778) | - | - | - | 2027-08-20 | Wuxi, China |
| 2027-01-30 | [CSIT](https://www.myhuiban.com/conference/1059) | - | - | - | 2027-07-17 | London, UK |
| 2027-01-30 | [CVIT](https://www.myhuiban.com/conference/4830) | - | - | - | 2027-06-16 | Rome, Italy |
| 2027-01-30 *(extended)* | [ICCTech](https://www.myhuiban.com/conference/4940) | - | - | - | 2027-05-14 | Beijing, China |
| 2027-01-30 | [ICECCS''](https://www.myhuiban.com/conference/5401) | - | - | - | 2027-07-23 | Chengdu, China |
| 2027-01-30 | [ICECT](https://www.myhuiban.com/conference/3318) | - | - | - | 2027-06-25 | Seoul, South Korea |
| 2027-01-30 *(extended)* | [ICEIT](https://www.myhuiban.com/conference/1391) | - | - | B5 | 2027-03-26 | Chongqing, China |
| 2027-01-30 | [ICEMCSI](https://www.myhuiban.com/conference/5963) | - | - | - | 2027-06-17 | Bengaluru, India |
| 2027-01-30 | [ICFCC](https://www.myhuiban.com/conference/1611) | - | - | - | 2027-06-25 | Seoul, South Korea |
| 2027-01-30 | [ICITS](https://www.myhuiban.com/conference/2490) | - | - | - | 2027-06-25 | Seoul, South Korea |
| 2027-01-30 | [ICSLT](https://www.myhuiban.com/conference/5013) | - | - | - | 2027-06-16 | Rome, Italy |
| 2027-01-30 | [ICWR](https://www.myhuiban.com/conference/5354) | - | - | - | 2027-04-21 | Tehran, Iran |
| 2027-01-30 | [IPDCA](https://www.myhuiban.com/conference/3499) | - | - | - | 2027-07-17 | London, UK |
| 2027-01-30 | [IPPR](https://www.myhuiban.com/conference/3501) | - | - | - | 2027-07-17 | London, UK |
| 2027-01-30 | [SOENG](https://www.myhuiban.com/conference/3502) | - | - | - | 2027-07-17 | London, UK |
| 2027-01-30 | [SPTM](https://www.myhuiban.com/conference/3498) | - | - | - | 2027-07-17 | London, UK |
| 2027-01-30 | [WASA](https://www.myhuiban.com/conference/1695) | C | - | - | 2027-06-05 | Shenyang, China |
| 2027-01-30 | [WCSE'](https://www.myhuiban.com/conference/3568) | - | - | - | 2027-06-25 | Seoul, South Korea |
| 2027-01-31 | [AIME](https://www.myhuiban.com/conference/2395) | - | B | - | 2027-07-05 | Amsterdam, the Netherlands |
| 2027-01-31 | [BlockSys](https://www.myhuiban.com/conference/3337) | C | - | - | 2027-04-16 | Guangzhou, China |
| 2027-01-31 | [CE2CT](https://www.myhuiban.com/conference/4984) | - | - | - | 2027-07-02 | Nainital, India |
| 2027-01-31 | [CHASE](https://www.myhuiban.com/conference/2143) | - | - | - | 2027-08-01 | Chapel Hill, North Carolina, USA |
| 2027-01-31 | [COMPSAC](https://www.myhuiban.com/conference/179) | C | B | A2 | 2027-07-13 | Tokyo, Japan |
| 2027-01-31 | [DASC'](https://www.myhuiban.com/conference/865) | - | - | - | 2027-09-12 | Belfast, UK |
| 2027-01-31 | [HORA](https://www.myhuiban.com/conference/4394) | - | - | - | 2027-05-20 | Ankara, Turkey |
| 2027-01-31 | [I4CS](https://www.myhuiban.com/conference/5670) | - | C | - | 2027-06-14 | Ingolstadt, Germany |
| 2027-01-31 | [ICCAD'](https://www.myhuiban.com/conference/2438) | - | - | - | 2027-07-06 | Paris, France |
| 2027-01-31 | [ICCRAIDS](https://www.myhuiban.com/conference/5833) | - | - | - | 2027-04-10 | Kanazawa, Japan |
| 2027-01-31 | [ICEECST](https://www.myhuiban.com/conference/5897) | - | - | - | 2027-03-17 | Bali, Indonesia |
| 2027-01-31 | [ICHORA](https://www.myhuiban.com/conference/4899) | - | - | - | 2027-05-20 | Ankara, Turkiye |
| 2027-01-31 | [ICMELT](https://www.myhuiban.com/conference/5971) | - | - | - | 2027-03-17 | Bali, Indonesia |
| 2027-01-31 | [ICMR](https://www.myhuiban.com/conference/616) | B | B | A2 | 2027-06-07 | Singapore |
| 2027-01-31 | [ICSEAMS](https://www.myhuiban.com/conference/5962) | - | - | - | 2027-06-17 | Bangalore, India |
| 2027-01-31 | [IE2C](https://www.myhuiban.com/conference/5330) | - | - | - | 2027-07-24 | Kuala Lumpur, Malaysia |
| 2027-01-31 | [IESES](https://www.myhuiban.com/conference/5940) | - | - | - | 2027-07-21 | Guimaraes, Portugal |
| 2027-01-31 | [IJCNN](https://www.myhuiban.com/conference/428) | C | B | A2 | 2027-06-14 | Cape Town, South Africa |
| 2027-01-31 | [IPFA](https://www.myhuiban.com/conference/6041) | - | - | - | 2027-07-20 | Suzhou, China |
| 2027-01-31 | [ISDFS](https://www.myhuiban.com/conference/2546) | - | - | - | 2027-03-25 | San Jose, California, USA |
| 2027-01-31 | [MSCC](https://www.myhuiban.com/conference/6043) | - | - | - | 2027-04-27 | Tetuan-Martil, Morocco |
| 2027-01-31 | [NordPac](https://www.myhuiban.com/conference/4743) | - | - | - | 2027-06-08 | Tonsberg, Norway |
| 2027-01-31 | [SPACE](https://www.myhuiban.com/conference/5342) | - | - | - | 2027-07-05 | Singapore |
| 2027-01-31 | [SPM](https://www.myhuiban.com/conference/273) | B | C | - | 2027-06-21 | Singapore |
| 2027-01-31 | [SampTA](https://www.myhuiban.com/conference/5932) | - | - | - | 2027-07-26 | Utrecht, The Netherlands |
| 2027-01-31 | [WG](https://www.myhuiban.com/conference/1002) | - | B | B1 | 2027-06-15 | Schloss Schney, Germany |
| 2027-01-31 | [xCoAx](https://www.myhuiban.com/conference/2985) | - | - | - | 2027-07-07 | Evora, Portugal |
| 2027-02-01 | [AEET](https://www.myhuiban.com/conference/5489) | - | - | - | 2027-08-27 | Taiyuan, China |
| 2027-02-01 | [BSC](https://www.myhuiban.com/conference/4040) | - | - | - | 2027-06-06 | Edmonton, Alberta, Canada |
| 2027-02-01 | [BigDataSecurity](https://www.myhuiban.com/conference/1657) | - | - | - | 2027-05-28 | Shanghai, China |
| 2027-02-01 | [COBEM](https://www.myhuiban.com/conference/3124) | - | - | - | 2027-12-06 | Sao Paulo, Brazil |
| 2027-02-01 | [CogSci](https://www.myhuiban.com/conference/422) | B | B | B2 | 2027-07-28 | Bilbao, Spain |
| 2027-02-01 | [HPSC](https://www.myhuiban.com/conference/1715) | - | - | - | 2027-05-28 | Shanghai, China |
| 2027-02-01 | [HotOS](https://www.myhuiban.com/conference/346) | B | A | A2 | 2027-05-24 | Burghausen, Bavaria, Germany |
| 2027-02-01 | [ICAS](https://www.myhuiban.com/conference/1174) | - | - | B2 | 2027-05-23 | Venice, Italy |
| 2027-02-01 | [ICCCI'](https://www.myhuiban.com/conference/1520) | - | B | - | 2027-09-15 | Cadiz, Spain |
| 2027-02-01 | [ICCGI](https://www.myhuiban.com/conference/1206) | - | - | - | 2027-05-23 | Venice, Italy |
| 2027-02-01 | [ICNS](https://www.myhuiban.com/conference/709) | - | - | B3 | 2027-05-23 | Venice, Italy |
| 2027-02-01 | [ICPCSN](https://www.myhuiban.com/conference/5378) | - | - | - | 2027-04-28 | Salem, India |
| 2027-02-01 | [ICSP''](https://www.myhuiban.com/conference/4067) | - | - | - | 2027-03-26 | Chongqing, China |
| 2027-02-01 | [ICWMC](https://www.myhuiban.com/conference/451) | - | - | B3 | 2027-05-23 | Venice, Italy |
| 2027-02-01 | [IDS](https://www.myhuiban.com/conference/1815) | - | - | - | 2027-05-28 | Shanghai, China |
| 2027-02-01 | [IEEE AITest](https://www.myhuiban.com/conference/3043) | - | - | - | 2027-06-08 | Oxford, UK |
| 2027-02-01 | [IEEE DAPPS](https://www.myhuiban.com/conference/2932) | - | - | - | 2027-06-08 | Oxford, UK |
| 2027-02-01 | [IEEE IMC](https://www.myhuiban.com/conference/1112) | - | - | - | 2027-06-08 | Oxford, UK |
| 2027-02-01 | [IEEE SOSE](https://www.myhuiban.com/conference/377) | - | - | B2 | 2027-06-08 | Oxford, UK |
| 2027-02-01 | [INTERACT](https://www.myhuiban.com/conference/1491) | C | B | B1 | 2027-08-23 | Tallinn, Estonia |
| 2027-02-01 | [ISCC](https://www.myhuiban.com/conference/308) | C | C | A2 | 2027-06-22 | Argostoli, Kefalonia, Greece |
| 2027-02-01 | [MED](https://www.myhuiban.com/conference/3046) | - | - | - | 2027-06-07 | Pula, Croatia |
| 2027-02-01 | [NEWCAS](https://www.myhuiban.com/conference/4750) | - | - | - | 2027-06-20 | Cork, Ireland |
| 2027-02-01 | [SmartCloud](https://www.myhuiban.com/conference/1950) | - | - | - | 2027-05-28 | Shanghai, China |
| 2027-02-01 | [VTC](https://www.myhuiban.com/conference/609) | - | B | A1 | 2027-09-27 | Osaka, Japan |
| 2027-02-01 | [WAW](https://www.myhuiban.com/conference/5635) | - | C | - | 2027-06-28 | Sophia Antipolis, France |
| 2027-02-01 | [WISE'](https://www.myhuiban.com/conference/5970) | - | - | - | 2027-06-14 | Linkoping, Sweden |
| 2027-02-02 | [AAME'](https://www.myhuiban.com/conference/4385) | - | - | - | 2027-04-02 | Nanchang, China |
| 2027-02-02 | [CSR'](https://www.myhuiban.com/conference/4022) | - | - | - | 2027-07-27 | Valletta, Malta |
| 2027-02-02 | [PODC](https://www.myhuiban.com/conference/362) | B | A* | A1 | 2027-06-21 | Reykjavik, Iceland |
| 2027-02-02 | [SIGCOMM](https://www.myhuiban.com/conference/301) | A | A* | A1 | 2027-08-08 | Bangkok, Thailand |
| 2027-02-03 | [IS-ESE](https://www.myhuiban.com/conference/5080) | - | - | - | 2027-03-27 | Changsha, China |
| 2027-02-04 | [CASAXR](https://www.myhuiban.com/conference/288) | C | - | B3 | 2027-06-04 | Xi an, China |
| 2027-02-04 | [CFEEE](https://www.myhuiban.com/conference/3424) | - | - | - | 2027-08-13 | to be updated |
| 2027-02-04 | [EC](https://www.myhuiban.com/conference/470) | - | A* | A1 | 2027-07-12 | Chicago, Illinois, USA |
| 2027-02-04 | [i3D](https://www.myhuiban.com/conference/280) | B | B | A2 | 2027-05-15 | to be updated |
| 2027-02-05 | [AIS''](https://www.myhuiban.com/conference/5412) | - | - | - | 2027-07-17 | Funchal, Madeira |
| 2027-02-05 | [CCC](https://www.myhuiban.com/conference/384) | B | A | B1 | 2027-07-19 | Seattle, Washington, USA |
| 2027-02-05 | [COOL Chips](https://www.myhuiban.com/conference/3130) | - | - | - | 2027-04-14 | Tokyo, Japan |
| 2027-02-05 *(extended)* | [CSTE](https://www.myhuiban.com/conference/4933) | - | - | - | 2027-04-09 | Wuhan, China |
| 2027-02-05 | [ELDL](https://www.myhuiban.com/conference/3116) | - | - | - | 2027-07-17 | Funchal, Madeira |
| 2027-02-05 | [GET](https://www.myhuiban.com/conference/3102) | - | - | - | 2027-07-17 | Funchal, Madeira |
| 2027-02-05 | [GI](https://www.myhuiban.com/conference/284) | C | B | A2 | 2027-06-15 | Winnipeg, Manitoba, Canada |
| 2027-02-05 *(extended)* | [ICAIE'](https://www.myhuiban.com/conference/4180) | - | - | - | 2027-05-28 | Bangkok, Thailand |
| 2027-02-05 | [ICCS](https://www.myhuiban.com/conference/185) | - | - | A2 | 2027-07-12 | Krakow, Poland |
| 2027-02-05 | [ICEME](https://www.myhuiban.com/conference/3994) | - | - | - | 2027-07-09 | Beijing, China |
| 2027-02-05 | [ICIEI](https://www.myhuiban.com/conference/2506) | - | - | - | 2027-07-11 | Paris, France |
| 2027-02-05 | [ICISPP](https://www.myhuiban.com/conference/5221) | - | - | - | 2027-07-16 | Nantong, China |
| 2027-02-05 | [ICSIP](https://www.myhuiban.com/conference/2187) | - | - | - | 2027-07-16 | Nantong, China |
| 2027-02-05 | [MLMI](https://www.myhuiban.com/conference/3145) | - | - | - | 2027-07-16 | Tokyo, Japan |
| 2027-02-05 | [NSREC](https://www.myhuiban.com/conference/5337) | - | - | - | 2027-07-19 | Atlanta, Georgia, USA |
| 2027-02-05 | [RC](https://www.myhuiban.com/conference/5626) | - | C | - | 2027-07-08 | Nancy, France |
| 2027-02-05 *(extended)* | [WCCCT](https://www.myhuiban.com/conference/3451) | - | - | - | 2027-04-16 | Chengdu, China |
| 2027-02-06 | [CRIS](https://www.myhuiban.com/conference/3527) | - | - | - | 2027-06-19 | Sydney, Australia |
| 2027-02-06 | [CYBI](https://www.myhuiban.com/conference/3522) | - | - | - | 2027-06-19 | Sydney, Australia |
| 2027-02-06 | [CoSIT'](https://www.myhuiban.com/conference/2991) | - | - | - | 2027-06-19 | Sydney, Australia |
| 2027-02-06 | [EUSIPCO](https://www.myhuiban.com/conference/841) | - | - | B1 | 2027-08-30 | Darmstadt, Germany |
| 2027-02-06 | [SEC'''](https://www.myhuiban.com/conference/3528) | - | - | - | 2027-06-19 | Sydney, Australia |
| 2027-02-06 | [SIGL](https://www.myhuiban.com/conference/3526) | - | - | - | 2027-06-19 | Sydney, Australia |
| 2027-02-07 | [ICCEA'](https://www.myhuiban.com/conference/5156) | - | - | - | 2027-04-23 | Dalian, China |
| 2027-02-08 | [AEiC](https://www.myhuiban.com/conference/3989) | - | - | - | 2027-06-08 | Berlin, Germany |
| 2027-02-08 | [EIBDCT](https://www.myhuiban.com/conference/4508) | - | - | - | 2027-04-23 | Yichang, China |
| 2027-02-08 | [EuroPLoP](https://www.myhuiban.com/conference/2529) | - | - | - | 2027-07-07 | Kloster Irsee, Germany |
| 2027-02-08 | [HARCT](https://www.myhuiban.com/conference/5050) | - | - | - | 2027-04-09 | Wuhu, China |
| 2027-02-08 | [ICWE](https://www.myhuiban.com/conference/124) | C | B | B1 | 2027-06-15 | Izola, Slovenia |
| 2027-02-08 | [ISCCN](https://www.myhuiban.com/conference/4389) | - | - | - | 2027-04-23 | Chongqing, China |
| 2027-02-08 | [ITP](https://www.myhuiban.com/conference/2415) | - | B | - | 2027-08-02 | Glasgow, UK |
| 2027-02-08 | [IWOCA](https://www.myhuiban.com/conference/992) | - | C | - | 2027-06-21 | Prague, Czech Republic |
| 2027-02-09 | [ICSSCNA](https://www.myhuiban.com/conference/5375) | - | - | - | 2027-05-06 | Eluru, India |
| 2027-02-09 | [Interspeech](https://www.myhuiban.com/conference/1852) | B | A | - | 2027-08-29 | Sao Paulo, Brazil |
| 2027-02-10 | [AIR'](https://www.myhuiban.com/conference/4869) | - | - | - | 2027-06-09 | Marrakesh, Morocco |
| 2027-02-10 | [AMLDS](https://www.myhuiban.com/conference/4821) | - | - | - | 2027-07-16 | Fukushima, Japan |
| 2027-02-10 | [BAIQC](https://www.myhuiban.com/conference/4843) | - | - | - | 2027-06-09 | Bursa, Turkiye |
| 2027-02-10 | [EEISS](https://www.myhuiban.com/conference/4690) | - | - | - | 2027-04-23 | Nanjing, China |
| 2027-02-10 | [ICCSN](https://www.myhuiban.com/conference/118) | - | - | - | 2027-07-09 | Chengdu, China |
| 2027-02-10 | [IC_ASET](https://www.myhuiban.com/conference/4215) | - | - | - | 2027-04-29 | Hammamet, Tunisia |
| 2027-02-10 | [IQICSA](https://www.myhuiban.com/conference/5916) | - | - | - | 2027-09-24 | Pune, India |
| 2027-02-10 | [ISIH](https://www.myhuiban.com/conference/4870) | - | - | - | 2027-06-09 | Bursa, Turkiye |
| 2027-02-10 | [MobileHCI](https://www.myhuiban.com/conference/1173) | B | B | A2 | 2027-09-20 | Limassol, Cyprus |
| 2027-02-10 | [PRML](https://www.myhuiban.com/conference/4105) | - | - | - | 2027-07-29 | Phuket, Thailand |
| 2027-02-11 | [CRYPTO](https://www.myhuiban.com/conference/291) | A | A* | A1 | 2027-08-16 | Santa Barbara, California, USA |
| 2027-02-11 | [DIMVA](https://www.myhuiban.com/conference/963) | C | B | B1 | 2027-06-30 | Enschede, The Netherlands |
| 2027-02-11 | [ECOOP](https://www.myhuiban.com/conference/169) | B | A | A1 | 2027-06-28 | Turin, Italy |
| 2027-02-12 | [Canadian AI](https://www.myhuiban.com/conference/6007) | - | - | - | 2027-06-14 | Toronto, Ontario, Canada |
| 2027-02-12 | [ICCCN](https://www.myhuiban.com/conference/131) | C | B | B1 | 2027-07-12 | Rome, Italy |
| 2027-02-12 *(extended)* | [ICMWIA](https://www.myhuiban.com/conference/5801) | - | - | - | 2027-07-06 | Lisbon, Portugal |
| 2027-02-12 | [ICUFN](https://www.myhuiban.com/conference/911) | - | - | - | 2027-07-06 | Madrid, Spain |
| 2027-02-12 | [IoTML](https://www.myhuiban.com/conference/4268) | - | - | - | 2027-04-23 | Changsha, China |
| 2027-02-12 | [SACMAT](https://www.myhuiban.com/conference/365) | C | C | A1 | 2027-07-19 | Durham, UK |
| 2027-02-12 | [SIPAI](https://www.myhuiban.com/conference/5891) | - | - | - | 2027-02-26 | Xining, China |
| 2027-02-13 | [AIAAS](https://www.myhuiban.com/conference/5407) | - | - | - | 2027-04-03 | Linzhi, China |
| 2027-02-13 | [RoMoCo](https://www.myhuiban.com/conference/5950) | - | - | - | 2027-06-30 | Poznan, Poland |
| 2027-02-14 | [EUSFLAT](https://www.myhuiban.com/conference/5661) | - | C | - | 2027-09-13 | Bari, Italy |
| 2027-02-14 | [IFSA](https://www.myhuiban.com/conference/5662) | - | C | - | 2027-09-13 | Bari, Italy |
| 2027-02-15 | [ABZ](https://www.myhuiban.com/conference/595) | - | C | B2 | 2027-06-14 | Braga, Portugal |
| 2027-02-15 | [ATMAE](https://www.myhuiban.com/conference/5938) | - | - | - | 2027-07-16 | Da Nang, Vietnam |
| 2027-02-15 | [BalkanCom](https://www.myhuiban.com/conference/2560) | - | - | - | 2027-06-15 | Pristina, Kosovo |
| 2027-02-15 | [CADE](https://www.myhuiban.com/conference/458) | B | A | A2 | 2027-08-21 | Nijmegen, the Netherlands |
| 2027-02-15 | [CCGE](https://www.myhuiban.com/conference/5381) | - | - | - | 2027-05-07 | Pune, India |
| 2027-02-15 | [COMIT](https://www.myhuiban.com/conference/3768) | - | - | - | 2027-04-24 | Copenhagen, Denmark |
| 2027-02-15 | [EIT](https://www.myhuiban.com/conference/1367) | - | - | B4 | 2027-05-20 | Edwardsville, Illinois, USA |
| 2027-02-15 | [IC2ISC](https://www.myhuiban.com/conference/5914) | - | - | - | 2027-10-22 | Bali, Indonesia |
| 2027-02-15 | [ICCBDC](https://www.myhuiban.com/conference/3305) | - | - | - | 2027-06-24 | Madrid, Spain |
| 2027-02-15 | [ICGMRS](https://www.myhuiban.com/conference/4506) | - | - | - | 2027-04-16 | Suzhou, China |
| 2027-02-15 | [ICITL](https://www.myhuiban.com/conference/3329) | - | - | - | 2027-07-13 | Gijón, Spain |
| 2027-02-15 | [IH&MMSEC](https://www.myhuiban.com/conference/1171) | C | C | - | 2027-06-23 | Pittsburgh, Pennsylvania, USA |
| 2027-02-15 | [INFUS](https://www.myhuiban.com/conference/3039) | - | - | - | 2027-07-27 | Cappadocia, Turkey |
| 2027-02-15 | [IPEC'](https://www.myhuiban.com/conference/4494) | - | - | - | 2027-05-21 | Dalian, China |
| 2027-02-15 | [MLES](https://www.myhuiban.com/conference/5417) | - | - | - | 2027-04-23 | Wuhu, China |
| 2027-02-15 | [SAT](https://www.myhuiban.com/conference/1495) | B | A | B1 | 2027-07-05 | Barcelona, Spain |
| 2027-02-15 | [WSCG](https://www.myhuiban.com/conference/1186) | - | - | B1 | 2027-05-24 | Plzen, Czech Republic |
| 2027-02-15 | [WiSec](https://www.myhuiban.com/conference/586) | C | B | B1 | 2027-06-29 | Singapore |
| 2027-02-16 | [DEBS](https://www.myhuiban.com/conference/97) | - | - | B2 | 2027-06-29 | Galway, Ireland |
| 2027-02-17 | [ECKM](https://www.myhuiban.com/conference/3049) | - | - | - | 2027-09-09 | Poznan, Poland |
| 2027-02-18 | [ASTA](https://www.myhuiban.com/conference/5360) | - | - | - | 2027-04-23 | Dalian, China |
| 2027-02-18 | [ISMICT](https://www.myhuiban.com/conference/1802) | - | - | - | 2027-05-18 | Oulu, Finland |
| 2027-02-18 | [MSIS](https://www.myhuiban.com/conference/6030) | - | - | - | 2027-04-23 | Xiamen, China |
| 2027-02-19 | [CMSS](https://www.myhuiban.com/conference/5318) | - | - | - | 2027-05-25 | Shah Alam, Malaysia |
| 2027-02-19 | [KES AMSTA](https://www.myhuiban.com/conference/5695) | - | C | - | 2027-06-14 | Iasi, Romania |
| 2027-02-19 | [KES IDT](https://www.myhuiban.com/conference/5698) | - | C | - | 2027-06-14 | Iasi, Romania |
| 2027-02-19 *(extended)* | [RICAS](https://www.myhuiban.com/conference/5910) | - | - | - | 2027-03-19 | Chongqing, China |
| 2027-02-20 | [AICM](https://www.myhuiban.com/conference/5515) | - | - | - | 2027-06-18 | Hangzhou, China |
| 2027-02-20 | [AIET](https://www.myhuiban.com/conference/5007) | - | - | - | 2027-07-28 | Cologne, Germany |
| 2027-02-20 | [AIVR](https://www.myhuiban.com/conference/5019) | - | - | - | 2027-07-10 | Kobe, Japan |
| 2027-02-20 | [BSidesBud](https://www.myhuiban.com/conference/3063) | - | - | - | 2027-05-13 | Budapest, Hungary |
| 2027-02-20 *(extended)* | [CIPCV](https://www.myhuiban.com/conference/4489) | - | - | - | 2027-08-20 | Shanghai, China |
| 2027-02-20 | [CNCIT](https://www.myhuiban.com/conference/4308) | - | - | - | 2027-05-21 | Guangzhou, China |
| 2027-02-20 | [CRV](https://www.myhuiban.com/conference/523) | - | - | - | 2027-06-14 | Toronto, Ontario, Canada |
| 2027-02-20 | [FLICS](https://www.myhuiban.com/conference/5186) | - | - | - | 2027-06-14 | Napoli, Italy |
| 2027-02-20 | [HAXD](https://www.myhuiban.com/conference/5215) | - | - | - | 2027-06-14 | Naples, Italy |
| 2027-02-20 | [ICAIGC](https://www.myhuiban.com/conference/5887) | - | - | - | 2027-08-14 | Melaka, Malaysia |
| 2027-02-20 | [ICBET](https://www.myhuiban.com/conference/5433) | - | - | - | 2027-08-20 | Tokyo, Japan |
| 2027-02-20 | [ICCCI](https://www.myhuiban.com/conference/1858) | - | - | - | 2027-06-25 | Tokyo, Japan |
| 2027-02-20 | [ICFET](https://www.myhuiban.com/conference/5045) | - | - | - | 2027-06-17 | Tokyo, Japan |
| 2027-02-20 | [ICIPMC](https://www.myhuiban.com/conference/5517) | - | - | - | 2027-08-13 | Guiyang, China |
| 2027-02-20 | [ICISPC](https://www.myhuiban.com/conference/2174) | - | - | - | 2027-07-10 | Kobe, Japan |
| 2027-02-20 | [ICNST](https://www.myhuiban.com/conference/2639) | - | - | - | 2027-07-13 | Singapore |
| 2027-02-20 | [ICSIS](https://www.myhuiban.com/conference/5436) | - | - | - | 2027-06-14 | Napoli, Italy |
| 2027-02-20 | [ICTS4eHealth](https://www.myhuiban.com/conference/4116) | - | - | - | 2027-06-22 | Argostoli, Kefalonia, Greece |
| 2027-02-20 | [ISAC](https://www.myhuiban.com/conference/5383) | - | - | - | 2027-03-19 | Xi an, China |
| 2027-02-20 | [PMI](https://www.myhuiban.com/conference/2249) | - | - | - | 2027-04-23 | Datong, China |
| 2027-02-20 | [RSAE](https://www.myhuiban.com/conference/4923) | - | - | - | 2027-07-08 | Bangkok, Thailand |
| 2027-02-20 | [SPISCS](https://www.myhuiban.com/conference/4309) | - | - | - | 2027-05-21 | Guangzhou, China |
| 2027-02-20 | [SPML](https://www.myhuiban.com/conference/2854) | - | - | - | 2027-07-09 | Xi an, China |
| 2027-02-20 | [WSAI](https://www.myhuiban.com/conference/4071) | - | - | - | 2027-07-16 | Haikou, China |
| 2027-02-21 | [AIRSA](https://www.myhuiban.com/conference/5410) | - | - | - | 2027-04-23 | Beijing, China |
| 2027-02-21 *(extended)* | [ICRPA](https://www.myhuiban.com/conference/5911) | - | - | - | 2027-03-19 | Chongqing, China |
| 2027-02-21 | [ITEA](https://www.myhuiban.com/conference/5026) | - | - | - | 2027-05-19 | Hong Kong, China |
| 2027-02-21 | [OECC](https://www.myhuiban.com/conference/4522) | - | - | - | 2027-07-04 | Taichung, Taiwan |
| 2027-02-22 | [ICCC](https://www.myhuiban.com/conference/5672) | - | C | - | 2027-06-21 | San Jose, California, USA |
| 2027-02-22 | [ICGT](https://www.myhuiban.com/conference/1679) | - | B | - | 2027-07-06 | Pisa, Italy |
| 2027-02-22 | [IDETC-CIE](https://www.myhuiban.com/conference/6000) | - | - | - | 2027-08-01 | Philadelphia, Pennsylvania, USA |
| 2027-02-22 | [MeETech](https://www.myhuiban.com/conference/5429) | - | - | - | 2027-04-23 | China |
| 2027-02-22 | [RE](https://www.myhuiban.com/conference/257) | B | A | A1 | 2027-08-23 | Milan, Italy |
| 2027-02-23 | [BPMDS](https://www.myhuiban.com/conference/238) | - | - | B3 | 2027-06-07 | Sevilla, Spain |
| 2027-02-24 | [ECSCW](https://www.myhuiban.com/conference/1178) | B | B | B1 | 2027-07-05 | Limassol, Cyprus |
| 2027-02-24 | [ICCSCT'](https://www.myhuiban.com/conference/4195) | - | - | - | 2027-04-09 | Amsterdam, the Netherlands |
| 2027-02-24 | [ISEDA](https://www.myhuiban.com/conference/5009) | - | - | - | 2027-05-21 | Beijing, China |
| 2027-02-25 | [ACEEE](https://www.myhuiban.com/conference/4299) | - | - | - | 2027-07-23 | Tianjin, China |
| 2027-02-25 | [CUI](https://www.myhuiban.com/conference/3684) | - | - | - | 2027-07-26 | Swansea, Wales, UK |
| 2027-02-25 | [CVMI](https://www.myhuiban.com/conference/4808) | - | - | - | 2027-06-17 | Chennai, India |
| 2027-02-25 | [ICFP](https://www.myhuiban.com/conference/165) | B | A | A2 | 2027-09-26 | Nijmegen, Netherlands |
| 2027-02-25 | [ICLL](https://www.myhuiban.com/conference/3026) | - | - | - | 2027-07-15 | Fukuoka, Japan |
| 2027-02-25 | [ICMAE](https://www.myhuiban.com/conference/2484) | - | - | - | 2027-07-21 | Athens, Greece |
| 2027-02-25 | [ICPET'](https://www.myhuiban.com/conference/4775) | - | - | - | 2027-07-16 | Changsha, China |
| 2027-02-25 | [MASAC](https://www.myhuiban.com/conference/5947) | - | - | - | 2027-07-09 | Kuala Lumpur, Malaysia |
| 2027-02-26 | [BCD](https://www.myhuiban.com/conference/3633) | - | - | - | 2027-05-26 | Las Vegas, Nevada, USA |
| 2027-02-26 | [CSEE&T](https://www.myhuiban.com/conference/942) | - | C | B2 | 2027-07-08 | Limassol, Cyprus |
| 2027-02-26 | [DSCC'](https://www.myhuiban.com/conference/4093) | - | - | - | 2027-05-07 | Chengdu, China |
| 2027-02-26 | [ECMFA](https://www.myhuiban.com/conference/181) | - | B | - | 2027-07-06 | Pisa, Italy |
| 2027-02-26 | [ECRTS](https://www.myhuiban.com/conference/593) | - | B | A2 | 2027-07-13 | Prague, Czech Republic |
| 2027-02-26 | [EMMSAD](https://www.myhuiban.com/conference/5653) | - | C | - | 2027-06-07 | Sevilla, Spain |
| 2027-02-26 | [IC-CFAI](https://www.myhuiban.com/conference/6051) | - | - | - | 2027-02-27 | Jinan, China |
| 2027-02-26 | [ISPDC](https://www.myhuiban.com/conference/787) | - | C | B2 | 2027-07-07 | Limassol, Cyprus |
| 2027-02-26 | [MeditCom](https://www.myhuiban.com/conference/4041) | - | - | - | 2027-07-05 | Tunis, Tunisia |
| 2027-02-26 | [UAI](https://www.myhuiban.com/conference/416) | B | A | A1 | 2027-08-17 | Toronto, Ontario, Canada |
| 2027-02-27 | [QoMEX](https://www.myhuiban.com/conference/824) | - | B | - | 2027-07-06 | Shanghai, China |
| 2027-02-28 | [3CVIP](https://www.myhuiban.com/conference/4273) | - | - | - | 2027-05-28 | Shanghai, China |
| 2027-02-28 | [BioSensors](https://www.myhuiban.com/conference/5323) | - | - | - | 2027-07-25 | Prague, Czech Republic |
| 2027-02-28 *(extended)* | [CDIVP](https://www.myhuiban.com/conference/3940) | - | - | - | 2027-03-26 | Shanghai, China |
| 2027-02-28 | [CGI-AI](https://www.myhuiban.com/conference/281) | C | C | B1 | 2027-07-05 | Cairns, Australia |
| 2027-02-28 | [CPSIoT](https://www.myhuiban.com/conference/4062) | - | - | - | 2027-06-08 | Budva, Montenegro |
| 2027-02-28 | [CTML](https://www.myhuiban.com/conference/5513) | - | - | - | 2027-08-13 | Rio de Janeiro, Brazil |
| 2027-02-28 *(extended)* | [EECT'](https://www.myhuiban.com/conference/3939) | - | - | - | 2027-03-26 | Shanghai, China |
| 2027-02-28 | [EURO](https://www.myhuiban.com/conference/5656) | - | C | - | 2027-07-11 | Athens, Greece |
| 2027-02-28 | [FMLDS](https://www.myhuiban.com/conference/4904) | - | - | - | 2027-07-12 | Darmstadt, Germany |
| 2027-02-28 | [ICDAR](https://www.myhuiban.com/conference/432) | C | A | A2 | 2027-08-18 | Kuala Lumpur, Malaysia |
| 2027-02-28 | [ICETICT](https://www.myhuiban.com/conference/5939) | - | - | - | 2027-07-16 | Odisha, India |
| 2027-02-28 | [ICICR](https://www.myhuiban.com/conference/5964) | - | - | - | 2027-06-11 | Wuhan, China |
| 2027-02-28 | [IEEE CEC](https://www.myhuiban.com/conference/434) | C | B | - | 2027-07-25 | Edinburgh, UK |
| 2027-02-28 | [ISCTIS](https://www.myhuiban.com/conference/4586) | - | - | - | 2027-05-21 | Xi an, China |
| 2027-02-28 | [MICCIS](https://www.myhuiban.com/conference/4525) | - | - | - | 2027-04-10 | Xiamen, China |
| 2027-02-28 | [PETS](https://www.myhuiban.com/conference/589) | C | A | - | 2027-07-19 | Delft, The Netherlands |
| 2027-02-28 | [PowerTech](https://www.myhuiban.com/conference/5902) | - | - | - | 2027-09-05 | Bruges, Belgium |
| 2027-02-28 | [SCECS](https://www.myhuiban.com/conference/5006) | - | - | - | 2027-05-14 | Nanjing, China |
| 2027-03-01 | [ACII](https://www.myhuiban.com/conference/769) | - | B | B1 | 2027-09-01 | Dublin, Ireland |
| 2027-03-01 | [ACISP](https://www.myhuiban.com/conference/366) | C | B | - | 2027-07-07 | Melbourne, Australia |
| 2027-03-01 *(extended)* | [BDEE](https://www.myhuiban.com/conference/3983) | - | - | - | 2027-04-16 | Zhengzhou, China |
| 2027-03-01 | [CASE](https://www.myhuiban.com/conference/3072) | - | - | - | 2027-08-23 | Linz, Austria |
| 2027-03-01 | [CNSSE](https://www.myhuiban.com/conference/4006) | - | - | - | 2027-05-14 | Zhengzhou, China |
| 2027-03-01 | [CoG](https://www.myhuiban.com/conference/5310) | - | C | - | 2027-08-02 | Fukushima, Japan |
| 2027-03-01 | [ETFG](https://www.myhuiban.com/conference/5908) | - | - | - | 2027-12-05 | Wollongong, Australia |
| 2027-03-01 | [GACLM](https://www.myhuiban.com/conference/5063) | - | - | - | 2027-06-22 | Bucharest, Romania |
| 2027-03-01 | [I2CACIS](https://www.myhuiban.com/conference/5373) | - | - | - | 2027-06-25 | Le Meridien Putrajaya, Malaysia |
| 2027-03-01 | [IARCE](https://www.myhuiban.com/conference/2115) | - | - | - | 2027-09-03 | to be updated |
| 2027-03-01 | [IC-IDC](https://www.myhuiban.com/conference/5890) | - | - | - | 2027-05-14 | Wuhan, China |
| 2027-03-01 | [ICCBD](https://www.myhuiban.com/conference/3608) | - | - | - | 2027-09-10 | Chongqing, China |
| 2027-03-01 *(extended)* | [ICCCS'''](https://www.myhuiban.com/conference/3442) | - | - | - | 2027-04-16 | Shenzhen, China |
| 2027-03-01 | [ICDL](https://www.myhuiban.com/conference/4030) | - | - | - | 2027-09-21 | Unicamp, Campinas, Brazil |
| 2027-03-01 | [ICEIB](https://www.myhuiban.com/conference/4216) | - | - | - | 2027-04-23 | New Taipei, Taiwan |
| 2027-03-01 | [ICMSN](https://www.myhuiban.com/conference/3081) | - | - | - | 2027-07-20 | Bristol, UK |
| 2027-03-01 | [ICPR](https://www.myhuiban.com/conference/441) | C | B | A1 | 2027-10-04 | Online |
| 2027-03-01 | [ICSC'''](https://www.myhuiban.com/conference/4654) | - | - | - | 2027-06-22 | Bucharest, Romania |
| 2027-03-01 | [ITSC](https://www.myhuiban.com/conference/853) | - | - | B1 | 2027-09-21 | Boston, Massachusetts, USA |
| 2027-03-01 | [LORI](https://www.myhuiban.com/conference/4538) | - | - | - | 2027-10-23 | Chengdu, China |
| 2027-03-01 | [RCAE](https://www.myhuiban.com/conference/4852) | - | - | - | 2027-07-16 | Yinchuan, China |
| 2027-03-01 | [RQD](https://www.myhuiban.com/conference/2986) | - | - | - | 2027-08-04 | Vancouver, British Columbia, Canada |
| 2027-03-01 | [Rev-AI](https://www.myhuiban.com/conference/5419) | - | - | - | 2027-06-22 | Bucharest, Romania |
| 2027-03-01 | [SMI](https://www.myhuiban.com/conference/283) | C | - | A2 | 2027-06-21 | Singapore |
| 2027-03-01 | [VLDB](https://www.myhuiban.com/conference/134) | A | A* | - | 2027-08-23 | Athens, Greece |
| 2027-03-01 | [WF-IoT](https://www.myhuiban.com/conference/1406) | - | - | - | 2027-07-26 | Calgary, Alberta, Canada |
| 2027-03-01 | [i-ETC](https://www.myhuiban.com/conference/5385) | - | - | - | 2027-05-18 | Logan, Utah, USA |
| 2027-03-02 | [ICCPA](https://www.myhuiban.com/conference/4439) | - | - | - | 2027-03-26 | Dalian, China |
| 2027-03-02 | [WOOT](https://www.myhuiban.com/conference/3716) | - | - | - | 2027-08-09 | Denver, Colorado, USA |
| 2027-03-03 | [CLOUD](https://www.myhuiban.com/conference/234) | - | - | - | 2027-07-05 | Abu Dhabi, UAE |
| 2027-03-03 | [EDGE](https://www.myhuiban.com/conference/2357) | - | - | - | 2027-07-05 | Abu Dhabi, UAE |
| 2027-03-03 | [ICDH'](https://www.myhuiban.com/conference/4288) | - | - | - | 2027-07-05 | Abu Dhabi, UAE |
| 2027-03-03 | [ICWS](https://www.myhuiban.com/conference/233) | B | A | A1 | 2027-07-05 | Abu Dhabi, UAE |
| 2027-03-03 | [IEEE SSE](https://www.myhuiban.com/conference/4767) | C | B | - | 2027-07-05 | Abu Dhabi, UAE |
| 2027-03-03 | [QSW](https://www.myhuiban.com/conference/4348) | - | - | - | 2027-07-05 | Abu Dhabi, UAE |
| 2027-03-03 | [SERVICES](https://www.myhuiban.com/conference/127) | - | B | B2 | 2027-07-05 | Abu Dhabi, UAE |
| 2027-03-04 | [ARES](https://www.myhuiban.com/conference/126) | - | B | B1 | 2027-08-24 | Venice, Italy |
| 2027-03-04 | [ECIE](https://www.myhuiban.com/conference/5384) | - | - | - | 2027-05-21 | Nanjing, China |
| 2027-03-05 | [ACCC](https://www.myhuiban.com/conference/3792) | - | - | - | 2027-08-05 | Nagoya, Japan |
| 2027-03-05 *(extended)* | [CIBDA](https://www.myhuiban.com/conference/4765) | - | - | - | 2027-03-19 | Wuhan, China |
| 2027-03-05 | [DEON](https://www.myhuiban.com/conference/5869) | - | - | - | 2027-06-29 | Hangzhou, China |
| 2027-03-05 | [ECML-PKDD](https://www.myhuiban.com/conference/144) | B | A | A2 | 2027-08-30 | Eindhoven, the Netherlands |
| 2027-03-05 | [IC-IVSC](https://www.myhuiban.com/conference/5976) | - | - | - | 2027-03-12 | Xiamen, China |
| 2027-03-05 | [ICARII](https://www.myhuiban.com/conference/5535) | - | - | - | 2027-05-21 | Wuhan, China |
| 2027-03-05 | [ICCIA](https://www.myhuiban.com/conference/2245) | - | - | - | 2027-08-14 | Sapporo, Japan |
| 2027-03-05 | [ICCIA'](https://www.myhuiban.com/conference/4170) | - | - | - | 2027-08-14 | Sapporo, Japan |
| 2027-03-05 *(extended)* | [ICIAI](https://www.myhuiban.com/conference/3831) | - | - | - | 2027-04-26 | Bangkok, Thailand |
| 2027-03-05 | [ICIST''](https://www.myhuiban.com/conference/2507) | - | - | - | 2027-08-06 | Nanjing, China |
| 2027-03-05 | [ICPRE](https://www.myhuiban.com/conference/2273) | - | - | - | 2027-09-24 | Nanjing, China |
| 2027-03-05 | [ICSME](https://www.myhuiban.com/conference/173) | B | A | A2 | 2027-09-07 | Toronto, Ontario, Canada |
| 2027-03-05 | [ICTCE](https://www.myhuiban.com/conference/2749) | - | - | - | 2027-07-31 | Chengdu, China |
| 2027-03-05 | [IEEE-NANO](https://www.myhuiban.com/conference/4336) | - | - | - | 2027-06-30 | Messina, Italy |
| 2027-03-05 *(extended)* | [ISMSI](https://www.myhuiban.com/conference/2909) | - | - | - | 2027-04-23 | Ho Chi Minh City, Vietnam |
| 2027-03-05 | [ITC](https://www.myhuiban.com/conference/1488) | B | A | A1 | 2027-10-10 | San Antonio, Texas, USA |
| 2027-03-05 | [MLET](https://www.myhuiban.com/conference/5930) | - | - | - | 2027-08-08 | Osaka, Japan |
| 2027-03-05 | [SEGE](https://www.myhuiban.com/conference/4007) | - | - | - | 2027-08-17 | Oshawa, Canada |
| 2027-03-06 | [ACAIB](https://www.myhuiban.com/conference/4323) | - | - | - | 2027-05-21 | Nanjing, China |
| 2027-03-07 | [ICAHN'](https://www.myhuiban.com/conference/5393) | - | - | - | 2027-05-21 | Guangzhou, China |
| 2027-03-07 | [RO-MAN](https://www.myhuiban.com/conference/2640) | - | B | - | 2027-08-23 | Waterloo, Ontario, Canada |
| 2027-03-08 | [CRSA](https://www.myhuiban.com/conference/4092) | - | - | - | 2027-04-16 | Xiamen, China |
| 2027-03-08 | [CompSysTech](https://www.myhuiban.com/conference/1521) | - | - | B3 | 2027-06-25 | Ruse, Bulgaria |
| 2027-03-08 | [ESREF](https://www.myhuiban.com/conference/5294) | - | - | - | 2027-10-18 | Toulouse, France |
| 2027-03-08 | [ESTS](https://www.myhuiban.com/conference/5927) | - | - | - | 2027-08-04 | Rosslyn, Virginia, USA |
| 2027-03-08 | [ISLPED](https://www.myhuiban.com/conference/559) | C | A | A1 | 2027-07-26 | Seoul, South Korea |
| 2027-03-08 | [ISMAR](https://www.myhuiban.com/conference/285) | B | A* | A2 | 2027-10-11 | Kobe, Japan |
| 2027-03-08 | [MWSCAS](https://www.myhuiban.com/conference/1669) | - | - | - | 2027-08-08 | Lafayette, Louisiana, USA |
| 2027-03-10 | [ACIRS](https://www.myhuiban.com/conference/2103) | - | - | - | 2027-07-23 | Hong Kong, China |
| 2027-03-10 *(extended)* | [ACPEE](https://www.myhuiban.com/conference/2597) | - | - | - | 2027-04-15 | Guangzhou, China |
| 2027-03-10 | [ASE](https://www.myhuiban.com/conference/168) | A | A* | A1 | 2027-10-24 | El Paso, Texas, USA |
| 2027-03-10 | [CCCE](https://www.myhuiban.com/conference/4927) | - | - | - | 2027-08-21 | Zagreb, Croatia |
| 2027-03-10 | [FiCloud](https://www.myhuiban.com/conference/1440) | - | - | - | 2027-08-16 | Prague, Czech Republic |
| 2027-03-10 | [ICACTE](https://www.myhuiban.com/conference/3146) | - | - | - | 2027-08-13 | Nanjing, China |
| 2027-03-10 | [ICCAAI](https://www.myhuiban.com/conference/5943) | - | - | - | 2027-07-16 | Bengaluru, India |
| 2027-03-10 | [ICIVC](https://www.myhuiban.com/conference/2156) | - | - | - | 2027-08-06 | Harbin, China |
| 2027-03-10 | [ICMCR](https://www.myhuiban.com/conference/5245) | - | - | - | 2027-08-05 | Jeju Island, South Korea |
| 2027-03-10 | [ICTLE](https://www.myhuiban.com/conference/5219) | - | - | - | 2027-08-20 | Macau, China |
| 2027-03-10 | [MobiWIS](https://www.myhuiban.com/conference/1227) | - | - | - | 2027-08-16 | Prague, Czech Republic |
| 2027-03-10 | [NAOME](https://www.myhuiban.com/conference/2341) | - | - | - | 2027-09-17 | Dalian, China |
| 2027-03-10 | [RMAS](https://www.myhuiban.com/conference/5438) | - | - | - | 2027-05-14 | Maoming, China |
| 2027-03-10 | [RSMBD](https://www.myhuiban.com/conference/5439) | - | - | - | 2027-05-14 | China |
| 2027-03-11 | [ICAISS](https://www.myhuiban.com/conference/5369) | - | - | - | 2027-06-10 | Tiruchirappalli, Tamil Nadu, India |
| 2027-03-11 | [ISCSIC](https://www.myhuiban.com/conference/2113) | - | - | - | 2027-09-17 | Wuhan, China |
| 2027-03-11 | [LDK](https://www.myhuiban.com/conference/5701) | - | C | - | 2027-09-14 | Bielefeld, Germany |
| 2027-03-11 | [VehicleSec](https://www.myhuiban.com/conference/5448) | - | - | - | 2027-08-09 | Denver, Colorado, USA |
| 2027-03-12 | [ECSA](https://www.myhuiban.com/conference/806) | - | B | B3 | 2027-09-27 | Porto, Portugal |
| 2027-03-12 | [MODELS](https://www.myhuiban.com/conference/172) | B | A | A2 | 2027-09-26 | Budapest, Hungary |
| 2027-03-13 | [CVIDL](https://www.myhuiban.com/conference/3688) | - | - | - | 2027-05-28 | Hangzhou, China |
| 2027-03-13 | [MLUS](https://www.myhuiban.com/conference/5418) | - | - | - | 2027-05-28 | Hangzhou, China |
| 2027-03-14 | [ECIS'](https://www.myhuiban.com/conference/4783) | - | - | - | 2027-05-21 | Lanzhou, China |
| 2027-03-15 | [AIAQ](https://www.myhuiban.com/conference/5948) | - | - | - | 2027-07-02 | Ranchi, India |
| 2027-03-15 | [BCCA](https://www.myhuiban.com/conference/3342) | - | - | - | 2027-10-18 | Budapest, Hungary |
| 2027-03-15 | [BDIOT'](https://www.myhuiban.com/conference/3602) | - | - | - | 2027-07-01 | Madrid, Spain |
| 2027-03-15 | [CISE](https://www.myhuiban.com/conference/876) | - | - | - | 2027-08-09 | Chengdu, China |
| 2027-03-15 | [CompEd](https://www.myhuiban.com/conference/3719) | - | - | - | 2027-09-28 | Sao Paulo, Brazil |
| 2027-03-15 | [EAI PervasiveHealth](https://www.myhuiban.com/conference/1582) | - | - | - | 2027-10-07 | Cork, Ireland |
| 2027-03-15 | [FQAS](https://www.myhuiban.com/conference/5663) | - | C | - | 2027-09-08 | Bergamo, Italy |
| 2027-03-15 | [ICAN](https://www.myhuiban.com/conference/3291) | - | - | - | 2027-07-16 | Chandigarh, India |
| 2027-03-15 | [ICBRA](https://www.myhuiban.com/conference/4356) | - | - | - | 2027-09-03 | Hangzhou, China |
| 2027-03-15 | [ICCIT](https://www.myhuiban.com/conference/5290) | - | - | - | 2027-08-26 | Tangerang, Indonesia |
| 2027-03-15 | [ICIC](https://www.myhuiban.com/conference/625) | C | - | - | 2027-07-24 | Jinan, China |
| 2027-03-15 | [ICICA](https://www.myhuiban.com/conference/5058) | - | - | - | 2027-08-26 | Paris, France |
| 2027-03-15 | [ICMECE](https://www.myhuiban.com/conference/4423) | - | - | - | 2027-06-09 | Madrid, Spain |
| 2027-03-15 | [ICMES](https://www.myhuiban.com/conference/2727) | - | - | - | 2027-09-17 | Xinjiang, China |
| 2027-03-15 | [ICMTT](https://www.myhuiban.com/conference/2939) | - | - | - | 2027-08-09 | Chengdu, China |
| 2027-03-15 | [ICRSTA](https://www.myhuiban.com/conference/2665) | - | - | - | 2027-08-09 | Chengdu, China |
| 2027-03-15 | [ICSCC''](https://www.myhuiban.com/conference/5951) | - | - | - | 2027-07-03 | Kochi, India |
| 2027-03-15 | [ICSSA](https://www.myhuiban.com/conference/3253) | - | - | - | 2027-07-15 | Seoul, South Korea |
| 2027-03-15 | [IRCE](https://www.myhuiban.com/conference/2659) | - | - | - | 2027-08-06 | Qingdao, China |
| 2027-03-15 | [ITSAC](https://www.myhuiban.com/conference/5566) | - | - | - | 2027-07-02 | Chongqing, China |
| 2027-03-15 | [MLPRIS](https://www.myhuiban.com/conference/3580) | - | - | - | 2027-08-09 | Chengdu, China |
| 2027-03-15 | [PRAI](https://www.myhuiban.com/conference/3782) | - | - | - | 2027-08-06 | Chongqing, China |
| 2027-03-15 | [RTCSE](https://www.myhuiban.com/conference/2423) | - | - | - | 2027-06-25 | Khlong Nueng, Thailand |
| 2027-03-15 | [RoSeN](https://www.myhuiban.com/conference/5078) | - | - | - | 2027-05-14 | Beijing, China |
| 2027-03-15 | [SECE](https://www.myhuiban.com/conference/5346) | - | - | - | 2027-05-14 | Nanjing, China |
| 2027-03-15 | [SOMET](https://www.myhuiban.com/conference/5632) | - | C | - | 2027-09-08 | Riviera dei Fiori, Italy |
| 2027-03-15 | [SSDBM](https://www.myhuiban.com/conference/154) | C | B | A2 | 2027-07-19 | Singapore |
| 2027-03-15 | [iAIMS](https://www.myhuiban.com/conference/5106) | - | - | - | 2027-10-18 | Budapest, Hungary |
| 2027-03-15 | [iMETA](https://www.myhuiban.com/conference/4552) | - | - | - | 2027-10-18 | Budapest, Hungary |
| 2027-03-16 | [EITCE](https://www.myhuiban.com/conference/3221) | - | - | - | 2027-06-18 | Tianjin, China |
| 2027-03-16 | [ICANN](https://www.myhuiban.com/conference/431) | C | C | B1 | 2027-08-24 | Linkoping, Sweden |
| 2027-03-16 | [ICCP](https://www.myhuiban.com/conference/5608) | - | - | - | 2027-08-02 | College Park, Maryland, USA |
| 2027-03-17 | [CDC](https://www.myhuiban.com/conference/875) | - | - | B1 | 2027-12-14 | Lisbon, Portugal |
| 2027-03-17 | [ECGBL](https://www.myhuiban.com/conference/3040) | - | - | - | 2027-10-06 | Tallinn, Estonia |
| 2027-03-18 | [CoNLL](https://www.myhuiban.com/conference/440) | C | B | B1 | 2027-08-18 | Kyoto, Japan |
| 2027-03-18 | [FTTE](https://www.myhuiban.com/conference/5157) | - | - | - | 2027-10-29 | Yangzhou, China |
| 2027-03-18 | [IC-AIDA](https://www.myhuiban.com/conference/5936) | - | - | - | 2027-07-29 | Bangalore, India |
| 2027-03-18 | [ICFMCE](https://www.myhuiban.com/conference/2116) | - | - | - | 2027-09-24 | Xining, China |
| 2027-03-18 | [ICVES](https://www.myhuiban.com/conference/5261) | - | - | - | 2027-09-08 | Istanbul, Turkiye |
| 2027-03-19 | [ICAISM](https://www.myhuiban.com/conference/5017) | - | - | - | 2027-05-28 | Chongqing, China |
| 2027-03-20 | [BVUCON](https://www.myhuiban.com/conference/5952) | - | - | - | 2027-06-24 | Pune, India |
| 2027-03-20 | [CELCT](https://www.myhuiban.com/conference/5374) | - | - | - | 2027-06-04 | Nanjing, China |
| 2027-03-20 *(extended)* | [CMLDS](https://www.myhuiban.com/conference/4716) | - | - | - | 2027-04-16 | Chengdu, China |
| 2027-03-20 | [CTIS](https://www.myhuiban.com/conference/4473) | - | - | - | 2027-05-18 | Guiyang, China |
| 2027-03-20 *(extended)* | [DMNLP](https://www.myhuiban.com/conference/4717) | - | - | - | 2027-04-16 | Chengdu, China |
| 2027-03-20 | [HCIML](https://www.myhuiban.com/conference/5534) | - | - | - | 2027-06-04 | Fushun, China |
| 2027-03-20 | [ICAII](https://www.myhuiban.com/conference/5516) | - | - | - | 2027-08-29 | Toronto, Ontario, Canada |
| 2027-03-20 | [ICAISE''](https://www.myhuiban.com/conference/5524) | - | - | - | 2027-08-20 | Fukuoka, Japan |
| 2027-03-20 | [ICCET'](https://www.myhuiban.com/conference/4938) | - | - | - | 2027-03-21 | Chennai, India |
| 2027-03-20 | [ICCGIV](https://www.myhuiban.com/conference/4436) | - | - | - | 2027-06-04 | Chongqing, China |
| 2027-03-20 | [ICIVIS](https://www.myhuiban.com/conference/4091) | - | - | - | 2027-05-21 | Zhengzhou, China |
| 2027-03-20 | [ICOI](https://www.myhuiban.com/conference/4279) | - | - | - | 2027-04-16 | Zhangjiajie, China |
| 2027-03-20 | [ITCC](https://www.myhuiban.com/conference/3216) | - | - | - | 2027-08-20 | Fukuoka, Japan |
| 2027-03-20 | [NEOM](https://www.myhuiban.com/conference/4492) | - | - | - | 2027-05-14 | Guiyang, China |
| 2027-03-20 | [WSCE](https://www.myhuiban.com/conference/3392) | - | - | - | 2027-07-29 | Seoul, South Korea |
| 2027-03-21 | [ICBASE](https://www.myhuiban.com/conference/4462) | - | - | - | 2027-06-04 | Dalian, China |
| 2027-03-21 | [ICICDS](https://www.myhuiban.com/conference/5949) | - | - | - | 2027-06-28 | Pathum Thani, Thailand |
| 2027-03-21 | [VIS](https://www.myhuiban.com/conference/70) | A | A | B4 | 2027-11-07 | Chicago, Illinois, USA |
| 2027-03-22 | [CASES](https://www.myhuiban.com/conference/347) | C | - | A2 | 2027-10-10 | Long Beach, California, USA |
| 2027-03-22 | [CODES](https://www.myhuiban.com/conference/356) | B | - | A2 | 2027-10-10 | Long Beach, California, USA |
| 2027-03-22 | [EMSOFT](https://www.myhuiban.com/conference/268) | B | - | A2 | 2027-10-10 | Long Beach, California, USA |
| 2027-03-22 | [EPSIC](https://www.myhuiban.com/conference/5095) | - | - | - | 2027-05-14 | Xiangtan, China |
| 2027-03-22 | [ESWEEK](https://www.myhuiban.com/conference/898) | - | - | - | 2027-10-10 | Long Beach, California, USA |
| 2027-03-23 | [HOT CHIPS](https://www.myhuiban.com/conference/331) | B | C | - | 2027-08-22 | Stanford, California, USA |
| 2027-03-23 | [ICCSA](https://www.myhuiban.com/conference/1179) | - | C | B1 | 2027-06-22 | Bali, Indonesia |
| 2027-03-23 | [SECRYPT](https://www.myhuiban.com/conference/1861) | - | C | - | 2027-07-20 | Rome, Italy |
| 2027-03-25 | [ABH](https://www.myhuiban.com/conference/5631) | - | - | - | 2027-07-22 | Rome, Italy |
| 2027-03-25 | [CACML](https://www.myhuiban.com/conference/4272) | - | - | - | 2027-05-28 | Shanghai, China |
| 2027-03-25 | [CCET](https://www.myhuiban.com/conference/3164) | - | - | - | 2027-08-13 | Beijing, China |
| 2027-03-25 | [DATA](https://www.myhuiban.com/conference/1624) | - | C | - | 2027-07-19 | Rome, Italy |
| 2027-03-25 | [DeLTA](https://www.myhuiban.com/conference/3713) | - | - | - | 2027-07-19 | Rome, Italy |
| 2027-03-25 | [ICCIR](https://www.myhuiban.com/conference/4134) | - | - | - | 2027-06-25 | Harbin, China |
| 2027-03-25 | [ICEMT](https://www.myhuiban.com/conference/3569) | - | - | - | 2027-09-10 | Yamagata, Japan |
| 2027-03-25 *(extended)* | [ICMERR](https://www.myhuiban.com/conference/4945) | - | - | - | 2027-05-10 | Paris, France |
| 2027-03-25 | [ICSBT](https://www.myhuiban.com/conference/5879) | - | - | - | 2027-07-22 | Rome, Italy |
| 2027-03-25 | [ICSOFT](https://www.myhuiban.com/conference/1626) | - | C | B4 | 2027-07-19 | Rome, Italy |
| 2027-03-25 | [ICoMS](https://www.myhuiban.com/conference/5519) | - | - | - | 2027-09-15 | Istanbul, Turkiye |
| 2027-03-25 | [IEEE ICCS](https://www.myhuiban.com/conference/4076) | - | - | - | 2027-07-30 | Qingdao, China |
| 2027-03-25 | [MMIE](https://www.myhuiban.com/conference/5487) | - | - | - | 2027-08-12 | Kyoto, Japan |
| 2027-03-25 | [QUANTICS](https://www.myhuiban.com/conference/5877) | - | - | - | 2027-07-21 | Rome, Italy |
| 2027-03-25 | [SC](https://www.myhuiban.com/conference/354) | A | A | A1 | 2027-11-14 | Denver, Colorado, USA |
| 2027-03-25 | [SIMULTECH](https://www.myhuiban.com/conference/1625) | - | C | - | 2027-07-21 | Rome, Italy |
| 2027-03-26 | [ACM-BCB](https://www.myhuiban.com/conference/447) | - | - | - | 2027-08-10 | Boston, Massachusetts, USA |
| 2027-03-26 | [CoLSCM](https://www.myhuiban.com/conference/4862) | - | - | - | 2027-09-04 | Berlin, Germany |
| 2027-03-26 | [ICMTIM](https://www.myhuiban.com/conference/4352) | - | - | - | 2027-04-16 | Shenzhen, China |
| 2027-03-26 | [ICSPCS'](https://www.myhuiban.com/conference/4829) | - | - | - | 2027-06-04 | Guiyang, China |
| 2027-03-26 | [IbPRIA](https://www.myhuiban.com/conference/2982) | - | - | - | 2027-07-06 | Barcelona, Spain |
| 2027-03-27 | [ICETAC](https://www.myhuiban.com/conference/4243) | - | - | - | 2027-06-11 | Nanjing, China |
| 2027-03-29 | [AICSIP](https://www.myhuiban.com/conference/5331) | - | - | - | 2027-07-23 | Hangzhou, China |
| 2027-03-29 | [ICCMC](https://www.myhuiban.com/conference/2561) | - | - | - | 2027-06-21 | Tamil Nadu, India |
| 2027-03-29 | [ISPCS](https://www.myhuiban.com/conference/858) | - | - | - | 2027-10-04 | Granada, Spain |
| 2027-03-29 | [KES](https://www.myhuiban.com/conference/255) | - | B | B1 | 2027-09-06 | Stockholm, Sweden |
| 2027-03-30 | [AAAC'](https://www.myhuiban.com/conference/5488) | - | - | - | 2027-08-20 | Seoul, South Korea |
| 2027-03-30 | [ATiGB](https://www.myhuiban.com/conference/5944) | - | - | - | 2027-07-09 | Danang, Vietnam |
| 2027-03-30 | [IWANN](https://www.myhuiban.com/conference/1271) | - | - | B2 | 2027-06-14 | Puerto de la Cruz, Tenerife, Spain |
| 2027-03-31 | [AIIoT](https://www.myhuiban.com/conference/4367) | - | - | - | 2027-05-26 | Seattle, Washington, USA |
| 2027-03-31 | [AMTME](https://www.myhuiban.com/conference/2807) | - | - | - | 2027-04-23 | Guangzhou, China |
| 2027-03-31 *(extended)* | [CSITC](https://www.myhuiban.com/conference/5065) | - | - | - | 2027-04-28 | Dalian, China |
| 2027-03-31 *(extended)* | [CVIV](https://www.myhuiban.com/conference/2966) | - | - | - | 2027-04-28 | Dalian, China |
| 2027-03-31 | [EIT'](https://www.myhuiban.com/conference/5455) | - | - | - | 2027-07-18 | Kiel, Germany |
| 2027-03-31 | [IC2ST](https://www.myhuiban.com/conference/5933) | - | - | - | 2027-07-30 | Bangalore, India |
| 2027-03-31 | [ICCOE](https://www.myhuiban.com/conference/5485) | - | - | - | 2027-08-05 | Sanya, China |
| 2027-03-31 | [ICCTAC](https://www.myhuiban.com/conference/5379) | - | - | - | 2027-08-26 | Bengaluru, India |
| 2027-03-31 | [ICDSE](https://www.myhuiban.com/conference/3321) | - | - | - | 2027-07-22 | Kerala, India |
| 2027-03-31 | [ICIP](https://www.myhuiban.com/conference/614) | C | B | A1 | 2027-11-29 | Singapore |
| 2027-03-31 | [IEEE CAI](https://www.myhuiban.com/conference/5386) | - | - | - | 2027-11-30 | Singapore |
| 2027-03-31 | [IEEE PEDS](https://www.myhuiban.com/conference/5926) | - | - | - | 2027-08-25 | Singapore |
| 2027-03-31 | [IMC](https://www.myhuiban.com/conference/28) | B | A | A1 | 2027-10-25 | Atlanta, Georgia, USA |
| 2027-03-31 | [ISGT Asia](https://www.myhuiban.com/conference/5918) | - | - | - | 2027-09-15 | Bangkok, Thailand |
| 2027-03-31 *(extended)* | [MECO](https://www.myhuiban.com/conference/1480) | - | - | - | 2027-06-08 | Budva, Montenegro |
| 2027-03-31 | [MIDA](https://www.myhuiban.com/conference/6020) | - | - | - | 2027-05-14 | Xi an, China |
| 2027-03-31 | [NanoCom](https://www.myhuiban.com/conference/2207) | - | - | - | 2027-09-28 | Erlangen, Germany |
| 2027-03-31 | [UIST](https://www.myhuiban.com/conference/276) | A | A* | A1 | 2027-10-26 | Vienna, Austria |
| 2027-04-01 | [AutoUI](https://www.myhuiban.com/conference/3677) | - | B | - | 2027-09-20 | Gothenburg, Sweden |
| 2027-04-01 | [ECAI'](https://www.myhuiban.com/conference/1185) | - | - | - | 2027-07-08 | Ploiesti, Romania |
| 2027-04-01 | [ICMLC'](https://www.myhuiban.com/conference/5060) | - | - | - | 2027-07-03 | Osaka, Japan |
| 2027-04-01 | [ICONS](https://www.myhuiban.com/conference/5479) | - | - | - | 2027-07-26 | Knoxville, Tennessee, USA |
| 2027-04-01 | [ICWAPR](https://www.myhuiban.com/conference/5061) | - | - | - | 2027-07-03 | Osaka, Japan |
| 2027-04-01 | [IEEE ISSE](https://www.myhuiban.com/conference/2544) | - | - | - | 2027-09-15 | Warsaw, Poland |
| 2027-04-01 | [IPIC](https://www.myhuiban.com/conference/4094) | - | - | - | 2027-05-14 | Nanning, China |
| 2027-04-01 | [IRI](https://www.myhuiban.com/conference/835) | - | - | B2 | 2027-07-31 | San Jose, California, USA |
| 2027-04-01 | [ISCTT](https://www.myhuiban.com/conference/2314) | - | - | - | 2027-06-11 | Tianjin, China |
| 2027-04-01 | [NNNLP](https://www.myhuiban.com/conference/5034) | - | - | - | 2027-06-18 | Hohhot City, China |
| 2027-04-01 | [RecSys](https://www.myhuiban.com/conference/890) | B | A | B1 | 2027-08-23 | Honolulu, Hawaii, USA |
| 2027-04-01 | [SPSympo](https://www.myhuiban.com/conference/2140) | - | - | - | 2027-09-28 | Warsaw, Poland |
| 2027-04-01 | [TIMES-iCON](https://www.myhuiban.com/conference/5958) | - | - | - | 2027-06-23 | Bangkok, Thailand |
| 2027-04-02 | [CIBCB](https://www.myhuiban.com/conference/489) | - | C | B3 | 2027-09-01 | Milan, Italy |
| 2027-04-02 | [CoEEE](https://www.myhuiban.com/conference/3905) | - | - | - | 2027-09-11 | Stuttgart, Germany |
| 2027-04-02 | [ESSERC](https://www.myhuiban.com/conference/5967) | - | - | - | 2027-09-06 | Helsinki, Finland |
| 2027-04-02 | [Hypertext](https://www.myhuiban.com/conference/561) | - | - | A2 | 2027-09-13 | Limassol, Cyprus |
| 2027-04-02 | [ICBICC](https://www.myhuiban.com/conference/3099) | - | - | - | 2027-09-11 | Stuttgart, Germany |
| 2027-04-02 | [ICER](https://www.myhuiban.com/conference/509) | - | A | B4 | 2027-08-02 | Sacramento, California, USA |
| 2027-04-02 | [ICHVR](https://www.myhuiban.com/conference/3824) | - | - | - | 2027-09-11 | Stuttgart, Germany |
| 2027-04-02 | [ICICIT](https://www.myhuiban.com/conference/116) | - | - | - | 2027-07-05 | Salem, India |
| 2027-04-02 | [ICoIV](https://www.myhuiban.com/conference/3425) | - | - | - | 2027-09-11 | Stuttgart, Germany |
| 2027-04-02 | [IEACon](https://www.myhuiban.com/conference/4081) | - | - | - | 2027-09-06 | Penang, Malaysia |
| 2027-04-02 | [SAMDE](https://www.myhuiban.com/conference/3273) | - | - | - | 2027-09-11 | Stuttgart, Germany |
| 2027-04-02 | [SciSec](https://www.myhuiban.com/conference/2733) | - | - | - | 2027-06-22 | Gjovik, Norway |
| 2027-04-02 | [SoCAV](https://www.myhuiban.com/conference/3822) | - | - | - | 2027-09-11 | Stuttgart, Germany |
| 2027-04-02 | [VALUETOOLS](https://www.myhuiban.com/conference/1813) | - | - | - | 2027-09-16 | Venice, Italy |
| 2027-04-02 | [VARIABILITY](https://www.myhuiban.com/conference/5206) | - | - | - | 2027-09-28 | Budapest, Hungary |

---

Data: **Conference Partner (myhuiban.com)**, free to use with attribution. Ranking values are reproduced from CCF / CORE / QUALIS — cite those bodies for the rankings themselves. The repository's MIT licence covers its code, not this data.
