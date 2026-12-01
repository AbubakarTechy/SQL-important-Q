# Important SQL Query Patterns

## Find duplicate values
```sql
SELECT email, COUNT(*) AS total
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

## Count records by category
```sql
SELECT category, COUNT(*) AS total
FROM products
GROUP BY category
ORDER BY total DESC;
```

## Keep rows with no matching record
```sql
SELECT c.id, c.name
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.id IS NULL;
```

Remember: `WHERE` filters rows before grouping; `HAVING` filters grouped results.