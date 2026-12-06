# CYCLES - Armando Sanchez


## Perplexity:
   Firstly, I forked the repo and read the `README.md` and `CLIENT.md`. What I noted first was each of the files claimed different results and issues. The intern, maybe fired, stated the program works and prints "all 100 jobs done, budget okay", but the Client team reports three different issues.The first was "it feels like only 1 worker is running." The second complaint was "The budget goes over 100 when lots of jobs show up." The last issue was that "jobs stop running if there's a quiet pause."




   Where I got stuck was how these problems were coming about. The intern, for sure fired, spawns 8 worker worker threads, is supposedly checking the budget and says the program never got stuck. Also mentioned that each complaint seemed impossible.




   When I ran the `cargo test --all-targets` on the intern's code, I got 10 failed, 7 passes and 1 was ignored. While looking at the test and the workers running I noticed how slow it was originally. And sometimes the budget fluctuated at certain times. Then also that our manager might be treating an empty queue as the run being completed.




   A couple of questions that rang up for me was:
 
  * When is our budget being counted?
  * Why does our solution take a long time?
  * How can we get the workers to work fast? Make managers wait longer?
  * And how can we beat the baseline?




## Comprehensive
  To answer the questions listed above, I went over to `Client.md` to understand how the system is supposed to be structured. The given rule set and parameters was that our workload would be 1000 jobs per run. These jobs each had a cost with IO jobs costing 10 units and CPU jobs costing 35 units. The duration of each job was random, averaging 200 ms. To note, the time for the intern's code was a large x ms. The arrival of each job was random, but the client states a gap of 20ms for each arrival. It's also mentioned of 8 workers at all times with a budget of 100 units.




  The steps I will take to improve the intern's code is to first structure each of the 8 workers for each of the jobs, so they run in parallel. To make sure the manager keeps running through the silent periods. This can be resolved by maybe having a variable that notifies the manager when a job appears for the worker or when everything resolves.




  I think it's important to mention that the current code is following a FIFO queue which explains why our solution is also breaking. I think the very next steps are to refactor `solution.rs`, by gathering the compliments and then possibly making it faster than baseline.








## Engagement




To add on, from the perplexity branch, I will document the `cargo test --all-targets` output. The initial test stated that the completed task took 203.31 seconds to finish. We are given the wait times for the workers with that being 93020.94 ms (roughly 93 seconds), A peak reserved slots of 8/8 workers and then something that caught my eye was the peak budget being at 35/100. If the `CLIENT` states that the budget goes overboard then that would mean that the average wait time is causing some workers to spike the budget above 100 (failing the test) which inherently fails the test. At the bottom it also mentioned the amount of monitor samples ran being 2032.




### Cycle 1
**Attempt**




 While doing a pass through of `solution.rs`, I noticed that two functions had a parameter of `_t`, which means that the variable is not being used. Those functions being `pop()` and `on_dispatch`. I found it quite strange why the intern would pass in values but not use them. I did a live grep and found out that the engine calls these functions, what it was passing in, and the trait docs.  The point of being stuck was that I saw the values being thrown away but not how that connects them to the complaints or what they did.




I think an issue that I should point out is the comment on `on_start` and `on_dispatch`, I think that the comments should be flipped. For `on_dispatch`, it should account for the budget and maybe or maybe not for `on_start`




**Consultation** -




I asked the two simple question, the first being - Which function of `on_start` and `on_dispatch` should account for the Task parameter.Taking a look at the `CLIENT.md`, helped strengthen my question, on how we should operate `on_start` and `on_dispatch` with it mentioning. A job reserves its cost from the moment it's dispatched.  




The next question was - Is the parameter being passed into `pop()` needed, that once annotated with `_foo`.(I knew that it was needed just wanted to confirm)  I have a rough estimate on how it is implemented from looking at the clients.












**Implementation**




My first point was seeing that the values passed into `on_dispatch` and `pop` were essentially being thrown away, but not knowing how to properly connect them to our complaints. With using the `Client.md` and some of the feedback. I went ahead and refactored the functions `on_start` and `on_dispatch`. I ended up removing the cost that was being accounted for in `on_start` and moved it over to `on_dispatch`. After removing the cost from `on_start`, I ended up getting an error about an unused variable from bacon-ls and just simply put the underscore for that function. To see how I implemented `on_dispatch` take a look at `solution.rs`.




