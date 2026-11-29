# PYTHON-TEST-CASES-
# Python Activity-Based Learning

A collection of **ten randomly selected Python case studies** from a 100-question activity-based learning assignment. Every project follows the same ten-section format: problem statement, objectives, assumptions, algorithm, flowchart, pseudocode, Python source code, test cases, output screenshot, and conclusion.

## Student Details

| Field | Details |
|---|---|
| Name | JAYDEEP SUBHASH NAVANEETAM |
| Roll number | Niat id-N26V01A0217, Nri id-26000643 |
| Branch | CSE |
| Section | Section-3 |

## Projects

| # | Case Study | Original Question | Key Concepts |
|---|---|---|---|
| 1 | Campus Transport Allocation | 59 | Arithmetic, tuples, loops |
| 2 | Smart Parking Fee Management | 15 | String processing, validation, conditionals |
| 3 | Disaster Relief Supply Allocation | 94 | Lists, tuples, sorting |
| 4 | Comprehensive Smart Campus Management Simulation | 100 | Menu loop, lists, validation |
| 5 | ATM Transaction Sequence Simulation | 13 | Loops, conditionals, balance validation |
| 6 | Progressive Electricity Billing | 2 | Slab calculation, lists, percentages |
| 7 | Multi-Criteria Internship Candidate Ranking | 82 | Weighted scoring, sorting, tie-breaking |
| 8 | Bus Passenger Occupancy Simulation | 51 | Loops, capacity checks |
| 9 | Tuple-Based Route Distance Analysis | 50 | Tuples, Euclidean distance |
| 10 | Sports Tournament Ranking System | 47 | Tuples, sorting, tie-breaking |

The original question numbers were selected at random: 59, 15, 94, 100, 13, 2, 82, 51, 50 and 47.

## Project Summaries

**1. Campus Transport Allocation**
Calculates the buses needed per route using ceiling division on passenger demand and bus capacity. Buses are allocated from a limited fleet in the order routes are entered, and served and unserved passengers are reported.
*Example:* capacity 40, fleet 3, demands 65 and 50 → Route 1 gets 2 buses (65 served); Route 2 gets 1 bus (40 served, 10 unserved).

**2. Smart Parking Fee Management**
Takes entry and exit times in 24-hour HH:MM format, handles overnight parking, rounds duration up to whole hours, and applies a per-vehicle hourly rate and daily maximum (bike, car, bus).
*Example:* entry 09:10, exit 11:05, car → 2 hours, Rs. 50.

**3. Disaster Relief Supply Allocation**
Sorts affected areas by priority (1 = most urgent) and allocates limited stock without exceeding each area's demand. Reports unmet demand and remaining stock.
*Example:* stock 100; Area B (demand 60, priority 1) receives 60, Area A (demand 70, priority 2) receives 40, leaving 30 unmet.

**4. Comprehensive Smart Campus Management Simulation**
A menu-driven program to add students, view records, and show a summary. It validates attendance and marks (0–100), enforces unique roll numbers, and lists students eligible with attendance of at least 75% and marks of at least 40.
*Example:* R01, Asha, attendance 85, marks 78 → class average 78.0; Asha is eligible.

**5. ATM Transaction Sequence Simulation**
Processes deposits (D) and withdrawals (W) against an opening balance. It rejects negative amounts, invalid transaction types and overdrafts, then prints a transaction summary.
*Example:* opening balance 1000, deposit 500, withdraw 200 → closing balance Rs. 1300.

**6. Progressive Electricity Billing**
Applies slab rates (0–100 units at Rs. 2, 101–200 at Rs. 3, above 200 at Rs. 5), adds a Rs. 50 fixed charge, applies a 5% rebate for usage up to 100 units, and flags any month-to-month increase above 30%.
*Example:* 80 units → Rs. 199.50.

**7. Multi-Criteria Internship Candidate Ranking**
Shortlists candidates with marks ≥ 60, assessment ≥ 50 and attendance ≥ 75%, then ranks them by weighted score (50% marks + 30% assessment + 20% attendance). Ties are broken by assessment score, then name.
*Example:* marks 80, assessment 70, attendance 90 → weighted score 79.

**8. Bus Passenger Occupancy Simulation**
Tracks passengers across stops, with alighting processed before boarding. Boarding is limited when the bus reaches capacity, and invalid counts leave occupancy unchanged.
*Example:* capacity 40, initial 20, alight 5, board 10 → 25 on board, 15 vacant seats.

**9. Tuple-Based Route Distance Analysis**
Stores locations as `(name, x, y)` tuples, computes Euclidean distances between consecutive points, and reports the total route distance and the longest segment. At least two locations are required.
*Example:* A(0,0), B(3,4), C(6,8) → segments 5 and 5; total 10.

**10. Sports Tournament Ranking System**
Awards 3 points for a win, 1 for a draw and 0 for a loss, then ranks teams by points, goal difference and team name.
*Example:* two teams with 3 wins and 1 draw, goal difference +5 and +2 → the +5 team ranks higher.

## Getting Started

**Requirements:** Python 3.8 or later. No external libraries are needed (Project 9 uses the built-in `math` module).

**Run a project:**

```bash
python project_01_campus_transport.py
```

All programs are console-based and read their input with `input()`. Follow the on-screen prompts.

## Suggested Repository Structure

```
Python-Activity-Based-Learning/
├── README.md
├── Python_Activity_Based_Learning_Updated.pdf
├── project_01_campus_transport.py
├── project_02_parking_fee.py
├── project_03_relief_allocation.py
├── project_04_campus_management.py
├── project_05_atm_simulation.py
├── project_06_electricity_billing.py
├── project_07_internship_ranking.py
├── project_08_bus_occupancy.py
├── project_09_route_distance.py
└── project_10_tournament_ranking.py
```

## Notes

- Rates, slabs and thresholds (parking, electricity, eligibility rules) are illustrative values defined in the programs.
- Each project includes three test cases covering a normal run, an edge case and invalid input. Full details are in the PDF report.
