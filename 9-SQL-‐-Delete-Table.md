In SQL, there is no specific "DELETE TABLE" statement to delete an entire table. Instead, you typically use the "DROP TABLE" statement to permanently remove a table and all its data. The "DELETE" statement is used for removing specific rows or data from a table, not the table itself.

To delete a table using the "DROP TABLE" statement, you would use the following syntax:

```sql
DROP TABLE table_name;
```

- `table_name`: This is the name of the table you want to drop.

Here's an example of how to use "DROP TABLE" to delete a table named "employees":

```sql
DROP TABLE employees;
```

Please exercise caution when using the "DROP TABLE" statement because it permanently deletes the entire table, including all of its data, columns, indexes, constraints, and triggers. This action cannot be undone, so make sure you have appropriate permissions and are absolutely certain you want to remove the table and its contents.

If you want to delete specific rows or data from a table while keeping the table structure intact, you should use the "DELETE" statement with a condition to specify which rows to remove, rather than using "DROP TABLE."