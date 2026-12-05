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

When I ran the whole thing, this time worker 2 ran every test.  So we still have one worker doing the whole thing but it is just a different one.

fix 2:
So it looks like why those tests are failing are because the jobs are ending aerly.

So in should_stop, we had this:

```
let d = c.completed > 0 && c.completed == c.arrived;
e && (z || d)
```

with that code it is causing it to say it has completed when it has not.

to fix them, I just replaced that chunk with this:

```
e && z
```

that made all of the tests pass.

This time, I saw that multiple workers ran, but still not all of them. I counted that only Worker 1 and Worker 3 worked, which is still progress. So the next thing we need to tackle would be the workers issue.

in run_worker, we have:
```
while let Ok(x) = rx.lock().unwrap().recv() {
    // run the job   <- lock still held here
}
```
What this code is doing is keeping the lock on the dhared channel when a worker runs so the other works cant work.

I changed it to this:
```
loop {
    let next = rx.lock().unwrap().recv();
    let Ok(x) = next else { break };
    // run the job
}
```

This code allows the jobs to actually be shared.

After all of these fixes we got the program to run in about 38 seconds, which is a mssive improvement from the start.

Now I am going to add a test that checks if all workers actually run.

I added in this test:

```
#[test]
fn check_all_workers() {
    let mut q = tasks(8, 10);
    for t in &mut q {
        t.duration_ms = 200;
    }
    let r = run_tasks(q, Duration::ZERO);
    let last_start = r.tasks.iter().map(|t| t.start).max().unwrap();
    let first_finish = r.tasks.iter().map(|t| t.finish).min().unwrap();
    assert!(last_start < first_finish);
}
```

What this test does is it submits 8 jobs at once and then makes sure they all ran at the same time.
