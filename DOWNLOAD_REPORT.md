# Data Download Report

**Generated:** 2026-06-30 15:42
**Data source:** Yahoo Finance (via yfinance)

---

## 1. Executive Summary

| Metric | Value |
|---|---|
| Total Countries | 33 |
| Total Tickers Attempted | 655 |
| Total Successful Downloads | 543 |
| Total Failed Downloads | 112 |
| **Overall Success Rate** | **82.9%** |
| Countries with 100% Success | 6 |
| Countries with Failures | 27 |

### Failure Reason Breakdown

| Failure Type | Count | Description |
|---|---|---|
| Delisted or wrong ticker | 89 | Ticker no longer traded or was never valid on Yahoo Finance |
| NoneType error (yfinance API bug) | 19 | yfinance returned None for price history; typically affects active tickers with API inconsistencies |
| Data type parsing error | 4 | yfinance internal parsing error when handling certain ticker formats |

---

## 2. Country-by-Country Breakdown

Countries sorted by success rate (worst to best):

| # | Country | Exchange (Suffix) | Total | OK | Failed | Success % | Date Range |
|---|---|---|---|---|---|---|---|
| 1 | Malaysia | KL | 11 | 0 | 11 | 0.0% | N/A to N/A |
| 2 | Belgium | BR | 6 | 2 | 4 | 33.3% | 2000-01-04 to 2026-06-30 |
| 3 | Philippines | PS | 9 | 5 | 4 | 55.6% | 2000-01-03 to 2015-10-28 |
| 4 | Japan | T | 34 | 20 | 14 | 58.8% | 2000-01-04 to 2026-06-30 |
| 5 | Spain | MC | 13 | 8 | 5 | 61.5% | 2000-01-03 to 2026-06-30 |
| 6 | Norway | OL | 12 | 8 | 4 | 66.7% | 2000-01-03 to 2026-06-30 |
| 7 | Brazil | SA | 16 | 11 | 5 | 68.8% | 2000-01-03 to 2026-06-29 |
| 8 | Denmark | CO | 11 | 8 | 3 | 72.7% | 2000-01-03 to 2026-06-30 |
| 9 | Switzerland | SW | 20 | 15 | 5 | 75.0% | 2000-01-03 to 2026-06-30 |
| 10 | France | PA | 13 | 10 | 3 | 76.9% | 2000-01-03 to 2026-06-30 |
| 11 | Sweden | ST | 13 | 10 | 3 | 76.9% | 2000-01-03 to 2026-06-30 |
| 12 | Poland | WA | 9 | 7 | 2 | 77.8% | 2000-01-03 to 2026-06-30 |
| 13 | United Kingdom | L | 41 | 33 | 8 | 80.5% | 2000-01-03 to 2026-06-30 |
| 14 | Taiwan | TW | 31 | 25 | 6 | 80.6% | 2000-01-04 to 2026-06-30 |
| 15 | Germany | DE | 16 | 13 | 3 | 81.2% | 2000-01-03 to 2026-06-30 |
| 16 | Italy | MI | 17 | 14 | 3 | 82.4% | 2000-01-03 to 2026-06-30 |
| 17 | India | NS | 39 | 33 | 6 | 84.6% | 2000-01-03 to 2026-06-30 |
| 18 | Austria | VI | 7 | 6 | 1 | 85.7% | 2000-01-03 to 2026-06-30 |
| 19 | Singapore | SI | 15 | 13 | 2 | 86.7% | 2000-01-03 to 2026-06-30 |
| 20 | Canada | TO | 25 | 22 | 3 | 88.0% | 2000-01-04 to 2026-06-29 |
| 21 | South Africa | JO | 19 | 17 | 2 | 89.5% | 2000-01-04 to 2026-06-30 |
| 22 | Australia | AX | 31 | 28 | 3 | 90.3% | 2000-01-03 to 2026-06-30 |
| 23 | Mexico | MX | 11 | 10 | 1 | 90.9% | 2000-01-03 to 2026-06-29 |
| 24 | United States | Native (US market) | 92 | 84 | 8 | 91.3% | 2000-01-03 to 2026-06-29 |
| 25 | Thailand | BK | 12 | 11 | 1 | 91.7% | 2000-01-04 to 2026-06-30 |
| 26 | China | SS, SZ | 30 | 29 | 1 | 96.7% | 2000-01-03 to 2026-06-30 |
| 27 | Hong Kong | HK | 30 | 29 | 1 | 96.7% | 2000-01-03 to 2026-06-30 |
| 28 | Indonesia | JK | 13 | 13 | 0 | 100.0% | 2001-05-16 to 2026-06-30 |
| 29 | South Korea | KS | 25 | 25 | 0 | 100.0% | 2000-01-04 to 2026-06-30 |
| 30 | Netherlands | AS | 7 | 7 | 0 | 100.0% | 2000-01-03 to 2026-06-30 |
| 31 | Portugal | LS | 3 | 3 | 0 | 100.0% | 2000-01-03 to 2026-06-30 |
| 32 | Saudi Arabia | SR | 11 | 11 | 0 | 100.0% | 2010-03-03 to 2026-06-30 |
| 33 | Turkey | IS | 13 | 13 | 0 | 100.0% | 2000-05-10 to 2026-06-30 |

