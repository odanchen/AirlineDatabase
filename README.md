# Airline Database

We built this Java desktop application as a team project for a Grade 12 computer science course I took in Grade 11. The course limited which Java language features we could use and shaped how we organized the code.

Users can sort flights, view a seating chart, book a seat and cancel a reservation. The application stores flights and seat assignments in local files under `resources/database/`. **All passenger records are synthetic**, including names, dates of birth and contact details.

## Run locally

With a JDK installed, run these commands from the repository root so the application can find its data and images.

```bash
javac -encoding UTF-8 -d out -sourcepath src src/Main.java
java -cp out Main
```

Bookings can change the local data files. See the [user manual](resources/User%20Manual.pdf) for a walkthrough.
