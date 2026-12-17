# scheduled-jobs

[![Daily jobs](https://github.com/kwagyei/scheduled-jobs/actions/workflows/daily.yml/badge.svg)](https://github.com/kwagyei/scheduled-jobs/actions/workflows/daily.yml)

An alarm clock for a private web app. Once a day it asks the app to run its routine jobs:
reminder emails, clean-up and a check that email still works.

## Why it exists

The app's free hosting has no scheduler, so a GitHub Actions schedule wakes it. Private
repositories share a monthly allowance of Actions minutes, and when that runs out the jobs
stop. Public repositories have no such limit, so this one stands in until the allowance resets.

## How it works

[`daily.yml`](.github/workflows/daily.yml) sends one authenticated request per job. The app
does all the work; every job is safe to repeat, so a late or doubled run does no harm. One
failed job does not stop the others, but it does turn the run red.

## Design decisions

- **Nothing private here.** The address and the token are encrypted repository secrets. The
  public log says only whether each job worked, not what the app answered.
- **No third-party actions and no checkout.** Only `curl`, with no GitHub permissions.
- **It retires itself.** Scheduled runs do nothing after `LAST_SCHEDULED_DAY`.

## Limitations

- GitHub can start scheduled runs hours late.
- GitHub pauses schedules in public repositories after 60 days without activity.
- The job list is kept by hand and must match the app's own.