### Failed Tickers by Country

**Malaysia** (11 tickers, 11 failed):

- `MAYBANK.KL`: No data returned (possibly delisted or wrong ticker)
- `CIMB.KL`: No data returned (possibly delisted or wrong ticker)
- `PBBANK.KL`: Invalid value '0' for dtype 'str'. Value should be a string or missing value, got 'int' instead.
- `HLBANK.KL`: No data returned (possibly delisted or wrong ticker)
- `RHBBANK.KL`: No data returned (possibly delisted or wrong ticker)
- `AMBANK.KL`: No data returned (possibly delisted or wrong ticker)
- `BIMB.KL`: No data returned (possibly delisted or wrong ticker)
- `ALLIANZ.KL`: No data returned (possibly delisted or wrong ticker)
- `LPI.KL`: No data returned (possibly delisted or wrong ticker)
- `TAKAFUL.KL`: Invalid value '0' for dtype 'str'. Value should be a string or missing value, got 'int' instead.
- `BURSA.KL`: Invalid value '0' for dtype 'str'. Value should be a string or missing value, got 'int' instead.

**Belgium** (6 tickers, 4 failed):

- `KBC.BR`: 'NoneType' object is not subscriptable
- `AGS.BR`: 'NoneType' object is not subscriptable
- `AGS.BR`: 'NoneType' object is not subscriptable
- `GBLB.BR`: 'NoneType' object is not subscriptable

**Philippines** (9 tickers, 4 failed):

- `BDO.PS`: No data returned (possibly delisted or wrong ticker)
- `CHIB.PS`: No data returned (possibly delisted or wrong ticker)
- `UBP.PS`: No data returned (possibly delisted or wrong ticker)
- `EWB.PS`: No data returned (possibly delisted or wrong ticker)

**Japan** (34 tickers, 14 failed):

- `8324.T`: Invalid value '0' for dtype 'str'. Value should be a string or missing value, got 'int' instead.
- `8332.T`: No data returned (possibly delisted or wrong ticker)
- `8382.T`: No data returned (possibly delisted or wrong ticker)
- `8385.T`: No data returned (possibly delisted or wrong ticker)
- `8388.T`: 'NoneType' object is not subscriptable
- `8393.T`: 'NoneType' object is not subscriptable
- `8399.T`: 'NoneType' object is not subscriptable
- `8418.T`: 'NoneType' object is not subscriptable
- `8424.T`: 'NoneType' object is not subscriptable
- `8601.T`: 'NoneType' object is not subscriptable
- `8766.T`: 'NoneType' object is not subscriptable
- `8630.T`: No data returned (possibly delisted or wrong ticker)
- `8591.T`: 'NoneType' object is not subscriptable
- `8473.T`: 'NoneType' object is not subscriptable

**Spain** (13 tickers, 5 failed):

- `BKIA.MC`: No data returned (possibly delisted or wrong ticker)
- `LBK.MC`: No data returned (possibly delisted or wrong ticker)
- `GCO.MC`: No data returned (possibly delisted or wrong ticker)
- `BME.MC`: No data returned (possibly delisted or wrong ticker)
- `ALB.MC`: No data returned (possibly delisted or wrong ticker)

**Norway** (12 tickers, 4 failed):

- `NOFI.OL`: No data returned (possibly delisted or wrong ticker)
- `SRBNK.OL`: No data returned (possibly delisted or wrong ticker)
- `SOR.OL`: No data returned (possibly delisted or wrong ticker)
- `GJFG.OL`: No data returned (possibly delisted or wrong ticker)

