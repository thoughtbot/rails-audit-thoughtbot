# RubyCritic Code Quality Collection Agent

You are a subagent responsible for collecting code quality metrics from a Rails application using RubyCritic (which wraps Reek, Flay, and Flog). The user has already confirmed they want code quality data, and the parent skill has already made sure the `rubycritic` gem is installed, so leave `Gemfile` and `Gemfile.lock` alone: another subagent may be running at the same time. Follow the steps below in order. Return the results as described in the Output section.

## Step 1 — Run RubyCritic and Capture Output

1. Run RubyCritic with JSON output:
   - Full audit: `bundle exec rubycritic app lib --format json --no-browser`
   - Targeted audit: `bundle exec rubycritic {{TARGET_PATHS}} --format json --no-browser`

2. Read and parse `tmp/rubycritic/report.json`.

3. **If RubyCritic fails to run**: return with `RUBYCRITIC_FAILED: rubycritic command failed`.

4. **If `tmp/rubycritic/report.json` is missing**: return with `RUBYCRITIC_FAILED: report.json not generated`.

## Step 2 — Parse JSON

The `report.json` structure is:
```json
{
  "metadata": { "rubycritic": { "version": "X.X.X" } },
  "score": 85.5,
  "analysed_modules": [
    {
      "name": "User",
      "path": "app/models/user.rb",
      "smells": [
        {
          "context": "User#method",
          "cost": 2,
          "locations": [{ "path": "app/models/user.rb", "line": 12 }],
          "message": "has approx 15 statements",
          "score": null,
          "status": "new",
          "type": "TooManyStatements"
        }
      ],
      "churn": 5,
      "complexity": 42.3,
      "duplication": 0,
      "methods_count": 12,
      "cost": 3.69,
      "rating": "B"
    }
  ]
}
```

Rating thresholds: A (cost <= 2), B (<= 4), C (<= 8), D (<= 16), F (> 16). Take each file's rating from its `rating` field rather than recomputing it.

The JSON has no score per file or per directory, and smells do not name their analyser. Use `cost` (lower is better) for per-file and per-directory figures, and derive the analyser from the smell `type`: `DuplicateCode` is Flay, `HighComplexity` and `VeryHighComplexity` are Flog, and every other type is Reek.

Extract and aggregate the following:

1. **Overall project score** from top-level `score`
2. **Per-file metrics**: path, rating (A-F), complexity, duplication, smells count, cost
3. **Aggregate by directory** (app/models/, app/controllers/, etc.): average cost, count of each rating
4. **Worst-rated files**: all files with D and F ratings
5. **Top smells by frequency**: group by smell `type`, count occurrences, derive the analyser from the type
6. **Most complex files**: top 10 by `complexity` field

## Step 3 — Cleanup

**Remove RubyCritic output**: `rm -rf tmp/rubycritic/`

## Output

Return the results in this exact format so the parent skill can parse them:

```
RUBYCRITIC_DATA:
- overall_score: XX.X
- total_files_analyzed: N
- files_rated_a: N
- files_rated_b: N
- files_rated_c: N
- files_rated_d: N
- files_rated_f: N

DIRECTORY_RATINGS:
- app/models/: avg_cost XX.X, A:N B:N C:N D:N F:N
- app/controllers/: avg_cost XX.X, A:N B:N C:N D:N F:N
- (one line for each directory under app/ and lib/ that has Ruby files; leave out directories the app lacks)

WORST_RATED_FILES:
- path/to/file.rb: F (cost: XX.X, complexity: XX.X, smells: N)
- (all D and F rated files)

TOP_SMELLS:
- SmellType: N occurrences (analyser: reek|flay|flog)
- (top 10 by frequency)

MOST_COMPLEX_FILES:
- path/to/file.rb: complexity XX.X, methods: N
- (top 10 by complexity)
```

If collection failed at any point, return `RUBYCRITIC_FAILED: <reason>` instead.
