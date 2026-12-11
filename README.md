# What Drives Netflix Viewership?

**Netflix's own films win the launch. We wanted to know whether that's the label or just the films.**

Twice a year Netflix publishes how many hours the world spent on every title, but never *why* some films are watched far more than others. We cleaned and stacked seven of those reports (H1 2023 to H1 2026) in Google BigQuery, matched the films to Wikidata and MovieLens, and asked one question: is it the Netflix label that drives viewing, or just the kind of films Netflix makes?

It is mostly the label. But the advantage is short-lived, and the films that keep people watching are the ones Netflix buys.

![Average views per film as a share of the launch report, Netflix premieres vs licensed films](launch-fade.png)

**Explore it:** [website](https://a04-netflix-viewership.vercel.app) · [Tableau Story 1: When](https://public.tableau.com/views/A04_Netflix_Final/Story1) · [Tableau Story 2: What](https://public.tableau.com/views/A04_Netflix_Final/Story2) · [notebook](A04-What-Drives-Netflix-Viewership.ipynb)

---

## Five things we found

**Netflix premieres now own the top 10, but not the catalogue.** Licensed films held 1 to 3 top-10 spots in every report through H1 2025, and zero in the last two. Open it up to the top 100 and they still hold 42 to 51 spots in every report, and they bring in 59.9% of all film views.

**The launch advantage fades within six months.** Of the films first listed in H1 2024, a premiere keeps 34% of its launch views one report later, a licensed film 69%. Averaged over every launch, it is 29.6% against 50.3%. Even a #1 film rarely lasts: *Back in Action* went from #1 to #48 to #84 within a year. *KPop Demon Hunters* is the one #1 that held on, slipping only to #4.

**It really is the label, not the film.** If premieres only won because they are different films, the gap would close once we compared like with like. It doesn't. Premieres win in all 17 genres we could test (mystery by 11.2× per report), for the same directors (33.0M views on their Netflix films against 6.6M on their licensed ones, with 130 of 166 directors doing better on Netflix), and in all 13 countries. A German premiere draws about as much as an American one (22.5M against 23.4M).

**What makes a licensed film worth buying is age and box office.** A recent box-office hit (released 2010 or later, $100M+) gets 4.58M views per report, against 0.82M for an older, smaller film. Audience ratings don't add anything.

**Shows work the other way round.** Returning seasons carry 41.5% of all show hours, and a second season keeps 73 to 95% of the first season's audience. Limited series earn the most per title, 15.9M hours per report.

---

## A note on method

Premieres launch about 13 times bigger than licensed films (20.8M against 1.6M views in their first report). On raw views, every licensed line would look flat, so we track each film as a percentage of its own launch. That tells us who keeps their audience. It does not mean licensed films are bigger.

The biggest thing we can't rule out is placement. Netflix puts its own films on the home page and in the Top 10 row, and our data can't separate the label from that promotion. Holding genre, director and country fixed removes "different films" as an explanation, but not "better shelf space". Part of the premiere advantage may come from placement.

Two other limits. The reports are half-yearly, so a "launch" is a whole six-month report and we can't see week-by-week decay. And Netflix publishes no film id, so films were matched to Wikidata by title. That covers 3,339 films and 40% of film views, which is why the genre, director and country tests run on a subset.

---

## Dashboards

![Tableau Story 1: When, the launch and after](dashboard_story1.jpg)

![Tableau Story 2: What, is it really the label?](dashboard_story2.jpg)

Red is always a Netflix premiere and blue is always a licensed film. Story 1 follows films and shows after launch. Story 2 runs the three tests of the label (genre, director, country) and then turns to which licensed films pay off. Each story point is a saved view with its own caption, and clicking a country on the map filters the whole Story 2 dashboard.

---

## Data

| Source | What it gives us | Coverage |
|---|---|---|
| [Netflix "What We Watched" reports](https://about.netflix.com/en/news/what-we-watched-the-first-half-of-2026) | Hours viewed and views for every film and show | H1 2023 to H1 2026, 115,952 title rows after cleaning |
| [Wikidata](https://query.wikidata.org/) | Genre, director, country of origin, box office, age rating | CC0, 3,339 matched films |
| [MovieLens 32M](https://grouplens.org/datasets/movielens/32m/) | Average audience rating per film | GroupLens Research, research use only, not redistributed here |

![Entity relationship diagram](A04_ERD.png)

The raw data is not in this repo. The hard part was that the reports aren't built for analysis: 13 sheets with total and footnote rows mixed in, numbers stored as text, and the same film listed under slightly different titles across reports. We stacked and cleaned them into one row per film per report, logged every cleaning step, and checked column types before and after in `INFORMATION_SCHEMA`.

---

## Built with

- **Google BigQuery (SQL)** for cleaning, joining and every analysis query
- **Window functions** (`RANK()`, `LEAD()`) to follow each film from report to report
- **Tableau Desktop** for the two dashboards and stories, using relationships across six tables, LOD expressions, parameters, dashboard actions and story points
- **Tableau Public** to publish the dashboards and embed them on the website
- **Google Colab** as the shared notebook, connected to our BigQuery project
- **Vercel** to host the website, built with Claude Code

What the analysis involved:

- Stacking and cleaning 13 report sheets into one table
- Matching films to Wikidata by title and de-duplicating the matches
- Ranking films within each report and tracking them across reports
- Cohort retention: every film's views as a share of its launch report
- Like-for-like tests holding genre, director and country fixed
- Building one dashboard per question, then a story per dashboard

---

## What we'd do differently

- **Match films on a real id.** Title matching covers only 40% of film views. An IMDb or TMDb id would let the genre, director and country tests use most of the catalogue.
- **Try to separate the label from the shelf.** Data on home-page placement and Top 10 row appearances would let us test how much of the premiere advantage is promotion.
- **Use weekly data.** Netflix's weekly Top 10 lists would show how fast the launch fades, not just that it fades by the next report.

---

## Running it

`A04-What-Drives-Netflix-Viewership.ipynb` runs top to bottom in Google Colab. Run the setup cell to sign in to BigQuery, then *Runtime → Run all*. It reads from our team's BigQuery project `ba777-team-4`, so you need access to it, or you can load the three sources above into your own project.

---

## Team

Group A04: Hassan Imran Malik (project manager), Aashna Pathi, Albert Dorofeev, Eliza Bashirian.

Built for BA777, Business Analytics Toolbox, Questrom School of Business, Boston University, Fall 2026.

**My contribution:** the team-assignment analysis (Q6 to Q8) and the Tableau work: building the data model in Tableau, assembling both dashboards and stories with Albert, and publishing them to Tableau Cloud and Tableau Public for the website.

## AI disclosure

Generative AI tools were used for SQL and code assistance, Tableau guidance, the website, and drafting written sections. How each team member used AI is documented in the notebook's Generative AI Disclosure (Section 16). Every figure in this README was checked against the notebook output or the live dashboards.
