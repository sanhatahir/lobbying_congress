# Lobbying in the 118th U.S. Congress

**Sanha Tahir · Georgetown University, McCourt School of Public Policy · PPOL 5205 Data Science 3 · December 2023**

This project links congressional bill-status XML to federal lobbying disclosures to study which bills organizations lobbied on, which issues they cited, and where their legislative portfolios overlapped. It pays particular attention to Alphabet, Amazon, Meta, and Microsoft. The central data engineering task was integrating three sources with different units of observation: legislation, client activity on a bill, and aggregate client spending.

The December 2023 analysis snapshot contains **7,128 bills and resolutions**, **14,581 observed organization–bill–year records**, and **2,490 named organizations**. All matched lobbying records are from 2023. The term “organization” includes businesses, associations, unions, and other lobbying clients. Counts describe the archived snapshot of the 118th Congress.

## Data lineage

```mermaid
flowchart LR
    XML["118th Congress bill-status XML"] --> LIST["bill_list.txt"]
    XML --> META["bill_extraction_completion.csv"]
    LIST --> HTML["OpenSecrets bill, sponsor and issue pages"]
    HTML --> OBS["lobbying_results3_with_text.csv"]
    OBS --> CLIENT["OpenSecrets 2023 client summaries"]
    CLIENT --> FUNDS["lobbying_and_their_funds.csv"]
    META --> JOIN["Right join on normalized bill ID"]
    OBS --> JOIN
    JOIN --> MASTER["complete_bills_info2.csv"]
    MASTER --> TEXT["622-organization text cohort"]
    MASTER --> GRAPH["Shared-bill adjacency matrix"]
    MASTER --> FEAT["Organization-level features"]
    FUNDS --> FEAT
    FEAT --> MODEL["K-means and PCA"]
    TEXT --> NLP["Token embeddings"]
    GRAPH --> DEG["Network and degree centrality"]
    FUNDS --> DEG
```

### 1. Extract the bill inventory and metadata

