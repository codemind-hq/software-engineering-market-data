# Methodology

These numbers come from the daily Career Insights snapshot that [CodeMind](https://jobs.codemind.site/?utm_source=github-market-data) takes of the software jobs it lists. The site's own page on the method, with the day's coverage: [Career Insights methodology](https://jobs.codemind.site/career-insights/methodology?utm_source=github-market-data).

## What is counted

- **Jobs:** every software job the site lists that is open on the snapshot day, read from employers' own career sites and applicant tracking systems and from job boards. A posting found on several sites is counted once.
- **Trends:** postings dated in the last 30 days (2026-11-11 to 2026-12-10) against the 30 days before (2026-10-12 to 2026-11-10), closed jobs from those windows included, so a share change is not an artefact of jobs closing.
- **Roles and levels:** read from each job's title and description into the site's fields (Backend, Frontend, Data, ML / AI and so on) and levels.
- **Countries:** the countries a job is located in or, for a remote job, open to.
- **Skills:** the skills each description asks for, matched against CodeMind's skills dictionary. Shares are of the jobs whose description names any skill.
- **Salaries:** the middle of the yearly range a posting states, converted to US dollars; hourly and monthly rates are read as a year, implausible figures are dropped. A percentile is published only where at least 30 postings state a salary.

## Limits

- The jobs are the ones CodeMind finds: coverage is strongest for the United States and for English-language postings, so country shares describe the sample, not the world.
- Fewer than half of postings state a salary, and the ones that do are skewed toward places whose laws require it (several US states, parts of Europe).
- Roles, levels and skills are read by rules and a language model, and some are wrong; the counts are large enough that single errors move little.
- A snapshot is one day; the trend files are as long as the snapshots kept.

## What is not here

No job, employer name or posting text is published: only counts, shares and salary percentiles. Salaries are given by role and level, or by country, and not in finer cells. Individual jobs are on [CodeMind](https://jobs.codemind.site/?utm_source=github-market-data) and through its [Developer API](https://jobs.codemind.site/developers?utm_source=github-market-data).
