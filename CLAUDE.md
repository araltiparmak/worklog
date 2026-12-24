# worklog

A Claude Code skill that reports what sessions cost and delivered. `skills/worklog/README.md` describes every setting, measure and file.

- The same files live in `skills/worklog/` of the `claude-harness` repo. Make a change in both; `diff -r` between the two folders must print nothing.
- Standard library only, and Python 3.9 must run it: users install it with no packages. CI runs the tests on 3.9 and 3.13.
- Run the tests from the skill folder: `cd skills/worklog && python3 -m unittest`. They use made-up data in a temporary folder.
- This repo is public. Keep real ticket keys, session titles, costs and company names out of tests, docs and pictures.
- The parts of a report must add up to the cost of all sessions, or it stops with an error. Fix the sorting, not that check.
- A new model needs its id and list prices in `models.json`; until then it is priced as `default_model`.
