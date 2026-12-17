# OS Resource Management & Simulation Lab

A browser-based educational simulator for core Operating Systems concepts.

## Run
1. Extract the ZIP file.
2. Open the `OS_Resource_Management_Lab` folder.
3. Double-click `index.html` and open it in Chrome, Edge, or Firefox.
4. No Python, installation, server, or internet connection is required.

## Modules
- CPU scheduling: FCFS, non-preemptive SJF, SRTF, non-preemptive Priority, Round Robin.
- Memory: FIFO, LRU, Optimal page replacement.
- Disk: FCFS, SSTF, SCAN.
- Synchronization: bounded Producer–Consumer visual demonstration.
- Deadlock: Banker's safety algorithm.

## Notes
This is an educational simulation, not a modification of the computer's real operating system. The Producer–Consumer module demonstrates bounded-buffer behavior sequentially; it does not create concurrent OS threads or use real semaphores.

## Suggested test cases
- CPU: keep the default four processes and run each algorithm.
- Memory: reference string `7,0,1,2,0,3,0,4,2,3,0,3,2`, 3 frames.
- Disk: head 53, queue `98,183,37,122,14,124,65,67`, max 199.
- Producer–Consumer: produce until full, then consume until empty.
- Deadlock: run the default sample and observe the safe sequence.
