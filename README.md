# iThink Daily Question

A 10-round thinking game: an AI gives a confident answer, the player spots what it missed.

Everything is in `index.html`. Scores go to Supabase if `SB_URL` and `SB_KEY` are set near the top of the script; leave them blank to turn tracking off.

## Reading the results

Run these in the Supabase SQL Editor.

**Overview**

```sql
with g as (
  select game, player, count(*) as rounds, sum(points) as score
  from picks group by game, player
)
select count(distinct player) as testers,
       count(*) as games_started,
       count(*) filter (where rounds = 10) as games_finished,
       round(avg(score) filter (where rounds = 10), 1) as avg_score_out_of_30
from g;
```

**Came back on another day (Melbourne time)**

```sql
select count(*) as returning_players from (
  select player from picks
  group by player
  having count(distinct (created_at at time zone 'Australia/Melbourne')::date) > 1
) x;
```

**Share who found the best critique, by round**

```sql
select round, count(*) as answers,
       round(100.0 * avg((points = 3)::int)) as pct_best
from picks group by round order by round;
```
