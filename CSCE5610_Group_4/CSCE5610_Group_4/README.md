# Comparative Analysis of FIFO and LRU Page Replacement Algorithms in Virtual Memory

**CSCE 5610 – Computer Architecture | Fall 2026**

**University of North Texas | Group 4**

## Team Members

| Name | Student ID | Project Responsibility |
|---|---|---|
| Ruchitha Sri Sai Valli Thanmayee Potladurthy | 11855553 | Simulator Integration and Performance Analysis |
| Adla Sanjay Ramaswamy | 11828288 | LRU Implementation and Analysis |
| Dharani Kondapally | 11853256 | FIFO Implementation and Validation |

## 1. Project Overview

This project compares two widely used page replacement algorithms in virtual memory management: First-In, First-Out (FIFO) and Least Recently Used (LRU).

Virtual memory helps computer systems manage memory by mapping virtual pages to physical memory frames. When a requested page is not available in memory, a page fault occurs. If all available frames are occupied, the system must decide which page to replace.

Our project demonstrates how FIFO and LRU make different replacement decisions and how those decisions affect memory performance.

We developed an interactive web-based simulator that lets users visualize page replacement operations, change memory configurations, and compare both algorithms through numerical results, graphs, and step-by-step demonstrations.

## 2. Project Objective

The main objective is to implement and compare FIFO and LRU under identical experimental conditions.

The simulator allows users to:

- Run FIFO and LRU using the same page-reference strings.
- Compare different memory-frame configurations.
- Calculate page hits, page faults, hit ratios, and fault rates.
- Observe changes in memory frames after each request.
- Understand how each algorithm selects pages for replacement.
- Compare performance using interactive graphs and tables.
- Verify correctness through automated testing.

### Research Question

**How do FIFO and LRU differ in page-fault and page-hit performance when processing identical page-reference workloads under different memory-frame constraints?**

## 3. Computer Architecture Concepts

### Virtual Memory

Virtual memory allows a computer to manage memory using virtual pages and physical memory frames.

### Page Fault

A page fault occurs when a requested page is not currently available in the allocated memory frames.

### Page Hit

A page hit occurs when the requested page is already present in memory.

### Page Replacement

When a page fault occurs and all available frames are full, a page replacement algorithm selects which existing page should be removed.

## 4. Page Replacement Algorithms

### FIFO — First-In, First-Out

FIFO replaces the page that has been in memory for the longest time.

It maintains the order in which pages entered memory.

**Working Process:**

1. Check whether the requested page is present in memory.
2. If present, record a page hit.
3. If absent, record a page fault.
4. If an empty frame is available, load the requested page.
5. If all frames are occupied, replace the oldest loaded page.
6. Update the memory-frame state and performance metrics.

FIFO does not change a page's arrival order when that page is accessed again.

### LRU — Least Recently Used

LRU replaces the page that has not been accessed for the longest time.

Unlike FIFO, LRU considers how recently each page was used.

**Working Process:**

1. Check whether the requested page is present in memory.
2. If present, record a page hit and update its recent-use information.
3. If absent, record a page fault.
4. If an empty frame is available, load the requested page.
5. If all frames are occupied, replace the least recently used page.
6. Update the memory-frame state and performance metrics.

## 5. Interactive Simulator Features

The completed project includes an interactive website designed to demonstrate FIFO and LRU page replacement.

### Live Page Replacement Simulation

Users can enter custom page-reference strings and select the number of available memory frames.

The simulator recalculates the results when the inputs change.

### Step-by-Step Execution

Users can follow individual page requests using:

- Play and pause controls
- Previous and next step buttons
- Interactive execution slider
- Clickable page-reference timeline

### Physical Memory Visualization

The website displays memory frames for both algorithms.

It highlights page hits, page faults, new page loads, and page replacements.

### Memory-State Heatmaps

The heatmaps show how memory-frame contents change throughout the page-reference sequence.

Each row represents a memory frame, while each column represents a page-reference step.

### Architecture Visualization

The simulator includes a conceptual memory-management workflow showing:

- CPU page requests
- Page residency checks
- Page-hit and page-fault detection
- FIFO and LRU replacement decisions
- Physical memory-frame updates

