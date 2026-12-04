# SQL and Database Development

**A practical, beginner-to-advanced course using MySQL 8.4 LTS**

Welcome! This repository teaches database concepts and SQL from first principles through professional database design, administration, performance, and application integration.

## Who this course is for
- Complete beginners learning databases and SQL
- Computer Science and IT students
- Developers who want to build data-driven applications
- Learners preparing for database coursework, projects, and technical interviews

## Learning outcomes
By completing the course, you should be able to:
1. Explain databases, DBMSs, relational models, and database architecture.
2. Install and use MySQL and MySQL Workbench.
3. Create databases and tables and perform reliable CRUD operations.
4. Write filtering, sorting, aggregate, join, subquery, and CTE queries.
5. Model relationships and design normalized relational schemas.
6. Apply keys, constraints, transactions, and access controls.
7. Use indexes, execution plans, views, routines, and triggers appropriately.
8. Back up, restore, secure, and maintain a MySQL database.
9. Connect a PHP application to MySQL safely with PDO and prepared statements.
10. Design and deliver complete database-backed projects.

## Technology
- **Primary DBMS:** MySQL Community Server 8.4 LTS
- **GUI:** MySQL Workbench (optional; command-line client is also taught)
- **Editor:** VS Code or any plain-text editor
- **Optional local stack:** WampServer for later PHP integration
- **SQL dialect:** MySQL 8.4; other database systems may use different syntax

## Course map
| Stage | Modules | Focus |
|---|---:|---|
| Foundations | 01–05 | Database concepts, MySQL setup, SQL basics, schema design |
| Querying | 06–11 | CRUD, filtering, functions, grouping, joins, subqueries, CTEs |
| Design | 12–14 | Integrity, ER modelling, normalization |
| Professional SQL | 15–18 | Advanced objects, transactions, security, backup, performance |
| Development | 19–20 | PHP/PDO and capstone delivery |

See [COURSE-ROADMAP.md](COURSE-ROADMAP.md) for the complete progression.

## Repository structure
- `modules/` — lessons, examples, exercises, and module assessments
- `sql-examples/` — runnable SQL scripts
- `practical-labs/` — guided hands-on activities
- `projects/` — portfolio-sized database projects
- `assessments/` — review tests and answer guidance
- `resources/` — glossary and references
- `sql-cheat-sheets/` — quick syntax reference

## How to study
1. Read each lesson in order.
2. Type every SQL statement yourself; do not only copy and paste.
3. Predict what a query will do before running it.
4. Run it, inspect the result, and explain the result in your own words.
5. Complete exercises without looking at the solutions first.
6. Keep a local practice database and never experiment on important data.
7. Build the capstone projects progressively as your skills improve.

## Getting started
Read [GETTING-STARTED.md](GETTING-STARTED.md), then begin with [Module 01](modules/01-database-fundamentals/README.md).

## Safety
Use a dedicated practice database. Review every `UPDATE` and `DELETE` before execution. Never publish passwords, connection strings, personal records, or production data. Use parameterized queries in application code.

## License
Course text and original learning materials are released under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. See [LICENSE](LICENSE). SQL examples are provided for learning and may be adapted with attribution.