**Brazil** (16 tickers, 5 failed):

- `BBDC3.SA`: 'NoneType' object is not subscriptable
- `BPAN4.SA`: No data returned (possibly delisted or wrong ticker)
- `BIDI11.SA`: No data returned (possibly delisted or wrong ticker)
- `WIZS3.SA`: No data returned (possibly delisted or wrong ticker)
- `CIEL3.SA`: No data returned (possibly delisted or wrong ticker)

**Denmark** (11 tickers, 3 failed):

- `SYDB.CO`: No data returned (possibly delisted or wrong ticker)
- `SPKSJF.CO`: No data returned (possibly delisted or wrong ticker)
- `TOP.CO`: No data returned (possibly delisted or wrong ticker)

**Switzerland** (20 tickers, 5 failed):

- `CSGN.SW`: No data returned (possibly delisted or wrong ticker)
- `SRENH.SW`: No data returned (possibly delisted or wrong ticker)
- `HELN.SW`: No data returned (possibly delisted or wrong ticker)
- `BALN.SW`: No data returned (possibly delisted or wrong ticker)
- `SRENH.SW`: No data returned (possibly delisted or wrong ticker)

**France** (13 tickers, 3 failed):

- `KN.PA`: No data returned (possibly delisted or wrong ticker)
- `AGN.PA`: No data returned (possibly delisted or wrong ticker)
- `WENDEL.PA`: No data returned (possibly delisted or wrong ticker)

**Sweden** (13 tickers, 3 failed):

- `NDA-SE.ST`: 'NoneType' object is not subscriptable
- `NBZ.ST`: No data returned (possibly delisted or wrong ticker)
- `SAMPO.ST`: No data returned (possibly delisted or wrong ticker)

**Poland** (9 tickers, 2 failed):

- `HAND.WA`: No data returned (possibly delisted or wrong ticker)
- `BNPPL.WA`: No data returned (possibly delisted or wrong ticker)

**United Kingdom** (41 tickers, 8 failed):

- `VMUK.L`: No data returned (possibly delisted or wrong ticker)
- `PHNX.L`: No data returned (possibly delisted or wrong ticker)
- `DLG.L`: No data returned (possibly delisted or wrong ticker)
- `JUST.L`: No data returned (possibly delisted or wrong ticker)
- `HL.L`: No data returned (possibly delisted or wrong ticker)
- `MAN.L`: No data returned (possibly delisted or wrong ticker)
- `IHG.L`: 'NoneType' object is not subscriptable
- `PFG.L`: No data returned (possibly delisted or wrong ticker)

**Taiwan** (31 tickers, 6 failed):

- `2888.TW`: No data returned (possibly delisted or wrong ticker)
- `2809.TW`: No data returned (possibly delisted or wrong ticker)
- `2823.TW`: No data returned (possibly delisted or wrong ticker)
- `5864.TW`: No data returned (possibly delisted or wrong ticker)
- `6015.TW`: No data returned (possibly delisted or wrong ticker)
- `6016.TW`: No data returned (possibly delisted or wrong ticker)

**Germany** (16 tickers, 3 failed):

- `DBK.DE`: 'NoneType' object is not subscriptable
- `ARL.DE`: No data returned (possibly delisted or wrong ticker)
- `AR4.DE`: No data returned (possibly delisted or wrong ticker)

**Italy** (17 tickers, 3 failed):

- `BPER.MI`: No data returned (possibly delisted or wrong ticker)
- `BPSO.MI`: No data returned (possibly delisted or wrong ticker)
- `US.MI`: No data returned (possibly delisted or wrong ticker)

**India** (39 tickers, 6 failed):

- `HDFC.NS`: No data returned (possibly delisted or wrong ticker)
- `SRTRANSFIN.NS`: No data returned (possibly delisted or wrong ticker)
- `MMFSL.NS`: No data returned (possibly delisted or wrong ticker)
- `L&TFH.NS`: No data returned (possibly delisted or wrong ticker)
- `NIPPONAMC.NS`: No data returned (possibly delisted or wrong ticker)
- `ICICIBZ.NS`: No data returned (possibly delisted or wrong ticker)

**Austria** (7 tickers, 1 failed):

- `IIA.VI`: No data returned (possibly delisted or wrong ticker)

