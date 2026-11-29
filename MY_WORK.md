# 📝 MY_WORK: Student Information, Development Log, Reflection & Answers

> This is the **only file** your instructor reads to grade Parts 3 and 4 (documentation and video). Everything you write here must be **in your own words**.

---

## 🛑 STOP: Read This Before You Do Anything Else

> ### 1️⃣ Read the whole `README.md` first
> The `README.md` in this repository contains the full instructions: how this assignment continues Assignment 1, the Chapter 5 recap, class descriptions, feature specifications, question prompts and the video script. **If you skip it, you will lose marks.**
>
> ### 2️⃣ Understand the full code before answering any question
> Open `SchedulerSimulationSync.java` and read it **from top to bottom**. You must be able to explain what `SharedStats`, `ReadyQueue`, `CpuWorker`, `RaceWindow.pause()`, `ReentrantLock` and `Semaphore` do **before** you write a single answer in Parts B and C. **Run the original starter first** (it is intentionally broken) and **save its output**: you need it for Question 1 of Part C.
>
> ### 3️⃣ Use only the code of this repository
> Work **only** on `SchedulerSimulationSync.java` from this repository. Do **not** copy or paste code from your previous assignments.
>
> ### 4️⃣ Commit many times, not once
> A single commit, or all commits made in the last hour, costs you **-0.5 mark**. See the [Commit Rules](#-commit-rules-mandatory) below.

**How to use this file:**
1. Fill in your **Student Information** (below) right now.
2. Follow the steps in the **Work Roadmap** in order.
3. Update the **Development Log** *every time* you work on the assignment, not at the end.
4. Do not delete any section header. Replace the `[...]` placeholders with your own text.

---

## 👤 Student Information

> ⚠️ **WARNING:** Fill this in first. Your name and ID must match the student ID you set in `SchedulerSimulationSync.java` (line 304) and the one you say in your video.

| Field | Your Answer |
|-------|-------------|
| **Full Name** | [Osama Mohammed Altamimi] |
| **Student ID** | [446050713] |
| **University Email** | [446050713]@std.psau.edu.sa |
| **GitHub Username** | [Osama-1T] |
| **Repository Link** | [https://github.com/Osama-1T/OS-Assignment3-Osama-Altamimi] |
 
---

## 🎥 Video Link

**Video Link**: [https://drive.google.com/file/d/1l5jm40J9KCgX7rDxRjoBNV7mE_LdAXIO/view?usp=sharing]

> ⚠️ **WARNING:** The video must be **publicly accessible** ("Anyone with the link can view") on **Google Drive**, **YouTube (Unlisted or Public)** or any other cloud file-sharing system. A private, restricted or broken link counts as a **missing video (-1 mark)**.
>
> 💡 **TIP:** Open the link in a **private/incognito window** before you submit. If it asks you to log in or request access, it is not public.
>
> 📌 **NOTE:** The link goes in **this file only** (`MY_WORK.md`), **not** in `README.md`. Name your video file `StudentID_Assignment3_Demo.mp4`. It must last **2 to 3 minutes**.

---

## 🗺️ Work Roadmap (follow in this order)

| Step | What to do | Where | Marks |
|:----:|------------|-------|:-----:|
| 0 | Read `README.md`, read the full code, **run the original starter and save its output** (it fails on purpose) | Your IDE | – |
| 1 | Fork, rename, keep the repo **PUBLIC**, set your student ID (line 304), **commit** | GitHub + code | Part 1 (1) |
| 2 | Feature 1: Mutex lock on the ready queue, **commit** | Code | Part 2 (0.25) |
| 3 | Feature 2: Mutex lock(s) on the shared statistics, **commit** | Code | Part 2 (0.25) |
| 4 | Feature 3: Counting semaphore instead of busy waiting, **commit** | Code | Part 2 (0.5) |
| 5 | Development Log (5+ entries, different dates) | This file, Part A | Part 3 (0.5) |
| 6 | Reflection (4 questions) | This file, Part B | Part 3 (0.5) |
| 7 | Technical Answers (4 questions) | This file, Part C | Part 3 (0.5) |
| 8 | Record the video, upload it, paste the link above | Video + this file | Part 4 (1.5) |
| 9 | Final check, then submit the repo link on Blackboard | Blackboard | – |

> 💡 **TIP:** Tick each step off as you go. Do not leave the log, the reflection or the video for the last day.

---

## 🔁 Commit Rules (MANDATORY)

> ### ⚠️ MANY COMMITS ARE REQUIRED. A single bulk commit is penalized (-0.5 mark).

**Minimum: 4 meaningful commits. Aim for 7 or more.**

| # | Commit | Example message |
|:-:|--------|-----------------|
| 1 | Student ID set | `Set my student ID: 441234567` |
| 2 | Feature 1: Ready queue lock | `Feature 1: Protected the ready queue with a ReentrantLock` |
| 3 | Feature 2: Statistics locks | `Feature 2: Added locks to the shared statistics counters` |
| 4 | Feature 3: Semaphore | `Feature 3: Replaced busy waiting with a counting semaphore` |
| 5 | Development log entries | `Docs: Added development log entries 1-3` |
| 6 | Reflection and answers | `Docs: Completed reflection and technical answers` |
| 7 | Video link | `Docs: Added demo video link` |

**Rules:**
- ✅ **One commit per feature.** Do not put all three features in one commit.
- ✅ **Commit after each work session**, and after each part of this file.
- ✅ **Spread your commits over different dates.** Not all in one day.
- ❌ **Do not make all commits in the last hour** before the deadline (November 14, 2026).
- ❌ **No vague messages** like `done`, `update` or `final version`.

> 💡 **TIP:** Your commit history is checked and you **show it in your video** (at least 4 commits visible). Your development log dates should match your commit dates.
>
> 💡 **TIP:** **Use VS Code** (see *Recommended Development Environment* in `README.md` for the full setup). Sign in to GitHub in VS Code, then commit from the Source Control panel (Ctrl+Shift+G) → stage → write a message → Commit → Sync/Push. You can edit and commit this file the same way. **Pushing** matters: commits that are not pushed to GitHub are invisible to the instructor.

---

# Part A: Development Log (0.5 mark)

> ⚠️ **WARNING:** Minimum **5 entries**, spread over **different dates**. Five entries written on the same day, or written all at once at the end, will lose marks and look like a copy. Entry dates should be **between the start of the assignment and the deadline (November 14, 2026)**.
>
> 💡 **TIP:** Write an entry at the **end of each work session**, while you still remember what happened. It takes 5 minutes.
>
> 💡 **TIP:** Be specific. "Worked on the code" is a weak entry. "Added a `ReentrantLock queueLock` to `ReadyQueue` and wrapped the body of `poll()` in `lock()` / `try` / `finally { unlock() }`" is a strong one.
>
> 📌 **NOTE:** Each entry needs: date and time, what you did, details, challenges, solution, and time spent. Real challenges are fine (and expected). Do not invent fake ones.

## Example Entry (do not copy it, write your own)

### Entry 1 - [November 2, 2026, 4:30 PM]
**What I did**: Forked the repository, set my student ID, and ran the original starter

**Details**:
- Forked the starter repository and renamed it
- Changed student ID on line 304 to my actual ID (441234567)
- Ran the original program: 4 CPUs started, three of them picked `P1`, then `IllegalThreadStateException` and the watchdog stopped the program
- Saved the output in a text file for Question 1
- Committed and pushed: `Set my student ID: 441234567`

**Challenges**: I did not understand why the same process was picked by three CPUs

**Solution**: Read `ReadyQueue.poll()` again and found the `RaceWindow.pause()` between reading the head and removing it

**Time spent**: 45 minutes

---

## Your Development Log

### Entry 1 - [11/26 - 6:02 pm]
**What I did**:
Set up my GitHub repository.
**Details**:
- Forked the starter repository and renamed it.
- Opened the project in VS Code.
- Changed the student ID to my own ID.
- Ran the original program and saved screenshots of the output.

**Challenges**:
VS Code crashed, and I had a connection problem when pushing my first commit.

**Solution**:
 I reopened VS Code and continued working on the project.

**Time spent**:
one hour 
---

### Entry 2 - [11/26.27 - 6:17 Am]
**What I did**:
Implemented Feature 1.
**Details**:
- Added a ReentrantLock called queueLock.
- Protected add(), poll(), processOf(), and snapshot().
- Used try/finally to release the lock safely.

**Challenges**:
I needed to understand which parts of the ready queue were critical sections.

**Solution**:
I used the same lock to protect all accesses to the list and map.

**Time spent**:
one hour to one and half
---

### Entry 3 - [11/27 - 6:17 Am]
**What I did**:
Fixed compilation and execution problems.
**Details**:
Fixed missing and duplicate imports.
- Fixed the duplicate declaration of the add() method.
- Compiled and ran the program using the terminal.
- All 13 processes completed after Feature 1.

**Challenges**:
 The program was showing old results in the Debug Console.

**Solution**:
 I used javac to compile the updated code and java to run it again.

**Time spent**:
one hour to one and 45 min .
---

### Entry 4 - [11/27 - 6:32]

**What I did**: Implemented Feature 2.

**Details**:
- Added a ReentrantLock called statsLock.
- Protected the three shared statistics.
- Protected both reading and writing methods.
- Context switches reached 28, and total service time reached 40011 ms.

**Challenges**: I had to choose between one lock and multiple locks.

**Solution**: I used one lock for all three statistics because it was simpler to manage and understand.

**Time spent**: [ one hour]

---
### Entry 5 - [11/27 - 6:50]

**What I did**: Implemented Feature 3 and tested the final program.

**Details**:
- Created a counting semaphore with an initial value of zero.
- Used acquire() and release() to replace busy waiting.
- Added wakeAllCPUs() for clean shutdown.
- Tested the final program five times.

**Challenges**: I needed to make sure that waiting CPUs could terminate after the last process finished.

**Solution**: I released additional permits when all processes were completed. All four verification checks passed, and busy-waiting polls became zero.

**Time spent**: [less than one hour]

### Entry 6 - [Optional - Date and Time]
**What I did**:

**Details**:

**Challenges**:

**Solution**:

**Time spent**:

---

## Development Log Summary

> 💡 **TIP:** Fill this in **last**, after all entries are written.

**Total time spent on assignment**: [3 hours]

**Most challenging part**:
- Created a counting semaphore with an initial value of zero.
- Used acquire() and release() to replace busy waiting.
- Added wakeAllCPUs() for clean shutdown.
- Teste
**Most interesting learning**:
I needed to make sure that waiting CPUs could terminate after the last process finished.

**What I would do differently next time**:
I would start earlier, test each small change, and update my development log after every work session.
---

# Part B: Reflection (0.5 mark)

> 🛑 **STOP:** Do **not** start this part until you have read the `README.md`, read the **entire** `SchedulerSimulationSync.java`, run it, and finished the three features.
>
> ⚠️ **WARNING:** Each answer must be **5 to 7 sentences**, in **your own words**. Copied or AI-generated answers without understanding get **0 marks for the whole assignment**. You may be asked to explain them in person.
>
> 💡 **TIP:** Mention concrete things you actually did: a method you wrote, an error you hit, a line of output you saw. Generic answers score low.
>
> 💡 **TIP:** Draft your answer in a few bullet points first, then turn them into sentences.

## Question 1: What did you learn about synchronization?

> 💡 **TIP:** Talk about race conditions (read-modify-write), critical sections, mutual exclusion with `ReentrantLock` and `try/finally`, the role of a counting semaphore, and what surprised you when the starter failed.

**Your Answer:** *(5-7 sentences)*

[I learned how synchronization helps threads work together safely. Before adding the locks, my program had race conditions and incorrect results. I used ReentrantLock to protect the critical sections in the ready queue and shared statistics. I also learned how try/finally makes sure that the lock is released. Using a semaphore helped me replace busy waiting with blocking. After completing the three features, all four verification checks passed.]

## Question 2: What was the most challenging part of this assignment?

> 💡 **TIP:** Pick **one** specific challenge (understanding why the starter failed, choosing the lock granularity, the initial value of the semaphore, the shutdown of the CPUs, Git, the video) and say *why* it was hard.

**Your Answer:** *(5-7 sentences)*

[The most challenging part was fixing the errors and running the program correctly. I faced some problems with missing imports and method declarations. I also had a problem running the updated code in VS Code. It was difficult to know if the results were from the old or new code. I solved the problem by compiling and running the program using the terminal. After that, I was able to test my changes correctly.]

## Question 3: How did you overcome the challenges you faced?

> 💡 **TIP:** Describe your method: reading the slides and the documentation, adding `System.out.println` to debug, running the program many times, re-reading the README, testing after each small change, asking for help.

**Your Answer:** *(5-7 sentences)*

[I divided the assignment into small steps to make it easier. I worked on each feature separately and reviewed my changes. When I found an error, I checked the code and asked for help to understand the problem. I compared the results before and after adding the locks. I also tested the final program five times to check that it worked correctly. This helped me understand my mistakes and improve the code.]

## Question 4: Where can synchronization concepts be applied in real-world applications?

> 💡 **TIP:** Use real applications you know (banking and money transfers, ticket or seat booking, a shared counter on a website, a print queue, a database) and connect each one to what you built here (shared data, critical section, lock or semaphore).

**Your Answer:** *(5-7 sentences)*

[Synchronization can be used in many real-world applications. For example, banks use locks to protect account balances during money transfers. Ticket booking systems can use locks to prevent two users from booking the same seat. A semaphore can be used to control access to a limited number of resources. Online games can also use synchronization to protect shared data between players. These examples are similar to protecting the shared ready queue and statistics in my assignment.]

### Optional: What would you like to learn more about?

[Deadlock prevention and thread synchronization.]

### Optional: How confident do you feel about synchronization concepts now?

[Intermediate. I understand locks and semaphores, but I need more practice.]

### Optional: Feedback on the assignment

[The assignment was challenging but helpful because it connected Chapter 5 with real programming.]

---

# Part C: Technical Answers (0.5 mark)

> 🛑 **STOP:** You cannot answer these questions without understanding the code. Re-read `SchedulerSimulationSync.java` and **run it** first. Your answers must reference **your own code and your own output** (your student ID makes your output and your expected values unique).
>
> ⚠️ **WARNING:** Each answer must be **3 to 5 sentences**, with specific examples from your code or output. Use correct terms: race condition, critical section, mutual exclusion, mutex lock, semaphore, busy waiting, deadlock, producer, consumer.
>
> 💡 **TIP:** Keep the output of the **original starter** and the output of your **final version** in text files or screenshots, so you can copy real snippets for Question 1.

## Question 1: Race Condition in Your Own Output

**Question**: Run the **original starter** (before any fix) and paste the **verification block** of that run. Which value was wrong (expected vs observed)? Explain **step by step**, with two named threads/CPUs, how **one lost update** happens on one of the shared variables (read, `RaceWindow.pause()`, write). Why can the same bug happen on a real machine even without `RaceWindow`, and why is it hard to detect?

> ⚠️ **WARNING:** The snippet must come from **your own run** (with your student ID), not from a classmate or from this README.
>
> 💡 **TIP:** Use a small timeline: *CPU-1 reads `contextSwitchCount` = 12 → CPU-2 reads 12 → CPU-1 writes 13 → CPU-2 writes 13 → one increment is lost.* If your starter run crashed before printing numbers, run it several times (or paste the exception and the watchdog message and explain it).

**Your Answer:** *(3-5 sentences)*

[In my original program, the expected context switch count was 28, but the observed value was 0 because the CPU threads encountered errors. After fixing the ready queue, the context switch count improved to 24, but some updates were still lost. This can happen when two CPUs read the same counter value before either of them writes the new value. RaceWindow.pause() makes this problem easier to observe, but it can also happen on a real machine without it. This bug is difficult to detect because the results depend on thread execution timing.]

Verification block of the **original starter**:
```
[Context Switches:     Expected: 28     Observed: 0
Completed Processes:  Expected: 13     Observed: 0
Total Service Time:   Expected: 40011  Observed: 0
Busy-waiting Polls:    Expected: 0      Observed: 0]
```

Verification block of **my final version**:
```
[Context Switches:     Expected: 28     Observed: 28     
Completed Processes:  Expected: 13     Observed: 13     
Total Service Time:   Expected: 40011  Observed: 40011  
Busy-waiting Polls:    Expected: 0      Observed: 0      ]
```

**Explanation of the timeline:**
[For example, CPU-1 reads contextSwitchCount = 10 and executes RaceWindow.pause(). CPU-2 also reads the value 10 before CPU-1 updates it. CPU-1 writes 11, and CPU-2 writes 11. The final value becomes 11 instead of 12, so one increment is lost.]

## Question 2: Critical Sections and Lock Granularity

**Question**: List the **critical sections** you protected (variables and methods) and the lock(s) you used. **Lock granularity:** did you use **one lock** for the three statistics or **one lock per variable**? Why, and what is the trade-off? Why is the **ready queue** protected by a **different** lock than the statistics? Explain how your solution provides **mutual exclusion**, and discuss **progress** and **bounded waiting** (a default `ReentrantLock` is not fair: what does that imply?).

> 💡 **TIP:** The three counters are independent: does updating `contextSwitchCount` need to block an update of `totalServiceTime`? Also think about what could go wrong (deadlock, or long waiting) if the queue lock and the statistics lock were the **same** lock and a thread held it while doing something slow.

**Your Answer:** *(3-5 sentences)*

[I used queueLock to protect the ready queue and statsLock to protect the three shared statistics. I chose one lock for all statistics because it is simpler to manage, but it reduces parallel access to independent counters. I used a separate lock for the ready queue to reduce unnecessary waiting between queue operations and statistics updates. Mutual exclusion is achieved because only one thread can hold each lock at a time, and finally ensures that the lock is released. This supports progress, but the default non-fair ReentrantLock does not guarantee bounded waiting.]

| Critical section (variable / method) | Lock used | Why it needs protection |
|---|---|---|
| ReadyQueue.add() | queueLock | Protect adding processes to the queue and map |
| ReadyQueue.poll() | queueLock | Prevent CPUs from taking the same thread |
| ReadyQueue.processOf() | queueLock | Protect reading the shared map |
| ReadyQueue.snapshot() | queueLock | Prevent changes while reading the queue |
| contextSwitchCount | statsLock | Prevent lost updates and unsafe reads |
| completedProcessCount | statsLock | Protect the completed process count |
| totalServiceTime | statsLock | Prevent lost service time updates |

## Question 3: Busy Waiting vs Semaphore

**Question**: Describe the **busy waiting** of the starter and its cost (give the `Busy-waiting polls` number from your **starter** run). What does the **value of your semaphore** represent? What is its **initial value** and why? What is its value right after the `numProcesses` initial `add()` calls? Why does the last CPU call `release(totalCPUs)` at the end, and what would happen if it did not?

> 💡 **TIP:** Think about what a CPU does when the queue is empty in the starter, and what a CPU does in your final version (is it running, ready or blocked?). Also check what happens to a CPU blocked in `acquire()` when no process will ever be added again.

**Your Answer:** *(3-5 sentences)*

[The original program repeatedly checked the ready queue and slept for 20 ms when it was empty, which wasted CPU time. My original run recorded 0 busy-waiting polls because the CPU threads encountered errors, but after Feature 2 it recorded 8 polls. I created availableProcesses with an initial value of 0 because the queue was empty, and after adding the 13 initial processes it had 13 permits, assuming no CPU had acquired a permit yet. The CPUs now use acquire() to wait instead of repeatedly checking the queue, and add() uses release() to signal available work. When all processes finish, wakeAllCPUs() releases four permits so the waiting CPUs can terminate instead of waiting forever.]

## Question 4: Classical Problems and Deadlock

**Question**: The CPUs and the ready queue look like a classical synchronization problem of Chapter 5. **Name it**, and say who plays the **producer** and the **consumer** roles (careful: here the CPUs also re-enqueue processes). If the ready queue were **bounded** (capacity `K`), name the **three semaphores** you would need and their **initial values**. Describe a **deadlock scenario** that appears if a thread acquired the **mutex before** waiting on the semaphore (or if two locks were acquired in different orders), and say **which of the four necessary conditions** you would break to prevent it.

> 💡 **TIP:** Recall the bounded-buffer solution of the slides (`empty`, `full`, `mutex`) and the order of `wait()` calls in the producer and the consumer. For the deadlock, think about a producer that holds the mutex while waiting for a free slot that only a consumer (who needs the mutex) can create.

**Your Answer:** *(3-5 sentences)*

**Classical problem and roles**:
[This simulation represents the Producer-Consumer problem. The main thread produces processes, while the CPUs consume them from the ready queue, and CPUs also become producers when they return unfinished processes.]

**Semaphores for a bounded queue (name and initial value)**:
[For a bounded queue with capacity K, the three semaphores are mutex = 1, empty = K, and full = 0.]

**Deadlock scenario and prevention**:
[A deadlock can happen when a producer holds the mutex and waits for an empty slot while the consumer needs the same mutex to remove a process. We can prevent this scenario by acquiring the empty or full semaphore before acquiring the mutex, which breaks the circular wait condition.]

## Summary

**Key concepts I understood through these questions:**
1. Race conditions and critical sections.
2. Mutual exclusion using ReentrantLock.
3. Counting semaphores and deadlock prevention.

**Concepts I need to study more:**
1. Lock fairness and bounded waiting.
2. Advanced deadlock prevention techniques.


---

# ✅ Final Checklist (complete before submitting)

> ⚠️ **WARNING:** Go through every line. Blackboard does not accept submissions after the deadline, which is **November 14, 2026**.

**Repository**
- [ok] Repository is **PUBLIC** (Settings → Danger Zone → Visibility)
- [ok ] Repository is renamed to `OS-Assignment3-YourFirstName-YourLastName`
- [ok ] GitHub account uses the university email (`@std.psau.edu.sa`)

**Code**
- [ ok] Student ID is set in `SchedulerSimulationSync.java` (line 304)
- [ok ] My code is based **only** on the starter of this repository (nothing copied from previous assignments)
- [ ok] Code compiles and runs with no errors, and terminates by itself (no `⛔ WATCHDOG`)
- [ok ] Feature 1 (ready queue lock), Feature 2 (statistics locks) and Feature 3 (semaphore, no busy waiting) all work
- [ok ] **The four verification lines are ✔ in 5 consecutive runs**
- [ ok] Every lock is released in a `finally` block
- [ ok] `RaceWindow`, `Config`, the verification block and the watchdog are **unchanged**
- [ ok] Each feature has clear comments

**Commits**
- [ok ] **At least 4 meaningful commits, ideally 7 or more**
- [ ok] **One commit per feature**
- [ ok] Commits are spread over **different dates** (not all in the last hour)
- [ ok] Everything is **pushed** to GitHub

**This file (`MY_WORK.md`)**
- [ ok] Full name and student ID filled in at the top
- [ ok] Development log has **5+ entries** on different dates
- [ ok] Reflection: 4 questions, 5-7 sentences each
- [ok ] Technical answers: 4 questions, 3-5 sentences each, with examples from **your** output (starter output **and** final output pasted in Question 1)
- [ ok] No `[...]` placeholders left
- [ ok] No section headers deleted

**Video**
- [ ] 2-3 minutes long, named `StudentID_Assignment3_Demo.mp4`
- [ ] Shows your name, ID, repository, 3 features (and your lock granularity choice), IDE execution with the verification block, one synchronization concept, and commit history
- [ ] Link is **public** (tested in an incognito window) and pasted in the **Video Link** section above

**Blackboard**
- [ ] Submit **only** the link to your public GitHub repository

> 🎯 **Good luck!** Start early, commit regularly, and make sure you can explain every line you submit.
