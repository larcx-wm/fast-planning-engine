# Faster planning on the robot

**Draft, written 28 December 2026. Nothing has been run.** The pass marks below are a first suggestion. Settle them, write "Frozen" with the time here, and only then look at any test result.

Status: Dropped by the judge

## The question
Does a robot get better when it can imagine hundreds of moves instead of a few?

**Example.** A robot packing a box compares many ways to place the next item before it moves.

## Before any code
1. Anyscale already does this in the cloud with 800 options, and RoboJEPA does it on a real arm. Ask Sereact one question first: would you use 30 futures if they were fast, and would you pay an outside firm for that?

## The test
1. One open large world model and one open robot program, on the same simulated tasks and one GPU.
2. Score 1, 4, 8, 16, 32 and 128 proposed moves.

What gets compared:
- **Ordinary batching** with a compiled model.
- **A purpose-built engine,** only if the first part passes.

Use the robot's real time limit, not average time over a batch.

## Pass marks (draft)
1. **More helps.** Success still rises clearly past 16 options.
2. **Not already solved.** Ordinary batching can't fit the useful number inside the time limit.

"Beats" means the 95% interval of the difference stays above zero, resampling whole tasks, not single attempts. Any miss is reported as a miss.

## It's wrong if
Success stops rising by about 16 options, or ordinary batching is already fast enough.

## Where it can run
Probably not. It needs a large world model on a GPU. This is an estimate, not measured.

## Not checked yet
- Drone, defence and self-driving buyers.

## Changes after this was written
None yet. Log each one with the time and the reason.
