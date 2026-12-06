# CSCI 3334 - Final::Cycles

## Step 0: Perplexity
So I ran ``cargo run --release`` thinking the 8 workers would end up sharing all 1000 jobs. It was able to finish them all but it took about 197 seconds. Throughout all of the output only 1 worker was actually working. I then ran ``cargo test --all-targets`` , I got 10 passed 7 failedd 1 ignored. What we need to figure out now is why the budget is alwaysa reading zero, why only one worker actually works where there are 8 workers, and why so many tests fail.

## Step 1: Comprehension
So it looks like 1000 jobs get submitted over time to a dispatch policy, then the manager takes a job that fits from the policy and sends it to one of 8 workers, each running one job at a time. A monitor samples the counters every 100 ms for the records.

A job looks like it requires a worker slot and a budget that are being used from dispatch until it finishes. Every job needs to get dispatched one time and finish.

I need to fix the problems that make the tests fail, as well as only one worker being used, and improve on the speed.


## Step 2: Engagement

So the way that I see it is we need to first dial in on the tests. Here are all of the tests that failed:
```
test engine::tests::bad_policy ... FAILED
test engine::tests::budget_wait ... FAILED
test engine::tests::gap ... FAILED
test tests::producer_follows_a_scheduled_arrival_time ... FAILED
test tests::workers_accept_tasks_when_arrivals_are_slower_than_processing ... FAILED
test tests::cpu_budget_limits_expensive_tasks ... FAILED
test engine::tests::wake ... FAILED
```

### Subcycle 1: Budget

#### Attempt
I saw that the budget numbers were really low, so I figured something was off with how the budget was being counted.

#### Consultation
Reading the comments helped hint at the issue. The one above on_dispatch said budget was NOT counted there on purpose, and it was added in on_start instead. That meant the manager could hand out the same budget again.
#### Implementation
I moved
```
c.cpu_reserved += t.cpu_cost;
if c.cpu_reserved > c.peak_cpu {
    c.peak_cpu = c.cpu_reserved;
}
```
from on_start to on_dispatch. What this change does is reserve a jobs budget as soon as it is dispatched instead of started so the same budget does not get reused.

Now we only get 3 failures, which are:
```
test engine::tests::gap ... FAILED
test tests::producer_follows_a_scheduled_arrival_time ... FAILED
test tests::workers_accept_tasks_when_arrivals_are_slower_than_processing ... FAILED
```

When I ran the whole thing, this time worker 2 ran every test.  So we still have one worker doing the whole thing but it is just a different one.

### Subcycle 2: Early stop

#### Attempt
So it looks like why those tests are failing are because the jobs are ending aerly.

So in should_stop, we had this:

```
let d = c.completed > 0 && c.completed == c.arrived;
e && (z || d)
```

with that code it is causing it to say it has completed when it has not.

#### Consultation
The comments hinted at this one too. The one above should_stop said it would also stop when every job that came in was finished. The gap test showed this made the manager quit early.

#### Implementation
to fix them, I just replaced that chunk with this:

```
e && z
```

that made all of the tests pass.

This time, I saw that multiple workers ran, but still not all of them. I counted that only Worker 1 and Worker 3 worked, which is still progress. So the next thing we need to tackle would be the workers issue.

### Subcycle 3: Workers

#### Attempt
in run_worker, we have:
```
while let Ok(x) = rx.lock().unwrap().recv() {
    // run the job   <- lock still held here
}
```
What this code is doing is keeping the lock on the dhared channel when a worker runs so the other works cant work.

#### Consultation
I noticed in my runs that only one worker, or two, were getting jobs. The comment above run_worker claimed the lock was only held for like a 'nanosecond', which helped hint at where to look. The while let actually kept the lock for the whole loop body.
#### Implementation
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

### Subcycle 4: Test

#### Attempt
Now I am going to add a test that checks if all workers actually run.

#### Consultation
All the tests could pass while the workers still weren't sharing jobs, so I added a test for that purpose.

#### Implementation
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

## Step 3: Discourse

### Person 1: Mario Vergara


When comparing what I did with Mario, we both fixed the same three problems. We both released the worker lock, the budget bug, and only stopping when the producer is done.

What was different: He kept trying new ways to order the jobs, and his final one picks the most expensive job that fits and then the longest one. He reported about 9% faster than Baseline over 4 runs. I kept the original order in my final version.

What we did differently was that he was trying out new ways to order jobs, and he ended up picking the most expensive fitting job the the longest one. He ended up getting a speed increase. I did do any dedicated speed increases as by just fixing the bugs I felt like that was already a huge increase. I did try to allow line cutting in the pop function, but I actually found that it consistently decreased the speed on the program which was very confusing to me, so I left it out.

Mario's solution made me thinking about how long a job take does technically matter, and not just the cost.

### Person 2: Emilio Lopez

So similar to how I did it with Mario, we addressed the same 3 problems: releasing the worker lock before running a job, counting the budget at dispatch, and only stopping when the producer is done and no job is waiting.

What we did differently is that he changed pop to look at the mix of Cpu and Io jobs waiting and the free budget to decide which kind goes first, then pick the longest job of that kind. He reported about 9% faster than Baseline (36.963 s vs 40.638 s). I kept the original order in my final version. They also added 5 tests, while I added 1.

Emilio's solution made me realize choosing jobs by bot hthe mix and and how long they may take could work better than only keeping 2 cpu jobs running.

## Step 4: Reflections

### What I learned
I learned that locks can be a very detrimental thing to a program.

### What was hardest
What I found difficult to do was trying to make it run faster post bug fixes. I know Mario and Emilio were able to get it done, but I personally could not think of a way to meaningfully improve the speed other than allowing line cutting which ended up being slower every time I tried it. However I will include the code that I did in an attempt to make it  faster.
```
fn pop(&mut self, f: Capacity, _t: Duration) -> Option<WaitingTask> {
    // I allowed cutting so now the first that fits goes
    let i = self.q.iter().position(|j| f.fits(j))?;
    self.q.remove(i)
}
```

I thought it could increase the speed but it did nothing / make it slower.

Ultimately, I just left the speed alone because I felt like we already saw a worthwhile increase and I felt like in a job setting, the fixes that I already made would already suffice because wasting more time = wasting more money in a job setting.

### What surprised me
What surpised me was that the tests did not cover everything. I knew the workers was an issue  from the start and did not address till the end, but by that point all of the tests had passed. If I did not know any better or never looked at the output I would have that I was done, but instead I fixed the workers lock issue and added in a test that makes sure all workers are running.

### What I would do next
What I would try to do next if I was still doing this problem is to try and figure out my own solution to try and make this program run faster.

## Disclaimer

Because my rust syntax is still rough I did consult with AI to fix anything I could do code wise, however the ideas and solutions to the bugs were my own I just needed help on implementing them since I am not a very strong rust programmer.

## Overall

I think overall this assignment hleped my understanding with concurrency. While I don't think it is something I will ever mess with for the forseeable future I think it is still good and an interesting topic to know because it still helps you ultimately be a better engineer.
