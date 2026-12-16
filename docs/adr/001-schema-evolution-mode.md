# ADR 001: Fail on unexpected source fields

## Context
Problem: sources can add fields without notice; This is an AML feed and 
hence all changes needs to be tracked 

## Options considered
Auto Loader has five schema evolution modes. We considered three:
addNewColumns, rescue and failOnNewColumns.

If nothing is specified, Auto Loader uses addNewColumns (because we let it
infer the schema). A new column makes the run fail once; Auto Loader adds the
column to its schema, and the next run continues. In our framework the new
column would then be dropped silently, because bronze only keeps the columns
listed in sources.yml.

## Decision
We chose failOnNewColumns so an unexpected field stops the feed until someone reviews it, instead of being dropped without anyone noticing.

## Consequences
## Consequences

What we accept:
- When a source adds an unexpected field, its whole feed stops. No new data
  from that source loads until someone acts, not just the new field.
- During that time, AML monitoring for that source is paused, so suspicious
  activity is detected later.

How we handle it:
- Alert: the feed owner (from `owner` in sources.yml) must be notified as soon
  as the run fails. (Planned in B8; not built yet.)
- Review: the owner decides whether the new field is needed.
- Recover, one of two ways:
  1. Accept the field: add it to the source's columns in sources.yml and
     update the schema, then rerun. The stream resumes from its checkpoint,
     so no data is lost or duplicated.
  2. Reject the file: remove the offending file from landing, then rerun.
- Review time should be agreed with the source owner (for example, same
  business day), so the monitoring gap stays short.

Other sources can choose a different mode in sources.yml if they don't need
strict change control.