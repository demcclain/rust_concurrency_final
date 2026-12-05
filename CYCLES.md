# CSCI 3334 - Final::Cycles

## Step 0: Perplexity
So I ran ``cargo run --release`` thinking the 8 workers would end up sharing all 1000 jobs. It was able to finish them all but it took about 197 seconds. Throughout all of the output only 1 worker was actually working. I then ran ``cargo test --all-targets`` , I got 10 passed 7 failedd 1 ignored. What we need to figure out now is why the budget is alwaysa reading zero, why only one worker actually works where there are 8 workers, and why so many tests fail.

## Step 1: Comprehension
So it looks like 1000 jobs get submitted over time to a dispatch policy, then the manager takes a job that fits from the policy and sends it to one of 8 workers, each running one job at a time. A monitor samples the counters every 100 ms for the records.

A job looks like it requires a worker slot and a budget that are being used from dispatch until it finishes. Every job needs to get dispatched one time and finish.

I need to fix the problems that make the tests fail, as well as only one worker being used, and improve on the speed.
