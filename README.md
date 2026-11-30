# Task Scheduler
A task scheduler built for managing and scheduling tasks based on their priority and execution time.
This is a complete backend application built using Java 17 and Spring Boot.
Users can create tasks by giving a task name, priority, and scheduled time.
The application uses PriorityQueue to manage tasks based on their priority.
ConcurrentHashMap is used to store and manage task details.
Multiple worker threads are used to execute tasks concurrently.
It also keeps track of task statuses like PENDING, RUNNING, COMPLETED, and FAILED.
This project is built mainly to test my knowledge of Java, Spring Boot, data structures, 
and multithreading as a capstone project.
