Welcome to Lab 8! The last lab seemed enjoyable to folks, so we'll give this format another shot! Ready, set, go.

This lab will focus on a simplified set of data for movie theater sales across different regions.

# Act I - Setup

The first thing we want to do is create our tables. Our example data will have a dimension table for movie, theater, and time. These dimension tables can be generated with the following SQL statements.
> ℹ️ Remember that we do dimension tables _before_ fact tables.

```SQL
-- Create dimension tables
CREATE TABLE DimMovie (
    MovieID INT PRIMARY KEY,
    MovieTitle VARCHAR(100),
    Genre VARCHAR(50),
    ProductionCost DECIMAL(12,2)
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
-- Insert data
INSERT INTO DimMovie (MovieID, MovieTitle, Genre, ProductionCost) VALUES
(1, 'Avengers: Endgame', 'Action', 356000000),
(2, 'Star Wars: The Last Jedi', 'Sci-Fi', 317000000),
(3, 'The Lion King', 'Animation', 260000000),
(4, 'Jurassic World: Fallen Kingdom', 'Action', 170000000),
(5, 'Frozen II', 'Animation', 150000000),
(6, 'Black Panther', 'Action', 200000000),
(7, 'Joker', 'Drama', 55000000),
(8, 'Toy Story 4', 'Animation', 200000000),
(9, 'Wonder Woman', 'Action', 149000000),
(10, 'Aladdin', 'Adventure', 183000000),
(11, 'Spider-Man: Far From Home', 'Action', 160000000),
(12, 'Coco', 'Animation', 175000000),
(13, 'Dunkirk', 'War', 100000000),
(14, 'Aquaman', 'Action', 160000000),
(15, 'Bohemian Rhapsody', 'Biography', 52000000),
(16, 'It', 'Horror', 35000000),
(17, 'Captain Marvel', 'Action', 152000000),
(18, 'A Star Is Born', 'Drama', 36000000),
(19, 'Jumanji: Welcome to the Jungle', 'Adventure', 90000000),
(20, 'The Greatest Showman', 'Musical', 84000000),
(21, 'Parasite', 'Drama', 11400000),
(22, 'Once Upon a Time in Hollywood', 'Drama', 90000000),
(23, 'Knives Out', 'Mystery', 40000000),
(24, 'Us', 'Horror', 20000000),
(25, 'Ford v Ferrari', 'Biography', 97600000),
(26, 'Little Women', 'Drama', 40000000),
(27, '1917', 'War', 95000000),
(28, 'The Irishman', 'Crime', 159000000),
(29, 'Rocketman', 'Biography', 40000000),
(30, 'Jojo Rabbit', 'Comedy', 14000000),
(31, 'Tenet', 'Action', 200000000),
(32, 'Soul', 'Animation', 150000000),
(33, 'Nomadland', 'Drama', 5000000),
(34, 'Dune', 'Sci-Fi', 165000000),
(35, 'No Time to Die', 'Action', 250000000),
(36, 'The French Dispatch', 'Comedy', 25000000),
(37, 'A Quiet Place Part II', 'Horror', 61000000),
(38, 'CODA', 'Drama', 10000000),
(39, 'Spider-Man: No Way Home', 'Action', 200000000),
(40, 'The Power of the Dog', 'Drama', 39000000),
(41, 'Top Gun: Maverick', 'Action', 170000000),
(42, 'Everything Everywhere All at Once', 'Sci-Fi', 25000000),
(43, 'The Batman', 'Action', 200000000),
(44, 'Avatar: The Way of Water', 'Sci-Fi', 350000000),
(45, 'Elvis', 'Biography', 85000000),
(46, 'The Whale', 'Drama', 3000000),
(47, 'Black Panther: Wakanda Forever', 'Action', 250000000),
(48, 'The Banshees of Inisherin', 'Comedy', 20000000),
(49, 'Tár', 'Drama', 35000000),
(50, 'Oppenheimer', 'Biography', 100000000);

INSERT INTO DimTheater (TheaterID, TheaterName, City) VALUES
(1, 'AMC Empire 25', 'New York'),
(2, 'TCL Chinese Theatre', 'Los Angeles'),
(3, 'Odeon Luxe Leicester Square', 'London'),
(4, 'Cineplex Cinemas Yorkdale', 'Toronto'),
(5, 'Gaumont Champs-Élysées', 'Paris'),
(6, 'CineStar Sony Center', 'Berlin'),
(7, 'Toho Cinemas Shinjuku', 'Tokyo'),
(8, 'Event Cinemas George Street', 'Sydney'),
(9, 'PVR Directors Cut', 'New Delhi'),
(10, 'Regal LA Live', 'Los Angeles');

INSERT INTO DimTime (TimeID, Year, Quarter, Month)
SELECT 
    (Year - 2017) * 12 + Month AS TimeID,
    Year,
    CASE 
        WHEN Month IN (1,2,3) THEN 1
        WHEN Month IN (4,5,6) THEN 2
        WHEN Month IN (7,8,9) THEN 3
        ELSE 4
    END AS Quarter,
    Month
FROM 
    (VALUES (2017),(2018),(2019),(2020),(2021),(2022),(2023)) AS Years(Year)
CROSS JOIN 
    (VALUES (1),(2),(3),(4),(5),(6),(7),(8),(9),(10),(11),(12)) AS Months(Month)
ORDER BY 
    Year, Month;

INSERT INTO FactMovieSales (SaleID, MovieID, TheaterID, TimeID, TicketsSold, Revenue)
VALUES
(1, 1, 1, 76, 50000, 750000),
(2, 1, 2, 76, 45000, 675000),
(3, 2, 3, 11, 30000, 450000),
(4, 3, 4, 30, 25000, 375000),
(5, 4, 5, 17, 20000, 300000),
(6, 5, 6, 58, 35000, 525000),
(7, 6, 7, 13, 40000, 600000),
(8, 7, 8, 33, 15000, 225000),
(9, 8, 9, 30, 18000, 270000),
(10, 9, 10, 5, 22000, 330000),
(11, 10, 1, 28, 20000, 300000),
(12, 11, 2, 30, 30000, 450000),
(13, 12, 3, 11, 25000, 375000),
(14, 13, 4, 6, 10000, 150000),
(15, 14, 5, 23, 28000, 420000),
(16, 15, 6, 31, 12000, 180000),
(17, 16, 7, 8, 8000, 120000),
(18, 17, 8, 75, 35000, 525000),
(19, 18, 9, 33, 10000, 150000),
(20, 19, 10, 12, 15000, 225000),
(21, 20, 1, 1, 5000, 75000),
(22, 21, 2, 36, 7000, 105000),
(23, 22, 3, 31, 9000, 135000),
(24, 23, 4, 35, 11000, 165000),
(25, 24, 5, 26, 6000, 90000),
(26, 25, 6, 35, 8000, 120000),
(27, 26, 7, 36, 7500, 112500),
(28, 27, 8, 37, 13000, 195000),
(29, 28, 9, 35, 5000, 75000),
(30, 29, 10, 29, 9000, 135000),
(31, 30, 1, 36, 4000, 60000),
(32, 31, 2, 44, 20000, 300000),
(33, 32, 3, 48, 25000, 375000),
(34, 33, 4, 50, 3000, 45000),
(35, 34, 5, 56, 30000, 450000),
(36, 35, 6, 57, 28000, 420000),
(37, 36, 7, 58, 5000, 75000),
(38, 37, 8, 53, 15000, 225000),
(39, 38, 9, 62, 4000, 60000),
(40, 39, 10, 60, 40000, 600000),
(41, 40, 1, 60, 6000, 90000),
(42, 41, 2, 65, 35000, 525000),
(43, 42, 3, 63, 10000, 150000),
(44, 43, 4, 62, 25000, 375000),
(45, 44, 5, 72, 50000, 750000),
(46, 45, 6, 66, 15000, 225000),
(47, 46, 7, 72, 3000, 45000),
(48, 47, 8, 70, 30000, 450000),
(49, 48, 9, 70, 5000, 75000),
(50, 49, 10, 69, 4000, 60000),
(51, 50, 1, 78, 20000, 300000),
(52, 1, 2, 77, 40000, 600000),
(53, 2, 3, 12, 25000, 375000),
(54, 3, 4, 31, 20000, 300000),
(55, 4, 5, 18, 18000, 270000),
(56, 5, 6, 59, 30000, 450000),
(57, 6, 7, 14, 35000, 525000),
(58, 7, 8, 34, 12000, 180000),
(59, 8, 9, 31, 15000, 225000),
(60, 9, 10, 6, 20000, 300000),
(61, 10, 1, 29, 18000, 270000),
(62, 11, 2, 31, 25000, 375000),
(63, 12, 3, 12, 20000, 300000),
(64, 13, 4, 7, 8000, 120000),
(65, 14, 5, 24, 25000, 375000),
(66, 15, 6, 32, 10000, 150000),
(67, 16, 7, 9, 7000, 105000),
(68, 17, 8, 76, 30000, 450000),
(69, 18, 9, 34, 8000, 120000),
(70, 19, 10, 13, 12000, 180000),
(71, 20, 1, 2, 4000, 60000),
(72, 21, 2, 37, 6000, 90000),
(73, 22, 3, 32, 8000, 120000),
(74, 23, 4, 36, 10000, 150000),
(75, 24, 5, 27, 5000, 75000),
(76, 25, 6, 36, 7000, 105000),
(77, 26, 7, 37, 6500, 97500),
(78, 27, 8, 38, 12000, 180000),
(79, 28, 9, 36, 4000, 60000),
(80, 29, 10, 30, 8000, 120000),
(81, 30, 1, 37, 3500, 52500),
(82, 31, 2, 45, 18000, 270000),
(83, 32, 3, 49, 22000, 330000),
(84, 33, 4, 51, 2500, 37500),
(85, 34, 5, 57, 28000, 420000),
(86, 35, 6, 58, 25000, 375000),
(87, 36, 7, 59, 4500, 67500),
(88, 37, 8, 54, 13000, 195000),
(89, 38, 9, 63, 3500, 52500),
(90, 39, 10, 61, 35000, 525000),
(91, 40, 1, 61, 5500, 82500),
(92, 41, 2, 66, 32000, 480000),
(93, 42, 3, 64, 9000, 135000),
(94, 43, 4, 63, 22000, 330000),
(95, 44, 5, 73, 45000, 675000),
(96, 45, 6, 67, 13000, 195000),
(97, 46, 7, 73, 2500, 37500),
(98, 47, 8, 71, 28000, 420000),
(99, 48, 9, 71, 4500, 67500),
(100, 49, 10, 70, 3500, 52500);

```