**Singapore** (15 tickers, 2 failed):

- `S51.SI`: No data returned (possibly delisted or wrong ticker)
- `T39.SI`: No data returned (possibly delisted or wrong ticker)

**Canada** (25 tickers, 3 failed):

- `CWB.TO`: No data returned (possibly delisted or wrong ticker)
- `FNZ.TO`: No data returned (possibly delisted or wrong ticker)
- `CIX.TO`: No data returned (possibly delisted or wrong ticker)

**South Africa** (19 tickers, 2 failed):

- `MMI.JO`: No data returned (possibly delisted or wrong ticker)
- `RMI.JO`: No data returned (possibly delisted or wrong ticker)

**Australia** (31 tickers, 3 failed):

- `PSI.AX`: No data returned (possibly delisted or wrong ticker)
- `PTM.AX`: No data returned (possibly delisted or wrong ticker)
- `IFL.AX`: No data returned (possibly delisted or wrong ticker)

**Mexico** (11 tickers, 1 failed):

- `TERRA13.MX`: No data returned (possibly delisted or wrong ticker)

**United States** (92 tickers, 8 failed):

- `CMA`: No data returned (possibly delisted or wrong ticker)
- `SIVBQ`: No data returned (possibly delisted or wrong ticker)
- `FRC`: No data returned (possibly delisted or wrong ticker)
- `PRU`: 'NoneType' object is not subscriptable
- `LNC`: 'NoneType' object is not subscriptable
- `RE`: No data returned (possibly delisted or wrong ticker)
- `DFS`: No data returned (possibly delisted or wrong ticker)
- `SQ`: No data returned (possibly delisted or wrong ticker)

**Thailand** (12 tickers, 1 failed):

- `TMB.BK`: No data returned (possibly delisted or wrong ticker)

**China** (30 tickers, 1 failed):

- `600837.SS`: No data returned (possibly delisted or wrong ticker)

**Hong Kong** (30 tickers, 1 failed):

- `0011.HK`: No data returned (possibly delisted or wrong ticker)

---

## 3. Issues and Limitations Identified

### 3.1 Malaysia: Complete Download Failure (0/11)

All 11 Malaysian tickers failed to download. The `.KL` suffix used by Yahoo Finance for Bursa Malaysia appears to be no longer functional. This is likely due to changes in Yahoo Finance's coverage of the Malaysian market. The affected tickers are: MAYBANK.KL, CIMB.KL, PBBANK.KL, HLBANK.KL, RHBBANK.KL, AMBANK.KL, BIMB.KL, ALLIANZ.KL, LPI.KL, TAKAFUL.KL, BURSA.KL.

Three tickers (PBBANK.KL, TAKAFUL.KL, BURSA.KL) returned a different error (`Invalid value '0' for dtype 'str'`), suggesting yfinance has partial metadata for these symbols but fails to construct the price history.

### 3.2 Philippines: Truncated Data (5/9, 55.6%)

Even for successfully downloaded Philippine tickers, data coverage ends around May-October 2015. This suggests Yahoo Finance discontinued regular data updates for the Philippine Stock Exchange (.PS suffix) after mid-2015. The 4 failed tickers (BDO.PS, CHIB.PS, UBP.PS, EWB.PS) returned no data at all.

### 3.3 Japan: High Failure Rate (14/34, 41.2% failure)

Japan had the second-highest absolute number of failures after the US. Of the 14 failed tickers:

- **9 NoneType errors** (8388.T, 8393.T, 8399.T, 8418.T, 8424.T, 8601.T, 8766.T, 8591.T, 8473.T): yfinance returned `None` instead of a price history DataFrame, causing `'NoneType' object is not subscriptable` errors. These tickers likely still trade on the Tokyo Stock Exchange but have API-level issues.
- **3 delisted/wrong tickers** (8332.T, 8382.T, 8385.T): No data returned.
- **2 parsing errors** (8324.T, 8630.T): Data type parsing errors from yfinance.

### 3.4 Brazil: Delisted Tickers (5/16, 31.2% failure)

Of 16 Brazilian tickers, 5 failed: BBDC3.SA (NoneType error), BPAN4.SA, BIDI11.SA, WIZS3.SA, CIEL3.SA (all delisted/wrong ticker). Banco Pan (BPAN4) and Banco Inter (BIDI11) changed their ticker symbols, while Cielo (CIEL3) and Wiz (WIZS3) may have been delisted or restructured.

