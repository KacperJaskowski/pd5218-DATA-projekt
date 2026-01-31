# pd5218-DATA-projekt
## Zapytanie 2 - testy w ktorych udzial wzielo wiecej niz 30 pacjentow
``` sql
SELECT 
t.test_type AS 'Rodzaj Testu', 
COUNT(pt.patient_id) AS 'Liczba Pacjentów'
FROM 
tests t
JOIN 
patient_test pt ON t.test_id = pt.test_id
GROUP BY 
t.test_type
HAVING 
COUNT(pt.patient_id) > 30;
```
## Wynik zapytania 2
+--------------+-----------------+
| Rodzaj Testu | Liczba Pacjentw |
+--------------+-----------------+
| SNP Array    |              49 |
| NGS-panel    |              43 |
+--------------+-----------------+
## Zapytanie 3 - srednia liczba wariantow testu
``` sql
SELECT 
t.test_type AS 'Nazwa Testu', 
COUNT(r.result_id) / COUNT(DISTINCT t.test_id) AS 'Srednia Liczba Wariantow'
FROM 
tests t
LEFT JOIN 
results r ON t.test_id = r.test_id
GROUP BY 
t.test_type;
```
## Wynik zapytania 3
+-------------+--------------------------+
| Nazwa Testu | Srednia Liczba Wariantow |
+-------------+--------------------------+
| NGS-panel   |                   3.5833 |
| SNP Array   |                   3.0000 |
| WES         |                   3.4286 |
| WGS         |                   3.4828 |
+-------------+--------------------------+
