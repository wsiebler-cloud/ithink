# iThink Daily

One puzzle a day. An AI gives confident advice and the player taps the line where it goes wrong. Three tries, with a clue after the first miss. Stats and streak are saved in the browser.

Everything is in `index.html`.

- **Launch day**: set `LAUNCH_DATE` near the top of the script. Everyone gets puzzle #1 that day, and changing it starts everyone (stats, streaks, tracking) fresh.
- **Puzzles** are the `P` array at the top of the script. `c` holds the AI's lines, `k` is the index of the line where it breaks, and `f` holds the reply shown for each wrong tap. Puzzle #1 is on `LAUNCH_DATE`. After the last puzzle the list starts again from the top, so add new ones to the end.
- **Preview** any puzzle without affecting your stats: `?day=5`.
- **Tracking** sends one row per finished puzzle to Supabase (`picks` table), and only from the live github.io site. `game` = `daily-<LAUNCH_DATE>-N`, `round` = N, `points` = 3 (caught first try), 2, 1, or 0 (got away). Rows from the old 10-round version have other `game` values and are filtered out below. To see only the current launch, change `'daily-%'` to e.g. `'daily-2027-01-05-%'`.
- **Everyone today** after each game comes from the `puzzle_stats` function (counts only, shown once a puzzle has 5+ plays).

## Reading the results

Run these in the Supabase SQL Editor.

**Overview**

```sql
select count(distinct player) as players,
       count(*) as plays,
       round(100.0 * avg((points > 0)::int)) as pct_caught,
       round(100.0 * avg((points = 3)::int)) as pct_first_try
from picks where game like 'daily-%';
```

**By puzzle (too hard or too easy?)**

```sql
select round as puzzle, count(*) as plays,
       round(100.0 * avg((points > 0)::int)) as pct_caught,
       round(avg(points), 1) as avg_points
from picks where game like 'daily-%'
group by round order by round;
```

**Came back on another day (Melbourne time)**

```sql
select count(*) as returning_players from (
  select player from picks where game like 'daily-%'
  group by player
  having count(distinct (created_at at time zone 'Australia/Melbourne')::date) > 1
) x;
```

## Keeping Supabase awake

`.github/workflows/supabase-ping.yml` runs a read-only query every day so the free Supabase project doesn't pause. It adds no rows. GitHub switches off scheduled jobs in a public repo after 60 days without a commit. If that happens, re-enable it under **Actions → Supabase daily ping**.
