# World_layoffs-SQL-Data-Cleaning-Project
THis SQL project involves an extensive data cleaning process of a messy data. This project involved Removing Duplicates, Standardization, Working on NULLS / Blanks, Date Cleaning, and Removing Unwanted Columns. 

USE world_layoffs;

SHOW TABLES;

SELECT *
FROM layoffs;

-- DATA CLEANING PROCESS
-- Removing Duplicates
-- Standardization
-- Working on NULLS / Blanks
-- Date Cleaning
-- Removing Unwanted Columns 

CREATE TABLE layoffs_staging
LIKE layoffs;

SELECT *
FROM layoffs_staging;

INSERT INTO layoffs_staging
SELECT * 
FROM layoffs;

SELECT *
FROM layoffs_staging;

SELECT COUNT(*)
FROM layoffs_staging;

## Removing Duplicates (We will be adding row number to each unique row. All unique rows will have just row number 1, while duplicate rows will have additional row number 2, 3, depending on the number of additional duplicate)
SELECT *, 
ROW_NUMBER () 
OVER ( PARTITION BY company, location, industry, total_laid_off, `date`, stage, country, funds_raised_millions) AS row_num
FROM layoffs_staging;

## Confirming Duplicates using CTE 
WITH layoffs_rownum AS
(SELECT *, 
ROW_NUMBER () 
OVER ( PARTITION BY company, location, industry, total_laid_off, `date`, stage, country, funds_raised_millions) AS row_num
FROM layoffs_staging)
SELECT *
FROM layoffs_rownum
WHERE row_num > 1;

## DELETE THE DUPLICATE ROWS
DELETE FROM layoffs_rownum 
WHERE
    row_num > 1;

-- ; We cannot delete duplicate row from a table, By using a calculated column directly in a WHERE clause, because an calculated column does not permanently live in the table. 
-- If you run a query to view everything on the table (select * from table name) you will not see the calculated column unless it is explicitly created as part of that query or stored in the table. 
-- Also we cannot run a window function directly in a WHERE clause, because window functions are evaluated later in the query processing sequence. Hence we need to create a new table, and insert this table that has the aggregated column in it 
-- Create a new table (Creating a new table with just headers using another template table)

CREATE TABLE layoffs_staging2
LIKE layoffs_staging;

## Verify Table Creation
SELECT *
FROM layoffs_staging2;

-- Add a new column; The new table we created, "layoffs_staging2" has similar headers like layoffs_staging. However the table we want to insert (The table created using the window function) into it has an extra column, the row_num, so we need to alter the layoffs_staging2 to add a new column "row_num" before we can paste the new aggregaed table to fit properly into it
ALTER TABLE layoffs_staging2
ADD COLUMN row_num INT;

## Inserting the Table with row_num into layoffs_staging2
INSERT INTO layoffs_staging2
SELECT *, 
ROW_NUMBER () 
OVER ( PARTITION BY company, location, industry, total_laid_off, `date`, stage, country, funds_raised_millions)
FROM layoffs_staging;


## Verifying Queries
SELECT *
FROM layoffs_staging2;

SELECT COUNT(*)
FROM layoffs_staging2;

## Confirming Duplicates in new table layoffs_staging2
SELECT *
FROM layoffs_staging2
WHERE row_num > 1;

## Deleting the duplicate column
DELETE 
FROM layoffs_staging2
WHERE row_num > 1;

## Confirming Duplicates again in new table layoffs_staging2
SELECT *
FROM layoffs_staging2
WHERE row_num > 1;

SELECT COUNT(*)
FROM layoffs_staging2;

SELECT *
FROM layoffs_staging2;

## Standardizing data

SELECT DISTINCT TRIM(Company), Company
FROM layoffs_staging2;

UPDATE layoffs_staging2
SET company = TRIM(company);

SELECT *
FROM layoffs_staging2;

SELECT COUNT(DISTINCT TRIM(company))
FROM layoffs_staging2;

## Formatting date Column

SELECT `date`, STR_TO_DATE(`date`, '%m/%d/%Y')
FROM layoffs_staging2;

UPDATE layoff_staging2
SET `date` = STR_TO_DATE(`date`, '%m/%d/%Y');

ALTER TABLE layoff_staging2
MODIFY COLUMN `date` DATE;

## Dealing with NULLS

SELECT *
FROM layoffs_staging2
WHERE total_laid_off IS NULL;

SELECT *
FROM layoffs_staging2
WHERE total_laid_off IS NULL
AND percentage_laid_off IS NULL;

SELECT count(*)
FROM layoffs_staging2
WHERE total_laid_off IS NULL
AND percentage_laid_off IS NULL;

UPDATE layoffs_staging2
SET industry = NULL
WHERE Industry = "";

SELECT company
FROM layoffs_staging2;

SELECT *
FROM layoffs_staging2
WHERE industry IS NULL OR industry = '';

SELECT *
FROM layoffs_staging2 t1
JOIN layoffs_staging2 t2
	ON t1.company = t2.company
    WHERE (t1.industry IS NULL OR t1.industry = '')
    AND t2.industry IS NOT NULL;
    

UPDATE layoffs_staging2 t1
	JOIN layoffs_staging2 t2
	ON t1.company = t2.company
SET t1.industry = t2.industry
	WHERE t1.industry IS NULL
    AND t2.industry IS NOT NULL; 

SELECT *
FROM layoffs_staging2
WHERE company = 'Airbnb';

SELECT *
FROM layoffs_staging2;

SELECT *
FROM layoffs_staging2
WHERE company IS NULL OR company = '';

SELECT *
FROM layoffs_staging2
WHERE total_laid_off IS NULL
AND percentage_laid_off IS NULL;

DELETE
FROM layoffs_staging2
WHERE total_laid_off IS NULL
AND percentage_laid_off IS NULL;

SELECT *
FROM layoffs_staging2;

ALTER TABLE layoffs_staging2
DROP COLUMN row_num;


















