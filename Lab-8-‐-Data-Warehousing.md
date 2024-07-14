Welcome to Lab 8! The last lab seemed enjoyable to folks, so we'll give this format another shot! Ready, set, go.

This lab will focus on a simplified set of data for movie theater sales across different regions.

# Act I - Setup

The first thing we want to do is create our tables. Our example data will have a dimension table for movie, theater, and time. These dimension tables can be generated with the following SQL statements.
> ℹ️ Remember that we do dimension tables _before_ fact tables.

```SQL
-- Create dimension tables
-- Create dimension tables
CREATE TABLE DimMovie (
    MovieID INT PRIMARY KEY,
    MovieTitle VARCHAR(100),
    Genre VARCHAR(50),
    ProductionCost DECIMAL(10,2)
);

CREATE TABLE DimTheater (
    TheaterID INT PRIMARY KEY,
    TheaterName VARCHAR(50),
    City VARCHAR(50)
);

CREATE TABLE DimTime (
    TimeID INT PRIMARY KEY,
    Year INT,
    Quarter INT,
    Month INT
);
```
With the dimension tables finished, we'll move on to creating the fact tables. Remember that MOLAP can be visualized as a cube -- we have created the dimensions of that cube with the aptly-named dimension tables, and the fact table will contain the actual data. The fact table for movie sales can be generated with the following SQL statement.

```SQL
-- Create fact table
CREATE TABLE FactMovieSales (
    SaleID INT PRIMARY KEY,
    MovieID INT,
    TheaterID INT,
    TimeID INT,
    TicketsSold INT,
    Revenue DECIMAL(10,2),
    FOREIGN KEY (MovieID) REFERENCES DimMovie(MovieID),
    FOREIGN KEY (TheaterID) REFERENCES DimTheater(TheaterID),
    FOREIGN KEY (TimeID) REFERENCES DimTime(TimeID)
);
```

The tables are made, and all that's left for setting up this lab will be some dummy data. The data can be inserted with the following SQL statement.
```SQL
-- Insert sample data
INSERT INTO DimMovie VALUES
(1, 'Interstellar Adventure', 'Sci-Fi', 200000000),
(2, 'Romantic Comedy', 'Comedy', 50000000),
(3, 'Historical Drama', 'Drama', 100000000),
(4, 'Superhero Action', 'Action', 150000000);

INSERT INTO DimTheater VALUES
(1, 'Cineplex Downtown', 'New York'),
(2, 'Starlight Cinema', 'Los Angeles'),
(3, 'Maple Leaf Theater', 'Toronto'),
(4, 'West End Cinema', 'London');

INSERT INTO DimTime VALUES
(1, 2023, 1, 1),
(2, 2023, 1, 2),
(3, 2023, 1, 3),
(4, 2023, 2, 4);

INSERT INTO FactMovieSales VALUES
(1, 1, 1, 1, 5000, 75000),
(2, 2, 2, 1, 3000, 36000),
(3, 3, 3, 2, 2000, 24000),
(4, 4, 4, 2, 4000, 60000),
(5, 1, 2, 3, 4500, 67500),
(6, 2, 3, 3, 2500, 30000),
(7, 3, 4, 4, 1800, 21600),
(8, 4, 1, 4, 3500, 52500);
```

# Act II - Views
Views allow us to simplify complex queries, provide query reusability, and improve interface design. This portion of the lab will have us generate some views for the data provided in the previous steps.
```SQL
-- View for total sales by movie and theater
CREATE VIEW vw_SalesByMovieTheater AS
SELECT 
    m.MovieTitle,
    t.TheaterName,
    SUM(f.TicketsSold) AS TotalTickets,
    SUM(f.Revenue) AS TotalRevenue
FROM 
    FactMovieSales f
    JOIN DimMovie m ON f.MovieID = m.MovieID
    JOIN DimTheater t ON f.TheaterID = t.TheaterID
GROUP BY 
    m.MovieTitle, t.TheaterName;

-- View for quarterly movie sales
CREATE VIEW vw_QuarterlyMovieSales AS
SELECT 
    t.Year,
    t.Quarter,
    SUM(f.Revenue) AS QuarterlyRevenue
FROM 
    FactMovieSales f
    JOIN DimTime t ON f.TimeID = t.TimeID
GROUP BY 
    t.Year, t.Quarter;
```


