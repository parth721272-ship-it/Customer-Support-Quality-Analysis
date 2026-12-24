# Practical Mock Exam 1 | Customer Support Quality Analysis

**Author:** Parth Patel  
**Repository:** Practical Mock Exam 1  
**Analysis:** Customer Support Quality Analysis

## Business Objective
Analyze customer-support ticket records to compare resolution performance and service quality across support teams, departments, and channels.

## Business Questions
1. Which support team or department may need to improve resolution performance?
2. How does service quality vary by support channel?

## Dataset
- `data/raw/tickets.csv` — ticket-level records.
- `data/raw/teams.csv` — team and department lookup data.

The documented source contains 13 ticket rows, including one exact duplicate. The cleaned analysis uses 12 unique ticket records.

## Data Dictionary
**tickets.csv**
| Column | Meaning |
|---|---|
| `ticket_id` | Ticket identifier |
| `month` | Ticket month |
| `team_id` | Support team identifier |
| `channel` | Support channel |
| `resolution_hours` | Time to resolve a ticket |
| `satisfaction` | Customer satisfaction score (1–5) |

**teams.csv**
| Column | Meaning |
|---|---|
| `team_id` | Support team identifier |
| `team` | Support team name |
| `department` | Support department |

## Data Preparation
The documented workflow preserves raw files, removes the exact duplicate, checks data types, joins ticket records to the team lookup using `team_id`, and creates a breach flag.

## Metric Definition
A ticket is marked as an SLA breach when `resolution_hours > 24`. Exactly 24 hours is not a breach.

```text
SLA Breach Rate = Tickets resolved in more than 24 hours / Total tickets
```

## Tools
Excel, Power BI Desktop, MySQL 8.0, Python, pandas, Matplotlib, and Git/GitHub.

## Project Workflow
- **Excel:** Raw, Lookup, Clean, and Summary worksheets.
- **SQL:** Database setup and analytical queries.
- **Python:** Data loading, duplicate removal, merge, breach flag, summaries, and chart generation.
- **Power BI:** Ticket Count, Average Satisfaction, SLA Breach Rate, department comparison, monthly resolution trend, and channel slicer.

## Run Instructions
Install Python dependencies:
```bash
pip install -r requirements.txt
```

Run the analysis from the repository root:
```bash
python python/analysis.py
```

Run SQL scripts in order:
1. `sql/setup.sql`
2. `sql/queries.sql`

Open `powerbi/dashboard.pbix` in Power BI Desktop. Update local CSV paths in Power Query if required, then refresh the report.

## Repository Structure
```text
data/raw/       Source CSV files
excel/          Excel analysis workbook
sql/            Database setup and queries
python/         Python analysis script
powerbi/        Power BI report
outputs/        Exported analysis files and charts
```

## Video and References
A video URL and external references have not been supplied in this README. Add verified links here when available; no placeholder link is included.

## Authorship
Project work by Parth Patel, except where external resources are cited.