The architecture monitor also displays educational representations of page-request registers, residency bits, page-fault signals, frame capacity, replacement signals, and frame indices.

### Performance Visualization

The website includes interactive graphs for comparing:

- FIFO and LRU page faults
- Page faults across different frame configurations
- Page-hit and page-fault ratios
- Cumulative page faults
- Page-reference frequencies

### Interactive FIFO/LRU Bar Plot

The final website includes an interactive side-by-side bar plot for comparing FIFO and LRU.

When users modify the page-reference string or frame count and run the comparison, the graph updates to show the new results.

This makes it easier to compare the algorithms visually while checking the numerical values.

The original charts and simulation controls remain available.

### Detailed Simulation Walkthrough

The walkthrough helps users understand what happens during each page request.

It shows:

- The page being requested
- Whether the request produces a hit or fault
- The current contents of memory frames
- Which page is replaced when memory is full
- How the replacement decision differs between FIFO and LRU

### Controlled Experiments

The simulator supports comparisons using 3, 4, and 5 memory frames.

For the standard page-reference sequence, the results are:

| Available Frames | FIFO Page Faults | LRU Page Faults |
|---:|---:|---:|
| 3 | 10 | 9 |
| 4 | 7 | 6 |
| 5 | 6 | 6 |

These results show that the performance difference depends on the reference sequence and the amount of available memory.

### Belady's Anomaly Detection

The simulator includes a predefined workload demonstrating Belady's anomaly.

Under FIFO, increasing the number of available frames can sometimes increase the number of page faults.

The project uses this example to show that adding memory does not always improve FIFO performance.

### Result Export

Users can export simulation results in CSV or JSON format for further analysis.

## 6. System Design and Workflow

The simulator uses a common experiment controller to provide the same inputs to both algorithms.

**System Workflow:**

```text
              PAGE REFERENCE STRING
                       +
              MEMORY FRAME COUNT
                       |
                       v
              EXPERIMENT CONTROLLER
                       |
              +--------+--------+
              |                 |
              v                 v
        FIFO SIMULATOR     LRU SIMULATOR
              |                 |
              v                 v
        MEMORY STATES      MEMORY STATES
        HITS / FAULTS      HITS / FAULTS
              |                 |
              +--------+--------+
                       |
                       v
                 METRIC COLLECTION
                       |
                       v
               PERFORMANCE COMPARISON
                       |
                       v
              TABLES / GRAPHS / RESULTS
```

Both algorithms run independently using identical inputs, allowing their performance to be compared fairly.

## 7. Performance Metrics

The simulator measures the following values.

### Total Page References

The number of page requests in the input sequence.

### Page Hits

The number of requests where the requested page is already present in memory.

### Page Faults

The number of requests where the requested page is absent from memory.

### Page-Fault Rate

\[
\text{Page-Fault Rate} = \frac{\text{Page Faults}}{\text{Total Page References}}
\]

### Page-Hit Ratio

\[
\text{Page-Hit Ratio} = \frac{\text{Page Hits}}{\text{Total Page References}}
\]

The simulator also records page replacement decisions, memory-frame contents, and cumulative page hits and faults.

## 8. Running the Project

### Requirements

- A modern web browser such as Google Chrome, Microsoft Edge, or Firefox
- No external packages required for the standalone website

### Instructions

1. Clone or download the GitHub repository.
2. Locate the `index.html` file.
3. Open `index.html` in a web browser.
4. Enter a page-reference string or select a predefined workload.
5. Select the number of available memory frames.
6. Run the simulation and compare FIFO and LRU.
7. Explore the memory visualization, interactive charts, heatmaps, execution trace, and automated tests.

### Example Input

```text
Page Reference String:
7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2

Number of Frames:
3
```

### Expected Results

| Metric | FIFO | LRU |
|---|---:|---:|
| Total References | 13 | 13 |
| Page Faults | 10 | 9 |
| Page Hits | 3 | 4 |
| Page-Fault Rate | 76.92% | 69.23% |
| Page-Hit Ratio | 23.08% | 30.77% |

For this workload, LRU produces one fewer page fault than FIFO.

## 9. Testing and Validation

The simulator includes automated tests to verify the correctness of both algorithms.