The project used ProPublica’s bulk congressional bill data. The local XML tree lives under `Archive/data/118_bills/<type>/<bill>/` and contains **11,061** bill-status files. `bill_names_only.ipynb` walks the folders to produce `bill_list.txt`, which drives the scraping loop. `bill_name_collection.ipynb` parses `fdsys_billstatus.xml` with `xmltodict` and writes bill number, type, title, policy area, sponsor name and party, cosponsor names, and extraction status to `bill_extraction_completion.csv`. The source XML contains additional information such as actions and summaries. The extract uses the fields needed for the analysis. [ProPublica bulk bill data](https://www.propublica.org/datastore/dataset/congressional-data-bulk-legislation-bills)

The archive has **7,128** bill metadata rows. That is the denominator for the merged analysis. The historical extractor assumes specific sponsor and cosponsor structures, so XML shape differences can prevent rows from being appended. The column `co_sponsor_party_list` contains names in the extraction code. Use `main_boi_party` for the recorded party of the primary sponsor.

### 2. Scrape bill-level lobbying and issue narratives

[`scraping_data_collection.ipynb`](scraping_data_collection.ipynb) builds an OpenSecrets ID from each bill folder name, for example `hr123-118`. It requests the bill summary and sponsor pages, parses the organization, reporting year, issue count, issue URL, and sponsor text, then follows issue links to collect the disclosure narrative. It flattens text into `issues_text` and derives `issue_text_len` using a space-delimited count. The archived text export includes 19,540 rows with a valid 118th Congress bill ID and 2023 reporting year. Additional parsed records in that CSV have shifted fields, which makes schema validation important before using it as an input. [OpenSecrets](https://www.opensecrets.org/)

### 3. Collect spending at the client level

`firms_spending_by_policy_area_or_something.ipynb` extracts the OpenSecrets `client_id` from `Issue_Link`, enumerates observed organization/client ID pairs, and scrapes the 2023 client summary pages. The resulting `lobbying_and_their_funds.csv` stores 673 company–industry rows covering 624 distinct company labels. Downstream notebooks remove currency symbols and separators from `Total`, sum the parsed values by `Company`, and match that aggregate to `Organization` by exact name. The archive yields 573 matched organizations in the firm feature table. Keep spending at one row per company for comparisons with bill counts or centrality. The source provides aggregate spending and does not allocate it among bills.

### 4. Normalize keys and integrate the data

[`merging.ipynb`](merging.ipynb) builds the legislative key as `lower(classif) + bill_number + "-118"` and right-joins the OpenSecrets records to bill metadata on `ID`. This preserves the metadata inventory. Where an organization is present, the merged row represents an organization’s observed lobbying on a bill in a reporting year. Where no record matched, the row contains bill metadata and null lobbying fields.

| Check | Verified in the archived data |
| --- | ---: |
| Valid 2023 scrape rows before the join | 19,540 |
| Valid scrape rows whose bill ID appears in the metadata inventory | 14,581 |
| Valid scrape bill IDs outside the metadata inventory | 1,568 |
| Distinct bills with a matched lobbying record | 3,543 |
| Bills retained with null lobbying fields | 3,585 |
| Total rows in `complete_bills_info2.csv` | 18,166 |
| Distinct non-null organizations in the merged table | 2,490 |

The original notebook and report list 2,491 because `pd.unique` includes the null organization as a distinct value. A null match means the archived join found no observation. Scrape coverage and parse failures also affect that result.

### 5. Build the analysis datasets

| Artifact | Grain and role |
| --- | --- |
| `complete_bills_info2.csv` | Integrated analysis table. One row per matched organization–bill–year in this snapshot, plus one metadata-only row per unmatched bill. |
| `orgs_more_than_six_bills.csv` | 10,769 matched rows for 622 organizations. The notebook filters for counts above the mean of about 5.86, so the operational cutoff is six or more observations. Each organization–bill pair is unique in this snapshot. |
| `622_firms_neighbors.csv` | A 622 × 622 numeric adjacency matrix with a leading `firm` column. Row and column labels are in the same order. Nonzero off-diagonal cells indicate shared bills. |
| Firm feature matrix | 573 organizations × 42 features after requiring a spending match. Features include summed issue-text length, counts by selected bill type, sponsor party and policy area, and aggregate spending. |

[`network.ipynb`](network.ipynb) loads the saved matrix, removes self-loops, and calculates NetworkX degree centrality. [`embeddings.ipynb`](embeddings.ipynb) aggregates narratives by organization, cleans and pools the text, and clusters spaCy token vectors. [`Cluster Analysis & PCA.ipynb`](<Cluster Analysis & PCA.ipynb>) one-hot encodes bill attributes before summing by organization. It fits eight-cluster K-means on the resulting unscaled features and standardizes the features for PCA.

## Findings

### Most organizations appear on only a few bills

Of 2,490 named organizations, **849 (34.1%)** appear on one bill and **1,868 (75.0%)** appear on five or fewer. The National Treasury Employees Union had the widest observed portfolio at **281 bills**. Among bills with a matched lobbying record, Health led the policy areas with **559 distinct bills**, followed by Crime and Law Enforcement (257) and Taxation (256).

![Distribution of organization bill counts, concentrated at the low end with a long right tail](docs/figures/bill-count-distribution.png)

### The overlap network is dense at the center

The graph contains **622 organizations and 16,779 undirected links** after removing self-loops. The U.S. Chamber of Commerce had the most neighbors (333), followed by the National Treasury Employees Union (212). Among the four highlighted companies, Amazon had 123 neighbors, Microsoft 92, Alphabet 75, and Meta 57. A link means both organizations appeared on the same bill. The underlying disclosures provide no direct evidence of coordination or shared positions.

![Shared-bill network with Amazon, Alphabet, Microsoft and Meta highlighted in red](docs/figures/shared-bill-network.png)

### Spending and portfolio breadth capture different aspects of lobbying

Using one spending aggregate per company, the archived exports give a Pearson correlation of **0.33** between spending and distinct bill count across 573 exact-name matches. Spending and network degree have a correlation of **0.43** across the 299 graph organizations with matched spending. These are descriptive estimates for the matched samples. The original policy-area spending and bill-count regressions in the merge notebook sum company totals after joining them onto bill rows. This repeats totals across bills and can inflate apparent spending, so those figures cannot establish bill- or policy-level expenditures.

| Organization | Distinct matched bills | Archived 2023 spending aggregate | Network neighbors |
| --- | ---: | ---: | ---: |
| Alphabet Inc | 19 | $10,940,000 | 75 |
| Amazon.com | 18 | $14,970,000 | 123 |
| Meta | 11 | $14,640,000 | 57 |
| Microsoft Corp | 27 | $7,447,616 | 92 |

### Exploratory clustering showed limited separation

The issue-text analysis clustered **tokens** from pooled organization narratives. The silhouette score peaked at about **0.073** across the tested range of 2–14 clusters, indicating weak separation in the embedding space. The token clusters provide limited evidence about organization-level portfolios.

![Silhouette score and inertia across candidate cluster counts for issue-text embeddings](docs/figures/embedding-parameters.png)

The firm-level K-means visualization showed overlapping groups and isolated points. Spending is in dollars and the other features are largely counts, so unscaled distances can be dominated by spending. The fitted K-means model assigns each included observation a label. The figure’s close or overlapping points should be read as weak visual separation. In standardized PCA, the first five components explain **45.3%** of feature variance. The first component loads heavily on House and Senate bills and major-party sponsorship, while the second emphasizes commerce, spending, and foreign trade.

![Cumulative proportion of standardized feature variance explained by the first five principal components](docs/figures/pca-variance.png)

## Reproducing the notebook workflow

The repository contains the five final notebooks, which match the submitted copies. The original project folder contains the CSVs and supporting notebooks. Start with the saved December 2023 exports to reproduce the historical analysis without refreshing source data.

1. Open Jupyter in the repository directory. The notebooks use Python with pandas, NumPy, Matplotlib, seaborn, brokenaxes, NetworkX, scikit-learn, spaCy and NLTK. Scraping and XML extraction also use requests, Beautiful Soup, tqdm and xmltodict. The text workflow uses spaCy’s `en_core_web_md` model and NLTK’s English stopwords and tokenizer data.
2. Extract `st1104_FinalProject_Data_And_Code.zip` or use the matching extracted folder. Place its five CSVs next to the notebooks. The text-analysis CSV, `orgs_more_than_six_bills.csv`, also exists at the top level of the project folder and can be regenerated by the merge notebook.
3. Run the merge notebook from the two saved inputs `bill_extraction_completion.csv` and `lobbying_results3_with_text.csv`. Supply the saved spending CSV for funding cells. Run the network notebook from the existing adjacency CSV, starting at its matrix load for the graph analysis. The earlier matrix-construction cells depend on exploratory state and a partial loop in the checked-in code.
4. Run the embeddings and clustering/PCA notebooks from their analysis inputs. Inspect the saved notebook output to compare the figures and model summaries with the historical results.
5. To rebuild the source extracts, use the supporting notebooks from the full project folder. Point the XML notebooks at `Archive/data/118_bills`, provide `bill_list.txt` to the scraper, and update its absolute Windows export path. The spending collector uses the older pandas `DataFrame.append` API. A fresh scrape depends on the source HTML and may produce different coverage.

### Data quality checks for a rerun

- **Raw CSV shape.** Confirm the expected headers, validate populated IDs and four-digit reporting years, and inspect rejected records. The text scrape CSV includes blank-header fields and malformed continuation records. The merged CSV also carries `Unnamed` columns from the archived text export and saved indices. Use named fields when reading it and preserve original snapshots for comparison.
- **Join cardinality.** Require unique normalized IDs on the metadata side and track scrape-only keys and bill-only keys. Check the matched output for duplicate `ID`, `Organization`, `Year` combinations before counting or projecting the data. The XML inventory and final metadata snapshot cover different numbers of bills.
- **Spending grain.** Keep client ID and reporting cycle through ingestion where possible. Track name-to-ID collisions and exact-name match coverage. Compute comparisons from one validated spending aggregate per organization and leave missing spending as missing.
- **Network and text integrity.** Check matrix dimensions, label order, and symmetry before converting to a graph. Preserve separators between organization documents when pooling text. The historical embedding notebook concatenates cleaned strings directly, which can join tokens across document boundaries.
