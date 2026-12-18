# Microsoft Fabric: Monitoring Spark Notebook Runs

A small hands-on project from my DP-700 (Fabric Data Engineer) preparation.
**Goal:** learn how to find and read a Notebook run in the Monitor hub, and
how to troubleshoot a run when something goes wrong.

## What I did
I opened my own Notebook runs in the **Monitor hub** and explored the
details of one Spark run (`nb_optimize_write_practice`).

## Steps and screenshots

### 1. Monitor hub: list of runs
Filtered the activities by item type **Notebook** to see all my runs with
their status (Succeeded, Stopped, Failed) and start time.

![Monitor hub](01-monitor-hub.png)

### 2. Jobs tab: Jobs, Stages and Tasks
Opened one run. A Spark run is split into **Jobs → Stages → Tasks**.
All jobs in this run show **Succeeded**.

![Jobs tab](02-jobs-tab.png)

### 3 and 4. Spark History Server: stage and task details
Opened the Spark UI from the **Spark History Server** button.
Checked the task durations in a stage to look for **data skew** (one task
much slower than the others). My practice data is small (mostly 1 task per
stage), so there was no skew.

![Spark UI stage](03-spark-ui-stage.png)
![Spark UI task](04-spark-ui-task.png)

### 5. Logs: driver stderr and stdout
- **stdout** holds normal output such as `print()` lines.
- **stderr** holds Spark's log stream (INFO, WARN, ERROR).
- When a Notebook fails, I open driver **stderr** and search for `ERROR`.

![Driver logs](05-driver-logs.png)

## What I learned
- The run status was **Stopped (session timed out)** with a duration of
  39 min 15 sec, even though every job succeeded. The code finished in
  seconds and the idle Spark session stayed open until it timed out.
  A timed-out session after the jobs finish is **not a failure**.
- A pipeline only says "Notebook execution is in Failed state". The real
  error is in the Notebook run's logs, so the Monitor hub is the first
  place to look.
- **Data skew** looks like many fast tasks and one very slow task.
- **Monitor run series** compares runs of the same Notebook over time.

## Tools used
Microsoft Fabric (trial), Monitor hub, Spark History Server, PySpark Notebook