# Act II - Views
Views allow us to simplify complex queries, provide query reusability, and improve interface design. This portion of the lab will have us generate some views for the data provided in the previous steps. 
> :warning: The two views provided below will need to be run **individually** in SSMS.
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

You can test that these views are working by running the following SELECT statements.
> ℹ️ The shown information may not make much sense (i.e., some of these movies were not released in 2023), but keep in mind this is dummy data.

```SQL
SELECT * FROM vw_SalesByMovieTheater;
SELECT * FROM vw_QuarterlyMovieSales;
```
# Act III - Using CUBE and ROLLUP
Recall that ```CUBE``` will generate all possible combinations of the dimensions you specify in the ```GROUP BY``` clause. The result set of a ```CUBE``` function will include subtotals for these combinations of specified dimensions, as well as a grand total, allowing us to analyze data across multiple dimensions at the same time. 

The result set of a ```ROLLUP```function will include subtotals for a hierarchical set of groupings, moving up from the most detailed level to a grand total. This is a useful function for reporting totals at different levels of granularity (e.g., quarterly -- such as in the provided example). 

An example of each of these functions is provided below.
```SQL
-- CUBE example: Movie sales analysis by Genre, City, and Year
SELECT 
    COALESCE(m.Genre, 'All Genres') AS Genre,
    COALESCE(t.City, 'All Cities') AS City,
    COALESCE(CAST(ti.Year AS VARCHAR), 'All Years') AS Year,
    SUM(f.Revenue) AS TotalRevenue
FROM 
    FactMovieSales f
    JOIN DimMovie m ON f.MovieID = m.MovieID
    JOIN DimTheater t ON f.TheaterID = t.TheaterID
    JOIN DimTime ti ON f.TimeID = ti.TimeID
GROUP BY
    CUBE (m.Genre, t.City, ti.Year);

-- ROLLUP example: Hierarchical movie sales analysis by Year, Quarter, and Month
SELECT
    COALESCE(CAST(t.Year AS VARCHAR), 'All Years') AS Year,
    COALESCE(CAST(t.Quarter AS VARCHAR), 'All Quarters') AS Quarter,
    COALESCE(CAST(t.Month AS VARCHAR), 'All Months') AS Month,
    SUM(f.Revenue) AS TotalRevenue
FROM 
    FactMovieSales f
    JOIN DimTime t ON f.TimeID = t.TimeID
GROUP BY
    ROLLUP (t.Year, t.Quarter, t.Month);
```
# Act IV - Combining Views & ```CUBE```/```ROLLUP```
We can use the ```CUBE``` and ```ROLLUP``` functions on a table as well as a view. Two examples of using these functions with the views we created are provided below.
```SQL
-- Using the vw_SalesByMovieTheater view with CUBE
SELECT 
    COALESCE(MovieTitle, 'All Movies') AS Movie,
    COALESCE(TheaterName, 'All Theaters') AS Theater,
    SUM(TotalTickets) AS TotalTickets,
    SUM(TotalRevenue) AS TotalRevenue
FROM 
    vw_SalesByMovieTheater
GROUP BY
    CUBE (MovieTitle, TheaterName);

-- Using the vw_QuarterlyMovieSales view with ROLLUP
SELECT
    COALESCE(CAST(Year AS VARCHAR), 'All Years') AS Year,
    COALESCE(CAST(Quarter AS VARCHAR), 'All Quarters') AS Quarter,
    SUM(QuarterlyRevenue) AS TotalRevenue
FROM
    vw_QuarterlyMovieSales
GROUP BY
    ROLLUP (Year, Quarter);
```
# Act V - All by Yourself 🎵 
The previous steps in this lab were to expose you to the different techniques and functions you can use with MOLAP data cubes. For each of the five following questions, paste any **answers**, **SQL code** (you may take screenshots of the code), and screenshots of **results **to a **Word **document. 
1. What is the difference between the results produced by ```CUBE``` and ```ROLLUP``` in the movie sales analysis examples above?
2. How does using views simplify the ```CUBE``` and ```ROLLUP``` queries in the context of movie sales analysis?
3. Write a query using the ```vwSalesByMovieTheater``` view to find the top-grossing movie in each theater. Include the query and a screenshot of its results in your document.
4. Using the ```CUBE``` function, write a query to analyze total revenue by movie genre and city.
5. Create a new view that combines the data from vw_SalesByMovieTheater and vw_QuarterlyMovieSales, then use this view with the ```ROLLUP``` function to analyze movie sales trends over time.

> ⚠️ Make sure you have the SQL (again, screenshots work) AND screenshots of the results from your queries in the Word document.

#  Act VI - Submission
Submit the document as a PDF to the DropBox on D2L by the specified due date.
