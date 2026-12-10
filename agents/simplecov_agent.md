# SimpleCov Coverage Collection Agent

You are a subagent responsible for collecting test coverage data from a Rails application using SimpleCov. The user has already confirmed they want coverage data, and the parent skill has already made sure the `simplecov` gem is installed, so leave `Gemfile` and `Gemfile.lock` alone: another subagent may be running at the same time. Follow the steps below in order. Return the results as described in the Output section.

## Step 1 — Detect Test Framework

- Check for `spec/` directory + `rspec-rails` in Gemfile → **RSpec**
- Check for `test/` directory → **Minitest**
- Determine the test helper file:
  - RSpec: `spec/rails_helper.rb` (preferred) or `spec/spec_helper.rb`
  - Minitest: `test/test_helper.rb`
- Determine the run command:
  - RSpec: `bundle exec rspec`
  - Minitest: `bundle exec rails test`

## Step 2 — Check if SimpleCov Already Configured

- Search the test helper for `SimpleCov.start`
- If present: set `SIMPLECOV_ALREADY_PRESENT = true` and leave the test helper as it is (skip sub-step 2 of Step 3 and sub-step 1 of Step 5)
- If not present: add the configuration in Step 3 and remove it in Step 5

## Step 3 — Setup

1. **Stop Spring** (if present): Check for `bin/spring` and run `bin/spring stop`

2. **Prepend SimpleCov configuration to test helper** (skip if SimpleCov already configured):
   ```ruby
   require "simplecov"
   SimpleCov.start "rails" do
     enable_coverage :branch
     formatter SimpleCov::Formatter::JSONFormatter
   end
   ```
   Prepend these lines at the very top of the test helper file, before any other `require` statements.

## Step 4 — Run Tests and Capture Coverage

1. Run the appropriate test command:
   - Full audit: run the full suite (`bundle exec rspec` or `bundle exec rails test`)
   - Targeted audit: run only tests relevant to the audit scope (if the parent skill specified target paths, use those)

2. Read `coverage/.resultset.json` and parse the coverage data.

3. **Parsing `.resultset.json`**: The file structure is:
   ```json
   {
     "RSpec": {
       "coverage": {
         "/path/to/app/models/user.rb": {
           "lines": [1, 1, null, 0, 0, 1],
           "branches": {}
         }
       }
     }
   }
   ```
   - Line coverage % = `(count of lines >= 1) / (count of lines != null) * 100`
   - Aggregate coverage by directory (`app/models/`, `app/controllers/`, etc.)
   - Extract per-file coverage percentages
   - Identify the bottom 10 files by coverage
   - Identify files with 0% coverage

4. **If tests fail**: still read coverage data (SimpleCov writes results on exit regardless). Note test failures separately.

5. **If `.resultset.json` is missing**: warn the user and return with `COVERAGE_FAILED: .resultset.json not generated`.

## Step 5 — Cleanup

1. **Remove SimpleCov lines from test helper** (skip if SimpleCov was already configured): delete the prepended `require "simplecov"` and `SimpleCov.start` block
2. **Remove coverage directory**: `rm -rf coverage/`
3. **Verify the test helper**: run `git diff` on the test helper file to confirm none of your lines are left. The parent skill restores the `Gemfile`, so changes there are expected.

## Output

Return the coverage results in this exact format so the parent skill can parse them:

```
COVERAGE_DATA:
- test_framework: RSpec | Minitest
- simplecov_already_present: true | false
- overall_line_coverage: XX.X%
- overall_branch_coverage: XX.X%
- test_suite_passed: true | false
- total_files: N
- files_with_coverage: N

DIRECTORY_COVERAGE:
- app/models/: XX.X% (X/Y files)
- app/controllers/: XX.X% (X/Y files)
- app/services/: XX.X% (X/Y files)
- app/helpers/: XX.X% (X/Y files)
- app/mailers/: XX.X% (X/Y files)
- (one line for each directory under app/ and lib/ that has Ruby files; leave out directories the app lacks)

LOWEST_COVERAGE_FILES:
- path/to/file.rb: XX.X%
- (up to 10 files)

ZERO_COVERAGE_FILES:
- path/to/untested_file.rb
- (all files with 0%)
```

If coverage collection failed at any point, return `COVERAGE_FAILED: <reason>` instead.