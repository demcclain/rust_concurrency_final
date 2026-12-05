# CSCI 3334 - Final::Cycles

## Step 0: Perplexity
So I ran ``cargo run --release`` thinking the 8 workers would end up sharing all 1000 jobs. It was able to finish them all but it took about 197 seconds. Throughout all of the output only 1 worker was actually working. I then ran ``cargo test --all-targets`` , I got 10 passed 7 failedd 1 ignored. What we need to figure out now is why the budget is alwaysa reading zero, why only one worker actually works where there are 8 workers, and why so many tests fail.

## Step 1: Comprehension
So it looks like 1000 jobs get submitted over time to a dispatch policy, then the manager takes a job that fits from the policy and sends it to one of 8 workers, each running one job at a time. A monitor samples the counters every 100 ms for the records.

A job looks like it requires a worker slot and a budget that are being used from dispatch until it finishes. Every job needs to get dispatched one time and finish.

I need to fix the problems that make the tests fail, as well as only one worker being used, and improve on the speed.


## Step 2: Engagement

So the way that I see it is we need to first dial in on the tests. Here are all of the tests that failed:
test engine::tests::bad_policy ... FAILED
test engine::tests::budget_wait ... FAILED
test engine::tests::gap ... FAILED
test tests::producer_follows_a_scheduled_arrival_time ... FAILED
test tests::workers_accept_tasks_when_arrivals_are_slower_than_processing ... FAILED
test tests::cpu_budget_limits_expensive_tasks ... FAILED
test engine::tests::wake ... FAILED

fix 1:

I moved
```
c.cpu_reserved += t.cpu_cost;
if c.cpu_reserved > c.peak_cpu {
    c.peak_cpu = c.cpu_reserved;
}
```
from on_start to on_dispatch. What this change does is reserve a jobs budget as soon as it is dispatched instead of started so the same budget does not get reused.

Now we only get 3 failures, which are:
test engine::tests::gap ... FAILED
test tests::producer_follows_a_scheduled_arrival_time ... FAILED
test tests::workers_accept_tasks_when_arrivals_are_slower_than_processing ... FAILED
