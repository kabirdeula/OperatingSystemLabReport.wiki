# Scheduling Algorithm 01

Find out Total Turnaround Time and Waiting Time and Average Turnaround Time and Waiting Time using:

1. <abbr title="First Come First Serve">FCFS</abbr>
2. <abbr title="Shortest Job First">SJF</abbr>
3. Round Robin (Time Quanta = 2)
4. Priority Scheduling (lower the priority number, higher the priority)

| Process | Arrival Time | Burst Time | Priority |
| :------ | :----------: | :--------: | :------: |
| P0      | 0            | 4          | 2        |
| P1      | 1            | 3          | 3        |
| P2      | 2            | 1          | 4        |
| P3      | 3            | 5          | 5        |
| P4      | 4            | 2          | 5        |

## Solution

1. <abbr title="First Come First Serve">FCFS</abbr>

    Gantt Chart

    <img src="https://github.com/kabirdeula/OperatingSystemLabReport/blob/main/images/SA01FCFS.png" alt="FCFS Gantt Chart">

    | Process | Waiting Time | Turnaround Time |
    | :------ | :----------: | :-------------: |
    | P0      | 0            | 4               |
    | P1      | 3            | 6               |
    | P2      | 5            | 6               |
    | P3      | 5            | 10              |
    | P4      | 9            | 11              | 

    Total Waiting Time: 22 ms  
    Average Waiting Time: 4.4 ms  
    
    Total Turnaround Time: 37 ms  
    Average Turnaround Time: 7.4 ms

2. <abbr title="Shortest Job First">SJF</abbr>

    Gantt Chart

    <img src="https://github.com/kabirdeula/OperatingSystemLabReport/blob/main/images/SA01SJF.png" alt="SJF Gantt Chart">

    | Process | Waiting Time | Turnaround Time |
    | :------ | :----------: | :-------------: |
    | P0      | 0            | 4               |
    | P2      | 2            | 3               |
    | P4      | 1            | 3               |
    | P1      | 6            | 9               |
    | P3      | 7            | 12              | 

    Total Waiting Time: 16 ms  
    Average Waiting Time: 3.2 ms  
    
    Total Turnaround Time: 31 ms  
    Average Turnaround Time: 6.2 ms

3. Round Robin (Time Quanta = 2)

    Gantt Chart

    <img src="https://github.com/kabirdeula/OperatingSystemLabReport/blob/main/images/SA01RR.png" alt="Round Robin Gantt Chart">

    | Process | Waiting Time | Turnaround Time |
    | :------ | :----------: | :-------------: |
    | P0      | 7            | 11              |
    | P1      | 8            | 11              |
    | P2      | 2            | 3               |
    | P3      | 7            | 12              |
    | P4      | 3            | 5               | 

    Total Waiting Time: 27 ms  
    Average Waiting Time: 5.4 ms  
    
    Total Turnaround Time: 42 ms  
    Average Turnaround Time: 8.4 ms

4. Priority Scheduling (lower the priority number, higher the priority)

    Gantt Chart

    <img src="https://github.com/kabirdeula/OperatingSystemLabReport/blob/main/images/SA01PS.png" alt="Priority Scheduling Gantt Chart">

    | Process | Waiting Time | Turnaround Time |
    | :------ | :----------: | :-------------: |
    | P0      | 0            | 4               |
    | P1      | 3            | 6               |
    | P2      | 5            | 6               |
    | P4      | 4            | 6               |
    | P3      | 7            | 12              | 

    Total Waiting Time: 19 ms  
    Average Waiting Time: 3.8 ms  
    
    Total Turnaround Time: 34 ms  
    Average Turnaround Time: 6.8 ms


# Scheduling Algorithm 02

Consider the following set of processes, with the length of the <abbr title="Central Processing Unit">CPU</abbr> burst given in milliseconds, draw Gantt Chart illustrating their execution and calculate average waiting time and turnaround time using:
 
1. <abbr title="First Come First Serve">FCFS</abbr>
2. <abbr title="Shortest Job First">SJF</abbr>
3. Round Robin (Time Quanta = 1)
4. Priority Scheduling (lower the priority number, higher the priority)

| Process | Burst Time | Priority |
| :------ | :--------: | :------: |
| P0      | 10         | 3        |
| P1      | 1          | 1        |
| P2      | 2          | 5        |
| P3      | 1          | 4        |
| P4      | 5          | 2        |

The processes have arrived in the order P0, P1, P2, P3, P4 all at time 0.