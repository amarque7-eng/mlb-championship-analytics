# Building a Championship Team: A Data-Driven MLB Strategy

**Author:** Antonio Marquez  
**Institution:** University of Notre Dame  
**Course:** Sports Analytics  
**Date:** February 2026

---

## Overview

This project uses 10 years of World Series data (2015-2024) to identify the player archetypes that win championships, discover market inefficiencies in MLB free agency and trades, and construct a championship-caliber roster for the Kansas City Royals at a fraction of typical costs.

**Key Finding:** Championship teams prioritize "Contact Hitters with Pop" — players who combine low strikeout rates (<20%) with above-average power. Teams built around this archetype win **56.5%** of their games compared to **41.4%** for power-only lineups.

---

## Project Highlights

### 1. K-Means Clustering Analysis
- Analyzed **206 player-seasons** from World Series participants
- Identified **5 distinct player archetypes** using unsupervised machine learning
- Discovered that "Contact Hitters with Pop" occupy **46%** of the most critical batting positions (1-5)

### 2. Market Inefficiency Analysis
- Evaluated **all 300+ PA hitters** in 2024 MLB season
- Created a **Value Score = Performance / Salary** metric
- Identified the pre-arbitration window (Years 1-3) as providing **50-100x more value per dollar** than free agency

### 3. Real-World Application
- Constructed a **2025 Kansas City Royals roster** using data-driven insights
- Total cost: **$38.5M** for position players
- **80-90% cheaper** than average World Series team while maintaining championship-caliber offense

---

## Repository Contents

```
├── baseball_championship_analysis_COMPLETE.qmd    # Main analysis (Quarto document)
├── README.md                                       # This file
├── data/
│   ├── Salaries_with_position_2024.csv            # Player salary data
│   └── mlb_free_agents_2025.csv                   # Free agent market data
└── outputs/
    ├── cluster_visualizations/                    # PCA plots, heatmaps
    ├── value_analysis_charts/                     # Performance vs salary plots
    └── final_roster_recommendations/              # KC Royals build strategy
```

---

## Methodology

### Data Collection
- **Source:** MLB API via `baseballr` R package
- **Sample:** All World Series starters (2015-2024)
- **Features:** OPS, OBP, SLG, BB%, K%, ISO (Isolated Power)
- **Sample Size:** 206 qualified players (100+ plate appearances)

### Clustering Approach
**Algorithm:** K-means clustering with k=5  
**Feature Selection:**
- On-Base Percentage (OBP)
- Slugging Percentage (SLG)
- Walk Rate (BB%)
- Strikeout Rate (K%)
- Isolated Power (ISO = SLG - AVG)

**Validation:** Silhouette analysis (avg width = 0.251)

### Value Calculation
```
Contact-Pop Score = Performance matching championship archetype (0-100)
Salary = 2024 actual salary from Spotrac
Value Score = Contact-Pop Score / Salary (millions)
```

---

## Key Findings

### 1. Player Archetypes in Championship Teams

| Archetype | % of Lineup | Avg OPS | Avg K% | Avg ISO | Win Rate |
|-----------|-------------|---------|--------|---------|----------|
| Contact Hitters with Pop | 28% | .858 | 15.0% | .204 | 56.5% |
| MVP-Level Hitters | 9% | .993 | 13.6% | .300 | 62.1% |
| Modern Power Hitters | 25% | .789 | 25.6% | .212 | 41.4% |
| Patient Contact Hitters | 13% | .719 | 12.2% | .142 | 48.8% |
| Bench/Defense Players | 24% | .688 | 20.0% | .139 | 38.2% |

### 2. Lineup Construction Patterns

**Positions 1-5 (Heart of the Order):**
- 46% Contact Hitters with Pop
- 25% Modern Power Hitters
- 16% MVP-Level Hitters
- 8% Patient Contact Hitters
- 5% Bench/Defense Players

**Key Insight:** Championship teams fill their most important batting positions with players who make consistent contact AND hit for power, rather than pure sluggers.

### 3. Market Inefficiencies

**Pre-Arbitration Players (Years 1-3):**
- Salary: $720K - $800K (league minimum)
- Top performers produce at .750+ OPS
- Value Score: 50-100 (50-100x more efficient than free agents)

**Example:** Jose Miranda (Twins)
- OPS: .761 | K%: 15.2% | ISO: .167
- Salary: $720,000
- Value Score: 97.2 (Extreme Value)

---

## Kansas City Royals 2025 Roster Construction

### Final Lineup

