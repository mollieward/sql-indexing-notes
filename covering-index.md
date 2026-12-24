# Covering Index
Index contains all columns needed by query.
Avoids table lookup.
```sql
CREATE INDEX idx_name_email ON users(name, email);
