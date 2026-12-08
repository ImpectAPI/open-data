# IMPECT Open Data <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/ImpectAPI/open-data/blob/main/img/impect_logo_white.svg"><source media="(prefers-color-scheme: light)" srcset="https://github.com/ImpectAPI/open-data/blob/main/img/impect_logo_black.svg"><img alt="Impect Logo" src="https://github.com/ImpectAPI/open-data/blob/main/img/impect_logo_white.svg" align="right" height="40"></picture>

This repository provides open-access football event data from **Impect**, a leading provider of football analytics and event data. The dataset includes detailed match event data, focusing on key performance indicators such as bypassed opponents and other advanced metrics.

## Dataset Overview

- **Source**: [Impect](https://www.impect.com)
- **Format**: JSON
- **Coverage**:
  - Bundesliga 2023/24
- **Data Points**:
  - Event Data
  - Event KPIs
  - Player KPIs (Match Aggregates)
  - Team Lineups & Substitutions
  - Match Info
  - Player Info
  - Squad Info
  - Country List
  - Iteration List
  - KPI Definitions

## Data Versions

| Version | Where | Notes |
|---------|-------|-------|
| **v2.0** | [`v2`](https://github.com/ImpectAPI/open-data/tree/v2) branch, tag [`v2.0`](https://github.com/ImpectAPI/open-data/releases/tag/v2.0) | All matches recalculated, new event IDs, additional fields. |
| **v1.0** | `main` branch, tag [`v1.0`](https://github.com/ImpectAPI/open-data/releases/tag/v1.0) | Initial release. |

v2.0 will become the default on `main` once a kloppy release supports it. See [`CHANGELOG.md`](CHANGELOG.md) for all changes, including breaking ones.

To work with v2.0 now, clone the `v2` branch:

```sh
git clone --branch v2 https://github.com/ImpectAPI/open-data.git
```

With kloppy, load v2.0 with `impect.load()` from the `v2` branch, since `impect.load_open_data()` reads from `main`. This requires a kloppy version that includes [PySport/kloppy#666](https://github.com/PySport/kloppy/pull/666):

```python
from kloppy import impect

base_url = "https://raw.githubusercontent.com/ImpectAPI/open-data/v2/data"
match_id = 122840

events = impect.load(
    event_data=f"{base_url}/events/events_{match_id}.json",
    lineup_data=f"{base_url}/lineups/lineups_{match_id}.json",
    squads_data=f"{base_url}/squads/squads_743.json",
    players_data=f"{base_url}/players/players_743.json",
)
```

## How to Use the Data

1. **Clone the Repository**
   ```sh
   git clone https://github.com/ImpectAPI/open-data.git
   ```
2. **Navigate to the Project Folder**
   ```sh
   cd open-data
   ```
3. **Load Data in Python (Example)**
   ```python
   import pandas as pd
   
   # read data
   df = pd.read_json("data/events/events_122838.json")
   
   # print first 5 rows to console
   print(df.head())
   ```

## How to Use the Data with [Kloppy](https://kloppy.pysport.org/)

[Kloppy](https://kloppy.pysport.org/) by [PySport](https://pysport.org/) is _the_ industry standard open-source fooball data standardization package. Kloppy simplifies football data processing by offering a single place to [**load**](https://kloppy.pysport.org/user-guide/loading-data/impect/), [**filter**](https://kloppy.pysport.org/user-guide/getting-started/#filtering-data), [**transform**](https://kloppy.pysport.org/user-guide/transformations/coordinates/) and [**export**](https://kloppy.pysport.org/user-guide/exporting-data/) your football data in a standardized way. 

To get started with the open dataset simply,
 
1. **Install Kloppy**
   ```sh
   pip install kloppy>=3.18.0
   ```
   
2. **Load the data**
   ```python
   from kloppy import impect

   events = impect.load_open_data(match_id=122840)
   ```

   To load other, non-open data use `impect.load()` instead.

3. **Filter, Transform and Export**
    ```python
    df = (
        events.transform(
            to_orientation="STATIC_HOME_AWAY"
        )  # now, the home team always attacks left to right
        .filter(lambda event: event.period.id == 1)  # only keep frames from the first half
        .to_df(
            engine="polars"
        )  # convert to a Polars DataFrame, or use engine="pandas" for a Pandas DataFrame
    )
    ```

## Data Structure

The dataset is organized as follows:

```
open-data/
│-- data/
│   │-- events/               # Contains all in-game events. The filename contains the match ID.
│   │-- events_kpis/          # KPIs on event level for the above event data. The filename contains the match ID.
│   │-- lineups/              # Team lineups and substitutions. The filename contains the match ID.
│   │-- matches/              # Match metadata. The filename contains the iteration ID.
│   │-- player_kpis/          # KPI aggregates per player per position per match including play duration. The filename contains the match ID.
│   │-- players/              # Player master data. The filename contains the iteration ID.
│   │-- squads/               # Squad master data. The filename contains the iteration ID.
│   │-- countries.json        # List of countries.
│   │-- iterations.json       # Iterations of competitions.
│   │-- kpi_definitions.json  # Definitions of key performance indicators (KPIs).
```

For detailed information on data structure and format, please refer to [`Documentation.pdf`](https://github.com/ImpectAPI/open-data/tree/main/Documentation.pdf).

## Using the Data

The data is free to use for **non-commercial research, teaching and personal analysis**. By accessing the data, you agree to our Terms of Use in [`LICENSE.pdf`](https://github.com/ImpectAPI/open-data/tree/main/LICENSE.pdf). They apply to all versions of the open data, are the complete agreement, and need no registration. This section is a summary; the Terms of Use are binding.

**You may:**

- Download the data and store copies, including in private cloud storage and backups.
- Clean, transform and combine the data and keep the derived tables privately.
- Train, validate and evaluate your own statistical and machine-learning models, and keep the model parameters.
- Process the data with third-party tools and AI services, as long as the service does not get the right to use the data for its own purposes (e.g. to train its models).
- Let collaborators, supervisors or auditors work with the data on your behalf.
- Use the data in teaching. Participants download the data themselves from this repository.
- Publish aggregated results such as statistics, visualisations, findings and model evaluations, crediting IMPECT (see below).

**You may not:**

- Redistribute, publish, sell or share the data, or derived tables from which individual events can be reconstructed.
- Use the data, derived data or models trained on it for any commercial purpose. **This includes sports betting of any kind, including personal betting.** IMPECT does not grant commercial licences for the open data.
- Use the data to replicate or reverse engineer IMPECT's proprietary metrics and models, such as Packing, Expected Goals or Expected Passes. Building and evaluating your own models is fine.

**Attribution:** credit **IMPECT** as the data source in anything you publish and use our logo from the [`img`](https://github.com/ImpectAPI/open-data/tree/main/img) folder.

**If access is revoked:** IMPECT can revoke access at any time. You must then delete the data and all derived data, including model parameters. Results you have already published can stay online.

**Personal data:** the data contains personal data of players. You are responsible for processing it in line with the GDPR and other data protection laws.

**No individual permissions:** we do not issue individual permissions, confirmations or exceptions, and we cannot provide additional data, other formats or API access. If your use is covered by the points above, you do not need to ask us.

## Share Your Work!

We encourage users to publish their work using this dataset! Whether it's a blog post, a research paper, a visualization, or an analysis, we'd love to see how you're using the data. Tag Impect on social media to share your insights:

- **X (formerly Twitter):** [@impect_official](https://x.com/impect_official)
- **BlueSky:** [@impect-official.bsky.social](https://bsky.app/profile/impect-official.bsky.social)
- **LinkedIn:** [Impect on LinkedIn](https://www.linkedin.com/company/impect-gmbh)

Join the community and showcase your findings to fellow analysts, researchers, and football enthusiasts!

## Contribution

We welcome contributions to improve data accessibility and documentation! Feel free to submit pull requests or report issues in the [Issues](https://github.com/your-username/impect-open-data/issues) section.

## Contact

For questions about the dataset that the [Terms of Use](#using-the-data) and [`Documentation.pdf`](https://github.com/ImpectAPI/open-data/tree/main/Documentation.pdf) do not answer, please reach out to:
- **Impect Website**: [www.impect.com](https://www.impect.com)
- **Email**: [thomas.walentin@impect.com](mailto:thomas.walentin@impect.com)
- **Email**: [florian.schmitt@impect.com](mailto:florian.schmitt@impect.com)

---

🚀 *Happy Analyzing!*