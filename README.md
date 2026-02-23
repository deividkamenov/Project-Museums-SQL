## Museum Database Project

Relational database project for a **museum domain**, implemented with SQL scripts, triggers, views and example queries.

### Contents

- `museum.sql` – main DDL + initial data for the museum database (tables, constraints, inserts)
- `Grouping_and_aggregation_queries.sql` – example analytical queries with grouping and aggregation
- `Subqueries_4.sql` – examples using subqueries
- `views.sql` – defined database views
- `Trigger_check_data_employee.sql` – trigger(s) for validating employee data
- `Trigger_check_data_exhibit.sql` – trigger(s) for validating exhibit data
- `Trigger_delete_exhibit.sql` – trigger(s) handling exhibit deletion
- `Trigger_name_up_exhibit.sql` – trigger(s) related to exhibit name changes
- `*.docx`, `*.pdf`, `*.pptx` – project documentation and presentation (Bulgarian)
-  additional project‑specific SQL script (Bulgarian file name)

### How to run

1. Create a new empty database (e.g. in MySQL, MariaDB, or another compatible RDBMS).
2. Execute `museum.sql` to create tables and base data.
3. Execute the trigger, views and query scripts as needed:
   - Triggers: `Trigger_*.sql`
   - Views: `views.sql`
   - Example queries: `Grouping_and_aggregation_queries.sql`, `Subqueries_4.sql`

### Portfolio focus

This project is suitable for showcasing:

- Relational schema design in a real‑world domain (museum)
- Writing non‑trivial SQL queries (grouping, subqueries)
- Database views and triggers for data integrity and business rules