The second point, I thought I needed a mutex to hold back the jobs but I read that the manager is responsible for that. From that, I changed `pop()`, so that when the job was not properly fitting then we ran the next job, instead of making everyone wait. This should stop the complaints of workers running one by one. To stop a job from being entirely skipped I took consideration of the duration it was waiting and then made that job continue so we don't go off budget.




Implementation is listed in `solution.rs - on_dispatch(),pop(), on_start()`




Results from the following:




**`cargo run --release`**: What I got was that the total time to complete the solution was 196.62 seconds, which is not the best but an improvement from 203.31 seconds. I think for the next task I would have to get rid of the FIFO queue to improve the time.




**`cargo test --all-targets`**: I think the biggest improvement from changing `on_dispatch` and `pop` was that the test returned a total of 14 tests passed, 3 failed and 1 ignored. This appears to be way better compared to what our intern wrote.








### Cycle 2




**Attempt**




I know that earlier in the problem I state how the problem takes a while to compose. And that is how I think the FIFO approach from the intern takes awhile. I went ahead and started to approach, passing all test cases instead. The function that was causing these issues was `should_stop`, I think this is tied up with managers exiting the queue early and some type of overflow.




**Consultation** -


My consultation came from  `CLIENT.md`, where it states that the manager should keep running through quiet periods and only stop once the producer has submitted every job and nothing is waiting. This confirmed my question that stopping only when the producer is done and nothing is waiting, we should mark the counter parameter unused like in cycle 1.  It explained that we did not need to wait for running jobs to finish and rather the workers finish whenever they already took all jobs.  




**Implementation**


Once I understood the Client.md, I checked out the intern's (blacklisted from the company now) code. I noticed that we were checking the manager's queue even when we had more jobs arriving. So I simply changed `should_stop()` to only stop when the producer is done and nothing is waiting.


Implementation is listed in `solution.rs - should_stop()`


Results from the following:


**`cargo run --release`**: What I got was that the total time to complete the solution was 196.62 seconds.


**`cargo test --all-targets`**: I think the biggest improvement from changing `should_stop`  was that the test returned a total of all passed.


### Cycle 3




** Attempt **


This attempt is for fixing the run time of the solution and also the underlying problem of, why there is only one worker running one at a time.


**Consultation**


For this problem, I referred to our past assignments and realized that `run_worker()` was putting our `Arc<Mutex<mpsc::Receiver<WaitingTask>>>` in a while loop which ended up making our run time take forever.


**Implementation**


I think this was the easiest implementation of just swapping the while loop to a regular `loop{}`. and then the else statement is just a break of the loop. After implementing this, we received the highest performance test.


Results from the following:


**`cargo run --release`**: What I got was that the total time to complete the solution was 37.92 seconds.


**`cargo test --all-targets`**: All the tests pass the screening.


When comparing the baseline and solution, the time difference only differed by ms.





## Discourse. 


**Moises Martinez** 

Moises' fork that leads to his `CYCLES.md`

https://github.com/legallyadopted/rust_concurrency_final/blob/main/CYCLES.md

**Feedback**
I really like how many cycles Moises broke his work into going through final. I noticed some key differences on how he came up with the solution and how his consultation came from the professor's website. With the amount of cycles he had, he also mentioned how at some times he was humbled.

I think we had some similar approaches to solving this project as mentioned in his Cycle 6, Cycle 4, and Cycle 3.



**Elyssa Guajardo** 

Elyssas' fork that leads to hers `CYCLE.md`

https://github.com/elyssaguajardo/rust_concurrency_final/blob/main/CYCLES.md

**Feedback**

Elyssa part 2 was fairly simple to understand, it was concise and well structured for me to understand. Her cycles had her exact thoughts and how she was able to solve the intern's problems. I took inspiration from her Cycle 2 which helped me decide on how we should calculate if a job fits or not. Another thing that stood out was the use of AI and the hints that were given. 





## Reflections.

I think one of the biggest lessons I learned from this assignment is looking where the problems came from. I feel like with industry practices multiple complaints can come from many different files. Luckily the complaints all came from one file alone and small details like the `_t` and past assignments helped out. I learned how to understand test cases and implement them. The one test case I implemented was making sure that each of the workers were working in parallel and not as a FIFO. Not having to wait for the code to compile for more than 2 minutes was helpful for testing. 

Also using bacon-ls in neovim taught me more about rust in general. Seeing the unused variables warnings and the warnings from badly written code from my part helped a lot.

Lastly, I learned to think about mutex as something that is held for a certain amount of time, not just something we have to lock. The workers were running one at a time because the lock was being held for the whole time a job ran. I think that these topics are able to help me understand more complex topics for future classes.





