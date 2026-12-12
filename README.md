# TMDB Movie Financial Dashboard | Power BI

A portfolio project by Abdallah Gaber (credited as Boda Gaber in the report).

## The problem I wanted to solve

A movie can earn a lot at the box office and still deliver a weak return on its budget. I built this report to answer three questions: Which films performed well after accounting for budget? How do results differ by genre, language, and production company? And which individual films are behind the biggest losses?

## How I approached it

I modeled 4,803 TMDB films in Power BI, linking each film to its genres, languages, production companies, and production countries. I used DAX to compare revenue, budget, estimated profit (revenue minus budget), and ROI (estimated profit divided by budget). I added filters and page navigation so readers can move from the big picture to the films behind the numbers.

## What each page shows

- [Overview](image_2026-12-12_20-02-00.jpg): Key figures for the highlighted film, ratings for the top 10 films by revenue, and revenue trends over time.
- [Movie Industry Insights](image_2026-12-12_20-02-32.jpg): Compare budgets and financial results by genre, language, or production company.
- [Financial Loss Insights](image_2026-12-12_20-03-09.jpg): Trace losses from the total down to rating groups, production countries, and individual films.

## How to read the numbers

Estimated profit here is not studio profit. Films can appear in more than one group, so group totals shouldn't be added together. In the current screenshots, the highlighted film is ranked by estimated profit despite the revenue label, and the loss table's ROI total adds individual percentages, so it isn't an overall return.

This repository includes screenshots only. The Power BI file and source dataset are not included.
