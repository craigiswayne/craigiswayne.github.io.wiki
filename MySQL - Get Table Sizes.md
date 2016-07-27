SELECT
     table_name AS `Tables (redsquare)`,
     round(((data_length + index_length) / 1024 / 1024), 2) `Size in MB`
FROM information_schema.TABLES
WHERE table_schema = "redsquare"
ORDER BY (data_length + index_length) DESC;
