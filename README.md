[![CodeMind: Software Engineering Market Data](https://jobs.codemind.site/brand/github/software-engineering-market-data-banner.jpg)](https://jobs.codemind.site/career-insights?utm_source=github-market-data)

# Software Engineering Market Data

Aggregated statistics on the software engineering job market: hiring by role and country, salaries, skills demand and remote work. Counted every day by [CodeMind](https://jobs.codemind.site/?utm_source=github-market-data) from the software jobs it reads on employers' own career sites and job boards. Free to reuse under [CC BY 4.0](LICENSE) with credit to CodeMind.

| Snapshot 2026-12-27 | |
|:--|--:|
| Open software jobs | **110,994** |
| New in the last 7 days | **11,322** |
| Remote | **20.1%** |
| Jobs stating a salary | **38.7%** |
| Median stated salary (yearly, USD) | **$140,700** |

## Highlights: 2026-11-28 to 2026-12-27 against the 30 days before

- **Growing roles:** Full Stack (+3.1 points of new postings, 14.4%), ML / AI (+3 points of new postings, 11.4%), DevOps / SRE (+2.7 points of new postings, 14.8%).
- **Shrinking roles:** Software Engineer (-10.6 points), QA / Test (-1.2 points).
- **Rising skills:** Secure Coding (1.6% → 2.5% of jobs), Bootstrap (0.7% → 1% of jobs), Api Security (0.8% → 1.1% of jobs), Candidate Experience (0.7% → 1% of jobs), jQuery (0.7% → 1% of jobs).
- **Remote work:** 19.2% of new postings in the last 30 days, 21.5% in the 30 before.

Read more in the [December 2026 report](reports/2026/2026-12.md).

## Datasets

| File | What it holds | Rows |
|:--|:--|--:|
| [data/hiring-by-role.csv](data/hiring-by-role.csv) | Open jobs by role, and each role's share of new postings in the last 30 days against the 30 before. | 11 |
| [data/salary-by-role.csv](data/salary-by-role.csv) | Yearly salary percentiles (25th, median, 75th, US dollars) by role and level, where at least 30 postings state one. | 93 |
| [data/hiring-by-country.csv](data/hiring-by-country.csv) | Open jobs by country, with the median stated salary where at least 30 postings state one. | 15 |
| [data/skills-demand.csv](data/skills-demand.csv) | The 50 skills jobs ask for most, and the skills rising and falling fastest. | 78 |
| [data/remote-work-trends.csv](data/remote-work-trends.csv) | Remote, hybrid and on-site shares of open jobs, one row a day. | 31 |

Every file is rewritten daily from the latest snapshot; `snapshot_date` says which. How each number is counted, and its limits: [METHODOLOGY.md](METHODOLOGY.md).

## Explore on CodeMind

- [Software engineer salaries](https://jobs.codemind.site/career-insights/salaries?utm_source=github-market-data) by role, level and country.
- [Skills in demand](https://jobs.codemind.site/career-insights/skills?utm_source=github-market-data) and how they change.
- [Job market trends](https://jobs.codemind.site/career-insights/market?utm_source=github-market-data): roles, countries and remote work.
- [Research reports](https://jobs.codemind.site/reports?utm_source=github-market-data), such as what software job application forms ask.
- [Developer API](https://jobs.codemind.site/developers?utm_source=github-market-data) for job data in your own app.

## How to cite

CodeMind (2026). *Software Engineering Market Data*, snapshot 2026-12-27. https://github.com/codemind-hq/software-engineering-market-data. Licensed under CC BY 4.0.

## License

The data files, reports and documentation in this repository are licensed under the [Creative Commons Attribution 4.0 International License](LICENSE) (CC BY 4.0): share and adapt them, commercially too, with credit to CodeMind and a link here. The job listings on CodeMind and CodeMind's source code are not part of this licence.

⭐ Star the repo to follow the numbers, and [follow CodeMind on GitHub](https://github.com/codemind-hq) for the job lists.
