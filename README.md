# 🦠 Corona Tracker

A Spring Boot web application that pulls global COVID-19 case data and shows confirmed cases by country and state, along with the change since the previous day.

## ✨ Features

- Fetches the latest confirmed-case time series from the **Johns Hopkins University CSSE** COVID-19 dataset when the application starts
- Parses the CSV response with **Apache Commons CSV** and maps each row to a `LocationStats` model
- Calculates, for every location:
  - total confirmed cases reported
  - new cases since the previous day
- Shows global totals and a table of states/countries, sorted by the largest one-day change
- Server-side rendered UI with **Thymeleaf** and Bootstrap styling

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 11 |
| Framework | Spring Boot 2.3 (Spring Web, Spring MVC) |
| View | Thymeleaf, Bootstrap |
| HTTP client | Java 11 `java.net.http.HttpClient` |
| Data parsing | Apache Commons CSV |
| Build | Maven (wrapper included) |

## 🏗️ Project Structure

```
src/main/java/io/abhishek/springboot/coronatracker
├── CoronatrackerApplication.java          # Spring Boot entry point
├── controller
│   └── CoronaVirusTrackerController.java  # GET /coronaTracker → builds the view model
├── service
│   └── CorornaVirusDataService.java       # Downloads and parses the CSV data
└── model
    └── LocationStats.java                 # State, country, total cases, last-day change

src/main/resources/templates
└── coronaInfectantTracker.html            # Thymeleaf view
```

## 🔄 How It Works

1. `CorornaVirusDataService` calls the JHU CSSE CSV endpoint using Java's `HttpClient`.
2. Each CSV record is read with Commons CSV. The last column gives the latest total, and the difference from the second-to-last column gives the one-day change.
3. `CoronaVirusTrackerController` sums the global totals with Java Streams, sorts locations by one-day change and passes everything to the Thymeleaf template.

## 🚀 Getting Started

**Prerequisites:** JDK 11+

```bash
git clone https://github.com/abhi1185-code/cronatracker.git
cd cronatracker
./mvnw spring-boot:run        # on Windows: mvnw.cmd spring-boot:run
```

Then open **http://localhost:8080/coronaTracker** in your browser.

## 📝 Note on Data

The JHU CSSE repository stopped updating its COVID-19 data in March 2023, so the app now shows the last figures published by that source.

## 🔮 Possible Improvements

- Schedule periodic data refresh with `@Scheduled` instead of fetching on every request
- Add a REST endpoint (`/api/stats`) returning JSON
- Add unit tests for the CSV parsing and the case calculations
- Add search/filter by country and charts for trends

## 👤 Author

**Abhishek Verma** — [GitHub](https://github.com/abhi1185-code) · abhi.newgbu1185@gmail.com
