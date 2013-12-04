Timers in jBPM are handled via Quartz.  When a process moves to a Timer node, the job is passed off to Quartz.  During that time, the process is moved out of memory and into the Quartz database.  A Quartz service runs on each of the deployed Java EE Application Server.  The Quartz service is cluster ready.  Just to illustrate how the process works:


### Timers Scheduling
The Workflow Processes move to a Timer node.  At that point, a reference to the process and timer execution settings are persisted via the Quartz service to the Quartz database and in parallel the process is removed from memory and the process state (including variables) are persisted to the jBPM database.  

jBPM-EE is configured to: 
* Coordinates the jBPM Process / jBPM Quartz writes to a single transaction

[[images/timers/timers-scheduling.png|height=350px|align=center]]


### Timers Waiting
jBPM then "dehydrates" the process to the database.  That is, the process is removed from memory and the process state (including variables) are persisted to the jBPM database.  At the same time, and coordinated within a single transaction using XA coordination), jBPM writes a record to the jBPM Quartz database.

A global Quartz service continuously queries the jBPM Quartz tables, and when timers are ready to be executed, the Quartz service passes the execution off to a pool of processor threads.  By default, jBPM-EE is setup to leverage 25 timer threads per cluster node.
[[images/timers/timers-waiting.png|height=300px|align=center]]


### Timers Executing
[[images/timers/timers-executing.png|height=350px|align=center]]

		