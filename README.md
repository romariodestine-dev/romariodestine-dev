## Romario Destine

CS student at FIU, graduating December 2027. Backend, systems, and AI tooling.

### Open Source

**IBM Mellea** [Cross-model text-to-SQL benchmark](https://github.com/swith004/mellea-nl2sql/pull/24)
Merged upstream after two rounds of maintainer review. Baseline SQL generation vs.
a validate-and-repair loop across 2 Granite models and 32 queries. Reported a null
result when the initial accuracy gain failed to reproduce on the canonical database.

**Ortus Solutions** BoxLang Language Server, BLIDE-320
Test suite for document highlighting of local variables and parameters.

### Projects

[Medication Reminder](https://github.com/romariodestine-dev/Medication-Reminder)
Flask, MySQL, Twilio, SMTP. Scheduler polling a 3-table schema every 60 seconds
with an idempotent send-guard that cut duplicate notifications to zero.

[GridSync](https://devpost.com/software/gridsync-xc6juq)
ShellHacks 2026. Interactive map surfacing utility project overlaps, wired to
Gemini for coordination plans.

**Round-Robin Scheduler and Thread Pipeline**
C, POSIX threads, semaphores. Bounded buffer producer-consumer. 500 deadlock runs
and 500 race-condition runs, clean.

### Stack

Python, Java, C, C#, SQL, JavaScript, BoxLang
Flask, React, Node.js, .NET, Godot
MySQL, MongoDB, SQLite, Docker, Git, Linux
