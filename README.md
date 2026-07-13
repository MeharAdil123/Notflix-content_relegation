Notflix – Old Content Relegation Framework

Business Problem:
A simulated Netflix-style platform ("Notflix") needed a data-driven way to decide which old content should be relegated. The brief: build a scoring framework based on total views, average rating, and completion rate — considering only content that has been live for at least 6 months and has a rating count of at least 300.

Approach:
Built entirely in T-SQL (SQL Server), using a modular pipeline of CTEs, each handling one part of the logic:
content_to_consider — Filters catalogue data to content live for 6+ months as of a reference date, using DATEDIFF.
content_views — Joins with consumption data and aggregates total view counts per title.
content_comp_rate — Computes average completion rate as a percentage of user watch duration vs. total content duration.
rating_value — Converts categorical ratings (AWESOME, GOOD, BAD, etc.) into a numeric scale using a CASE statement, excluding unrated/dismissed sessions.
content_rating — Aggregates numeric ratings per content to get an average rating and rating count.
The final query joins all four CTEs together on content_id, applying the business threshold (300+ views) to produce a clean, ranked list of content eligible for relegation.

Key SQL Concepts Used:
Common Table Expressions (CTEs) for modular, readable logic
Multi-table joins across catalogue, consumption, and rating datasets
Aggregate functions (SUM, COUNT, AVG)
Conditional logic (CASE) for categorical-to-numeric conversion
Date functions (DATEDIFF) for time-based filtering

Outcome:
Successfully translated an open-ended business requirement into a structured, threshold-based decision framework — returning 272 qualifying rows ranked by viewership, completion rate, and rating, giving a clear basis for content relegation decisions.