| Position | Player | Method | Salary | OPS | Rationale |
|----------|--------|--------|--------|-----|-----------|
| C | Salvador Perez | Core | $20.0M | .771 | Franchise cornerstone |
| 1B | Vinnie Pasquantino | Core | $0.8M | .761 | Pre-arb value |
| 2B | Michael Massey | Core | $0.8M | .743 | Pre-arb value |
| SS | Bobby Witt Jr. | Core | $3.2M | .977 | MVP candidate |
| 3B | Jose Miranda | Trade | $0.72M | .761 | Twins rebuilding |
| LF | Brendan Donovan | Trade | $0.8M | .759 | Cardinals excess |
| CF | Jesse Winker | Free Agent | $7.5M | .765 | Breakout candidate |
| RF | Ramon Laureano | Free Agent | $4.0M | .748 | Breakout candidate |
| DH | David Fry | Trade | $0.7M | .804 | Guardians excess |

**Total Cost:** $38.52M  
**Projected Team OPS:** .780-.800  
**Savings vs Avg WS Team:** 81%

### Trade Packages

| Player | From Team | Estimated Cost |
|--------|-----------|----------------|
| Jose Miranda | Minnesota Twins | Top 25 prospect OR MLB-ready arm |
| Brendan Donovan | St. Louis Cardinals | #20-25 prospect |
| David Fry | Cleveland Guardians | MLB utility player OR #25 prospect |

---

## Technologies Used

- **R** (v4.3+)
- **Quarto** - Reproducible document generation
- **baseballr** - MLB API access
- **tidyverse** - Data manipulation
- **cluster** - K-means clustering
- **factoextra** - Cluster visualization
- **ggplot2** - Data visualization

---

## How to Run This Analysis

### Prerequisites
```r
install.packages(c(
  "baseballr", "tidyverse", "cluster", 
  "factoextra", "viridis", "patchwork"
))
```

### Render the Analysis
```bash
# Option 1: Using Quarto CLI
quarto render baseball_championship_analysis_COMPLETE.qmd

# Option 2: In RStudio
# Open .qmd file and click "Render"
```

### Output
- HTML report with interactive visualizations
- All tables, charts, and statistical analyses
- Complete methodology and findings

---

## Key Visualizations

### 1. K-Means Cluster PCA Projection
Shows how the 5 player archetypes separate in 2D space based on their offensive profiles.

### 2. Lineup Position Heatmap
Displays which player types appear most frequently in each batting order position (1-9) on championship teams.

### 3. Value Analysis Scatter Plot
Plots all MLB players by salary vs performance, highlighting extreme value opportunities.

### 4. Cluster Distribution Boxplots
Compares OPS, K%, BB%, and ISO across the 5 identified player archetypes.

---

## Research Questions Answered

### Q1: Do championship teams have high-OBP leadoff hitters?
**Yes.** 64% of championship leadoff hitters are either "Contact Hitters with Pop" or "Patient Contact Hitters" — both archetypes with above-average on-base skills.

### Q2: How much power is concentrated in the 3-5 spots?
**Substantial.** 87% of positions 3-5 are filled by players with ISO ≥ .180 (above-average power). However, 46% are Contact Hitters with Pop rather than pure sluggers.

### Q3: Are bottom-order hitters more contact-oriented or defensive specialists?
**Defensive specialists dominate.** Positions 7-9 feature 44% Bench/Defense Players, suggesting championship teams prioritize defense and depth over maintaining offensive production throughout the lineup.

---

## Limitations

- **Offense-only focus:** Does not account for defensive value, baserunning, or pitching
- **Park factors not considered:** Some stadiums inflate/suppress offensive statistics
- **Survivor bias:** Only analyzes World Series participants, not all playoff teams
- **Small sample for breakout model:** Breakout events are rare, limiting predictive power
- **Static analysis:** Assumes 2024 market conditions remain constant

---

## Future Research Directions

1. **Incorporate defensive metrics** (Outs Above Average, DRS, Statcast data)
2. **Expand to all playoff teams** (not just World Series winners)
3. **Add park factor adjustments** for context-neutral statistics
4. **Develop pitching equivalent** of this analysis
5. **Create dynamic dashboard** for real-time roster optimization
6. **Weight recent seasons more heavily** to account for game evolution

---

## Citations & Data Sources

- **MLB Statistics:** Official MLB API via baseballr package
- **Salary Data:** Spotrac salary database (2024 season)
- **Free Agent Data:** MLB Free Agent Tracker (2024-2025)
- **Methodology Reference:** K-means clustering approach adapted from sports analytics literature

---

## Contact

**Antonio Marquez**  
University of Notre Dame  
Email: amarque7@nd.edu 
LinkedIn: www.linkedin.com/in/antonio-marquez-
GitHub: @amarque7-eng


---

## License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## Acknowledgments

- University of Notre Dame Sports Analytics Program
- Professor Barron for guidance and feedback
- MLB API and baseballr package maintainers
- Spotrac for comprehensive salary data
- Kansas City Royals (future 2026 World Series Champions!)

---

**Last Updated:** February 2026