# CYCLES - Armando Sanchez


## Perplexity:
   Firstly, I forked the repo and read the `README.md` and `CLIENT.md`. What I noted first was each of the files claimed different results and issues. The intern, maybe fired, stated the program works and prints "all 100 jobs done, budget okay", but the Client team reports three different issues.The first was "it feels like only 1 worker is running." The second complaint was "The budget goes over 100 when lots of jobs show up." The last issue was that "jobs stop running if there's a quiet pause."




   Where I got stuck was how these problems were coming about. The intern, for sure fired, spawns 8 worker worker threads, is supposedly checking the budget and says the program never got stuck. Also mentioned that each complaint seemed impossible.




   When I ran the `cargo test --all-targets` on the intern's code, I got 10 failed, 7 passes and 1 was ignored. While looking at the test and the workers running I noticed how slow it was originally. And sometimes the budget fluctuated at certain times. Then also that our manager might be treating an empty queue as the run being completed.




   A couple of questions that rang up for me was:
 
  * When is our budget being counted?
  * Why does our solution take a long time?
  * How can we get the workers to work fast? Make managers wait longer?
  * And how can we beat the baseline?




## Comprehensive
  To answer the questions listed above, I went over to `Client.md` to understand how the system is supposed to be structured. The given rule set and parameters was that our workload would be 1000 jobs per run. These jobs each had a cost with IO jobs costing 10 units and CPU jobs costing 35 units. The duration of each job was random, averaging 200 ms. To note, the time for the intern's code was a large x ms. The arrival of each job was random, but the client states a gap of 20ms for each arrival. It's also mentioned of 8 workers at all times with a budget of 100 units.




  The steps I will take to improve the intern's code is to first structure each of the 8 workers for each of the jobs, so they run in parallel. To make sure the manager keeps running through the silent periods. This can be resolved by maybe having a variable that notifies the manager when a job appears for the worker or when everything resolves.




  I think it's important to mention that the current code is following a FIFO queue which explains why our solution is also breaking. I think the very next steps are to refactor `solution.rs`, by gathering the compliments and then possibly making it faster than baseline.








## Engagement




To add on, from the perplexity branch, I will document the `cargo test --all-targets` output. The initial test stated that the completed task took 203.31 seconds to finish. We are given the wait times for the workers with that being 93020.94 ms (roughly 93 seconds), A peak reserved slots of 8/8 workers and then something that caught my eye was the peak budget being at 35/100. If the `CLIENT` states that the budget goes overboard then that would mean that the average wait time is causing some workers to spike the budget above 100 (failing the test) which inherently fails the test. At the bottom it also mentioned the amount of monitor samples ran being 2032.




### Cycle 1
**Attempt**




 While doing a pass through of `solution.rs`, I noticed that two functions had a parameter of `_t`, which means that the variable is not being used. Those functions being `pop()` and `on_dispatch`. I found it quite strange why the intern would pass in values but not use them. I did a live grep and found out that the engine calls these functions, what it was passing in, and the trait docs.  The point of being stuck was that I saw the values being thrown away but not how that connects them to the complaints or what they did.




I think an issue that I should point out is the comment on `on_start` and `on_dispatch`, I think that the comments should be flipped. For `on_dispatch`, it should account for the budget and maybe or maybe not for `on_start`




**Consultation** -




I asked the two simple question, the first being - Which function of `on_start` and `on_dispatch` should account for the Task parameter.Taking a look at the `CLIENT.md`, helped strengthen my question, on how we should operate `on_start` and `on_dispatch` with it mentioning. A job reserves its cost from the moment it's dispatched.  




The next question was - Is the parameter being passed into `pop()` needed, that once annotated with `_foo`.(I knew that it was needed just wanted to confirm)  I have a rough estimate on how it is implemented from looking at the clients.












**Implementation**




My first point was seeing that the values passed into `on_dispatch` and `pop` were essentially being thrown away, but not knowing how to properly connect them to our complaints. With using the `Client.md` and some of the feedback. I went ahead and refactored the functions `on_start` and `on_dispatch`. I ended up removing the cost that was being accounted for in `on_start` and moved it over to `on_dispatch`. After removing the cost from `on_start`, I ended up getting an error about an unused variable from bacon-ls and just simply put the underscore for that function. To see how I implemented `on_dispatch` take a look at `solution.rs`.