### 3.5 Ticker Name Issues: Ampersand Character

The ticker `L&TFH.NS` (L&T Finance Holdings, India) contains an ampersand character. yfinance had difficulty processing this symbol, likely because `&` is interpreted as a URL parameter separator in the underlying API calls. Tickers with special characters should be URL-encoded or avoided.

### 3.6 United States: NoneType Errors and Delisted Tickers (8/92, 8.7% failure)

The US had the most failed tickers in absolute terms (8 of 92):

- **PRU (Prudential Financial)** and **LNC (Lincoln National)**: Both returned `'NoneType' object is not subscriptable` despite being actively traded major insurers. This is a yfinance API inconsistency.
- **CMA (Comerica)**: No data returned despite being an active bank.
- **SIVBQ (SVB Financial Group)**, **FRC (First Republic Bank)**, **RE (Everest Re Group)** : Delisted or wrong ticker. SVB and First Republic failed in 2023. Everest Re changed its ticker from RE to EG.
- **DFS (Discover Financial)**: Active company but no data returned.
- **SQ (Block, formerly Square)**: No data returned despite being actively traded.

### 3.7 Belgium: Duplicate Entry (2/6, 33.3%)

Only 2 of 6 Belgian tickers succeeded. The failures (KBC.BR, AGS.BR x2, GBLB.BR) all returned NoneType errors. The file also contains a duplicate entry for AGS.BR (ageas, a major Belgian insurer), suggesting the download script attempted it twice.

### 3.8 General Limitations

- **Yahoo Finance API Consistency**: The yfinance library relies on an undocumented Yahoo Finance API. NoneType errors occur unpredictably even for actively traded stocks (e.g., PRU, LNC, DBK.DE, KBC.BR).
- **Delisted Securities**: Several tickers correspond to companies that have been acquired, merged, or failed (SVB, First Republic, Credit Suisse CSGN.SW). These are expected failures.
- **Ticker Format Sensitivity**: Some exchanges require specific ticker formats that changed over time (e.g., Malaysia .KL, Brazil multi-class suffixes like .SA).
- **Philippines Data Gap**: Data for Philippine stocks ends in 2015, making the country unsuitable for recent analysis despite partial download success.

---

## 4. Data Coverage Summary

### 4.1 Countries with Best Coverage

**6 countries achieved 100% success rate:**

- **Indonesia** (JK): 13 tickers, data from 2001-05-16 to 2026-06-30
- **South Korea** (KS): 25 tickers, data from 2000-01-04 to 2026-06-30
- **Netherlands** (AS): 7 tickers, data from 2000-01-03 to 2026-06-30
- **Portugal** (LS): 3 tickers, data from 2000-01-03 to 2026-06-30
- **Saudi Arabia** (SR): 11 tickers, data from 2010-03-03 to 2026-06-30
- **Turkey** (IS): 13 tickers, data from 2000-05-10 to 2026-06-30

### 4.2 Countries with Strong Coverage (>90%)

**6 countries with 90-99% success rate:**

- **China** (SS, SZ): 96.7% (29/30), data from 2000-01-03 to 2026-06-30
- **Hong Kong** (HK): 96.7% (29/30), data from 2000-01-03 to 2026-06-30
- **Thailand** (BK): 91.7% (11/12), data from 2000-01-04 to 2026-06-30
- **United States** (Native (US market)): 91.3% (84/92), data from 2000-01-03 to 2026-06-29
- **Mexico** (MX): 90.9% (10/11), data from 2000-01-03 to 2026-06-29
- **Australia** (AX): 90.3% (28/31), data from 2000-01-03 to 2026-06-30

### 4.3 Countries with Significant Data Gaps

| Country | Success Rate | Failed/Total | Primary Issue |
|---|---|---|---|
| Malaysia | 0.0% | 11/11 | .KL suffix not supported by Yahoo Finance |
| Belgium | 33.3% | 4/6 | NoneType errors on major insurers/banks |
| Philippines | 55.6% | 4/9 | Data truncation at 2015 for all tickers |
| Japan | 58.8% | 14/34 | NoneType errors on 9 tickers; delistings |
| Spain | 61.5% | 5/13 | Delisted tickers post-financial crisis |
| Norway | 66.7% | 4/12 | Regional bank tickers unavailable |

