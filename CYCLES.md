# CSCI 3334 - Final::Cycles

## Step 0: Perplexity
So I ran ``cargo run --release`` thinking the 8 workers would end up sharing all 1000 jobs. It was able to finish them all but it took about 197 seconds. Throughout all of the output only 1 worker was actually working. I then ran ``cargo test --all-targets`` , I got 10 passed 7 failedd 1 ignored. What we need to figure out now is why the budget is alwaysa reading zero, why only one worker actually works where there are 8 workers, and why so many tests fail.