The second point, I thought I needed a mutex to hold back the jobs but I read that the manager is responsible for that. From that, I changed `pop()`, so that when the job was not properly fitting then we ran the next job, instead of making everyone wait. This should stop the complaints of workers running one by one. To stop a job from being entirely skipped I took consideration of the duration it was waiting and then made that job continue so we don't go off budget.




Implementation is listed in `solution.rs - on_dispatch(),pop(), on_start()`




Results from the following:




**`cargo run --release`**: What I got was that the total time to complete the solution was 196.62 seconds, which is not the best but an improvement from 203.31 seconds. I think for the next task I would have to get rid of the FIFO queue to improve the time.




**`cargo test --all-targets`**: I think the biggest improvement from changing `on_dispatch` and `pop` was that the test returned a total of 14 tests passed, 3 failed and 1 ignored. This appears to be way better compared to what our intern wrote.








### Cycle 2




**Attempt**




I know that earlier in the problem I state how the problem takes a while to compose. And that is how I think the FIFO approach from the intern takes awhile. I went ahead and started to approach, passing all test cases instead. The function that was causing these issues was `should_stop`, I think this is tied up with managers exiting the queue early and some type of overflow.




**Consultation** -


My consultation came from  `CLIENT.md`, where it states that the manager should keep running through quiet periods and only stop once the producer has submitted every job and nothing is waiting. This confirmed my question that stopping only when the producer is done and nothing is waiting, we should mark the counter parameter unused like in cycle 1.  It explained that we did not need to wait for running jobs to finish and rather the workers finish whenever they already took all jobs.  




**Implementation**


Once I understood the Client.md, I checked out the intern's (blacklisted from the company now) code. I noticed that we were checking the manager's queue even when we had more jobs arriving. So I simply changed `should_stop()` to only stop when the producer is done and nothing is waiting.


Implementation is listed in `solution.rs - should_stop()`


Results from the following:


**`cargo run --release`**: What I got was that the total time to complete the solution was 196.62 seconds.


**`cargo test --all-targets`**: I think the biggest improvement from changing `should_stop`  was that the test returned a total of all passed.


### Cycle 3




** Attempt **


This attempt is for fixing the run time of the solution and also the underlying problem of, why there is only one worker running one at a time.


**Consultation**


For this problem, I referred to our past assignments and realized that `run_worker()` was putting our `Arc<Mutex<mpsc::Receiver<WaitingTask>>>` in a while loop which ended up making our run time take forever.


**Implementation**


I think this was the easiest implementation of just swapping the while loop to a regular `loop{}`. and then the else statement is just a break of the loop. After implementing this, we received the highest performance test.


Results from the following:


**`cargo run --release`**: What I got was that the total time to complete the solution was 37.92 seconds.


**`cargo test --all-targets`**: All the tests pass the screening.


When comparing the baseline and solution, the time difference only differed by ms.





## Discourse. 


**Moises Martinez** 

Moises' fork that leads to his `CYCLES.md`

https://github.com/legallyadopted/rust_concurrency_final/blob/main/CYCLES.md

**Feedback**
I really like how many cycles Moises broke his work into going through final. I noticed some key differences on how he came up with the solution and how his consultation came from the professor's website. With the amount of cycles he had, he also mentioned how at some times he was humbled.

I think we had some similar approaches to solving this project as mentioned in his Cycle 6, Cycle 4, and Cycle 3.



**Elyssa Guajardo** 

Elyssas' fork that leads to hers `CYCLE.md`

https://github.com/elyssaguajardo/rust_concurrency_final/blob/main/CYCLES.md

**Feedback**

Elyssa part 2 was fairly simple to understand, it was concise and well structured for me to understand. Her cycles had her exact thoughts and how she was able to solve the intern's problems. I took inspiration from her Cycle 2 which helped me decide on how we should calculate if a job fits or not. Another thing that stood out was the use of AI and the hints that were given. 





## Reflections.

I think one of the biggest lessons I learned from this assignment is looking where the problems came from. I feel like with industry practices multiple complaints can come from many different files. Luckily the complaints all came from one file alone and small details like the `_t` and past assignments helped out. I learned how to understand test cases and implement them. The one test case I implemented was making sure that each of the workers were working in parallel and not as a FIFO. Not having to wait for the code to compile for more than 2 minutes was helpful for testing. 

Also using bacon-ls in neovim taught me more about rust in general. Seeing the unused variables warnings and the warnings from badly written code from my part helped a lot.

Lastly, I learned to think about mutex as something that is held for a certain amount of time, not just something we have to lock. The workers were running one at a time because the lock was being held for the whole time a job ran. I think that these topics are able to help me understand more complex topics for future classes.