### 4.4 Date Coverage

For successful downloads, data generally spans from **2000-01-03/04** (earliest available) to **2026-06-29/30** (near real-time). Countries with shorter histories:

- **Saudi Arabia**: Data starts 2010-03-03 (Tadawul exchange history is shorter)
- **Indonesia**: Earliest data starts 2001-05-16
- **Individual tickers**: Many younger companies (IPO after 2000) have appropriately shorter histories, such as recent fintech and asset management listings
- **Philippines**: Data ends 2015-10-28 at the latest

---

## 5. File Structure

### Directory Organization

```
data/
├── _master_summary.csv       # Aggregated summary of ALL downloads (this report's source)
├── _failures.csv             # Select failure log (Taiwan only)
├── download_financials.py    # Download script
├── australia/
│   ├── _summary.csv          # Country-level summary
│   ├── CBA_AX.csv            # Individual ticker data
│   ├── WBC_AX.csv
│   └── ...                   # (one CSV per ticker)
├── austria/
│   ├── _summary.csv
│   └── ...
├── ...                       # (31 more country folders)
└── us/
    ├── _summary.csv
    ├── JPM.csv
    └── ...
```

### File Descriptions

| File | Description |
|---|---|
| `_master_summary.csv` | Master aggregation of all 33 country `_summary.csv` files. Columns: `country`, `ticker`, `start`, `end`, `rows`, `status`. 655 records total. |
| `<country>/_summary.csv` | Per-country download summary. Columns: `ticker`, `start`, `end`, `rows`, `status`. |
| `<country>/<TICKER>.csv` | Daily OHLCV (Open, High, Low, Close, Volume) data for a single ticker. Underscores replace dots in filenames (e.g., `HDFCBANK_NS.csv`). |

### Summary Statistics by Exchange

| Exchange Suffix | Markets | Tickers | Success Rate |
|---|---|---|---|
| Native (US market) | 1 | 92 | 91.3% |
| L | 1 | 41 | 80.5% |
| NS | 1 | 39 | 84.6% |
| T | 1 | 34 | 58.8% |
| TW | 1 | 31 | 80.6% |
| AX | 1 | 31 | 90.3% |
| SS, SZ | 1 | 30 | 96.7% |
| HK | 1 | 30 | 96.7% |
| TO | 1 | 25 | 88.0% |
| KS | 1 | 25 | 100.0% |
| SW | 1 | 20 | 75.0% |
| JO | 1 | 19 | 89.5% |
| MI | 1 | 17 | 82.4% |
| SA | 1 | 16 | 68.8% |
| DE | 1 | 16 | 81.2% |
| SI | 1 | 15 | 86.7% |
| MC | 1 | 13 | 61.5% |
| PA | 1 | 13 | 76.9% |
| ST | 1 | 13 | 76.9% |
| JK | 1 | 13 | 100.0% |
| IS | 1 | 13 | 100.0% |
| OL | 1 | 12 | 66.7% |
| BK | 1 | 12 | 91.7% |
| KL | 1 | 11 | 0.0% |
| CO | 1 | 11 | 72.7% |
| MX | 1 | 11 | 90.9% |
| SR | 1 | 11 | 100.0% |
| PS | 1 | 9 | 55.6% |
| WA | 1 | 9 | 77.8% |
| VI | 1 | 7 | 85.7% |
| AS | 1 | 7 | 100.0% |
| BR | 1 | 6 | 33.3% |
| LS | 1 | 3 | 100.0% |

---

## 6. Recommendations

1. **Malaysia**: Consider alternative data sources (Bloomberg, Refinitiv, or direct Bursa Malaysia API) since Yahoo Finance no longer serves .KL tickers.
2. **Philippines**: Drop from analysis or limit to pre-2016 period. The 2015 data cutoff makes it unsuitable for contemporary systemic risk analysis.
3. **Japan**: Investigate the 9 NoneType failures manually -- these may be resolvable with direct Yahoo Finance API calls or alternative ticker formats.
4. **US NoneType errors (PRU, LNC, CMA, DFS, SQ)**: Consider retrying with slight delays or alternative ticker formats. These are active, major companies.
5. **Ticker cleaning**: Remove or URL-encode special characters (`&`) in ticker names before API calls.
6. **Delisted tickers**: Expected failures. Document for transparency but exclude from success rate tallies if desired.
