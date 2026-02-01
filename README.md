# Interactive DuckDB Extension For Quarto

Run DuckDB SQL queries interactively from Quarto HTML documents and Revealjs presentations. DuckDB runs entirely in your browser using WebAssembly - no server required!

## Features

- 🦆 **DuckDB WASM**: Full DuckDB SQL support running in the browser
- ✏️ **Editable queries**: Modify and re-run SQL queries on the fly
- ⌨️ **Keyboard shortcuts**: Run queries with `Ctrl+Enter` / `Cmd+Enter`
- 📊 **Multiple databases**: Support for multiple database instances
- 🔒 **Read-only mode**: Optionally disable query editing
- 📁 **External data**: Load Parquet, CSV, and JSON files from URLs
- 🎨 **Styled output**: Clean, responsive result tables

## Installing

```bash
quarto add Alaburda/interactive-duckdb
```

This will install the extension under the `_extensions` subdirectory. If you're using version control, you will want to check in this directory.

> **Note**: It is recommended to use Quarto version 1.3 or later.

## Using

### Basic Setup

First, add the `interactive-duckdb` filter to your document YAML:

```yaml
---
filters:
  - interactive-duckdb
databases:
  - name: mydb
---
```

Then create interactive SQL code blocks using `{.sql}` with the `.interactive` class and your database name as another class:

````markdown
```{.sql .interactive .mydb}
SELECT * FROM my_table;
```
````

### Complete Example

```yaml
---
title: "My DuckDB Document"
format: html
filters:
  - interactive-duckdb
databases:
  - name: demo
---
```

````markdown
## Create a Table

```{.sql .interactive .demo}
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name VARCHAR,
    email VARCHAR
);

INSERT INTO users VALUES
    (1, 'Alice', 'alice@example.com'),
    (2, 'Bob', 'bob@example.com');

SELECT * FROM users;
```
````

### Loading External Data

You can load data from URLs in various formats:

```yaml
databases:
  # Load an existing DuckDB database file
  - name: mydata
    path: "https://example.com/database.duckdb"
    format: duckdb
  
  # Load from Parquet
  - name: sales
    path: "https://example.com/sales.parquet"
    format: parquet
  
  # Load from CSV
  - name: customers
    path: "https://example.com/customers.csv"
    format: csv
  
  # Load from JSON
  - name: products
    path: "https://example.com/products.json"
    format: json
  
  # Execute SQL script to create tables
  - name: hr
    path: "https://example.com/schema.sql"
    format: sql
```

#### Loading DuckDB Files

When loading an existing `.duckdb` file, all tables from that database become available:

```yaml
databases:
  - name: analytics
    path: "https://example.com/analytics.duckdb"
    format: duckdb
```

Then query any table that exists in that database:

````markdown
```{.sql .interactive .analytics}
SELECT * FROM existing_table LIMIT 10;
```
````

### Read-Only Mode

Use `editable: false` to prevent users from modifying the query:

```yaml
databases:
  - name: demo_readonly
    editable: false
```

````markdown
```{.sql .interactive .demo_readonly}
SELECT 'This query cannot be edited' as message;
```
````

### Multiple Databases

You can define multiple databases and use them in different code blocks:

```yaml
databases:
  - name: db1
  - name: db2
  - name: readonly_db
    editable: false
```

### Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `name` | string | required | Name of the database (used as CSS class) |
| `path` | string | `""` | URL to data file (for single file) |
| `format` | string | `"sql"` | Format: `duckdb`, `parquet`, `csv`, `json`, or `sql` |
| `editable` | boolean | `true` | Whether the code block is editable |
| `files` | array | `[]` | Multiple files to load (for joins) |

### Loading Multiple Files for Joins

Load multiple data files into a single database to perform joins:

```yaml
databases:
  - name: shop
    files:
      - name: products
        path: "products.parquet"
        format: parquet
      - name: orders
        path: "orders.parquet"
        format: parquet
      - name: customers
        path: "customers.parquet"
        format: parquet
```

Then query with joins:

````markdown
```{.sql .interactive .shop}
SELECT c.name, p.name as product, o.quantity
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN products p ON o.product_id = p.product_id;
```
````

### Supported Data Formats

| Format | Description |
|--------|-------------|
| `duckdb` or `db` | Existing DuckDB database file (`.duckdb`) |
| `parquet` | Apache Parquet columnar file |
| `csv` | Comma-separated values file |
| `json` | JSON data file |
| `sql` | SQL script to execute (CREATE TABLE, INSERT, etc.) |

## Supported Output Formats

### HTML Documents

Works with standard Quarto HTML output:

```yaml
format: html
```

### Revealjs Presentations

Works with Quarto Revealjs presentations:

```yaml
format: revealjs
```

## Example Files

See the included example files:

- [example.qmd](example.qmd) - Basic HTML example
- [example-revealjs.qmd](example-revealjs.qmd) - Revealjs presentation example

## Tips

1. **Multiple statements**: You can run multiple SQL statements separated by semicolons
2. **State persists**: Tables and data persist within a database session
3. **Browser refresh**: Refreshing the page resets the database
4. **Large data**: For large datasets, prefer Parquet format for faster loading

## Limitations

- The `embed-resources: true` option may not work properly with this extension
- Database state is not persisted across page refreshes
- Very large datasets may impact browser performance

## Browser Support

This extension uses DuckDB WASM which requires a modern browser with WebAssembly support:

- Chrome 57+
- Firefox 52+
- Safari 11+
- Edge 16+

## Acknowledgements

This extension is built on top of:

- [DuckDB WASM](https://duckdb.org/docs/api/wasm/overview.html) - The amazing in-browser analytical database
- [Quarto](https://quarto.org/) - The open-source scientific and technical publishing system

Inspired by the [interactive-sql](https://github.com/shafayetShafee/interactive-sql) extension by Shafayet Khan Shafee.

## License

MIT License