The final testing panel combines **5 original tests and 9 additional regression tests**, giving a total of **14 distinct test cases**.

The original animated progress indicator is retained, and the results are displayed together in the same testing section.

### Original Test Cases

| Test Case | Frames | Expected FIFO Faults | Expected LRU Faults |
|---|---:|---:|---:|
| Standard reference string | 3 | 10 | 9 |
| Belady reference string | 3 | 9 | 10 |
| Belady reference string | 4 | 10 | 8 |
| Repeated page accesses | 3 | 1 | 1 |
| Single-frame configuration | 1 | 3 | 3 |

### Additional Regression Tests

| Test Case | Frames | Expected FIFO Faults | Expected LRU Faults |
|---|---:|---:|---:|
| Alternating hot pages | 2 | 2 | 2 |
| Cyclic pressure | 2 | 9 | 9 |
| Temporal locality | 3 | 7 | 5 |
| Sequential sweep | 5 | 9 | 9 |
| Working-set transition | 3 | 6 | 5 |
| Mixed noncontiguous page IDs | 3 | 5 | 5 |
| Zero-valued page reuse | 2 | 5 | 4 |
| Capacity larger than workload | 12 | 3 | 3 |
| Clockwise reuse pattern | 4 | 10 | 8 |

### Correctness Conditions

The tests check that:

- Page Hits + Page Faults = Total Page References
- The number of resident pages never exceeds the available frame capacity
- The same page is not stored in multiple memory frames
- FIFO follows page arrival order
- LRU updates page recency after accesses

### Running Automated Tests

1. Open the simulator website.
2. Navigate to **Automated Simulator Tests**.
3. Click **Run Tests**.
4. Observe the animated testing progress.
5. Review the PASS or FAIL results for all 14 tests.

The existing JavaScript test runners and recorded results are also retained in the `tests/` folder.

## 10. Tools and Technologies

| Component | Technology |
|---|---|
| Web Interface | HTML5 |
| Styling | CSS3 |
| Interactive Simulation | JavaScript |
| Page Replacement Logic | FIFO and LRU |
| Visualization | HTML, CSS, SVG |
| Development Environment | Visual Studio Code |
| Version Control | Git |
| Repository Hosting | GitHub |
| Project Management | GitHub Issues and GitHub Projects |
| Browser-Based Testing | JavaScript test runner with 14 test cases |

The simulator is implemented using HTML, CSS, and JavaScript.

The main website runs directly in a modern browser without requiring additional packages.

## 11. Experimental Approach

FIFO and LRU are evaluated using the same page-reference workloads and memory-frame configurations.

The experimental procedure is:

1. Select a predefined or custom page-reference string.
2. Configure the number of available frames.
3. Execute FIFO and LRU separately using identical inputs.
4. Record page hits, faults, and memory-frame transitions.
5. Calculate total hits, total faults, hit ratios, and fault rates.
6. Compare the results using tables, graphs, and visual traces.
7. Repeat the experiment with different frame configurations.

Since FIFO and LRU are deterministic for fixed inputs, the simulator produces reproducible results.

## 12. Limitations and Scope

This project focuses on FIFO and LRU page replacement behavior within a simplified virtual memory model.

The browser-based simulator does not reproduce the complete functionality of an operating system, physical processor, or hardware memory management unit.

Actual disk-access latency, CPU cycle timing, complete page-table translation, and hardware-level operations are outside the project's scope.

The results are intended to demonstrate replacement-policy behavior rather than measure actual operating-system execution time.

## 13. GitHub Repository

**Repository:** https://github.com/Dharanikondapally/Group04_CSCE5610_FA26

**Project Board:** https://github.com/users/Dharanikondapally/projects/1

## 14. Conclusion

This project shows how FIFO and LRU can make different replacement decisions even when processing the same page requests.

In the standard three-frame example, FIFO produces 10 page faults while LRU produces 9. The Belady example also demonstrates that increasing the number of memory frames can increase page faults under FIFO.

By combining step-by-step memory visualizations, interactive graphs, performance comparisons, and 14 automated tests, we developed a practical way to understand how both algorithms work.

The project helped us better understand virtual memory management, algorithm correctness, page replacement decisions, and the relationship between memory-frame capacity and performance.
