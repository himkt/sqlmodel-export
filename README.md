# sqlmodel-export

Export SQLAlchemy or SQLModel metadata as `CREATE` SQL for PostgreSQL, SQLite,
or MySQL. Generation works offline: no database, driver, or Alembic required.

## Install

Install it into the same environment as your application:

```sh
uv add --dev sqlmodel-export
```

## Usage

```sh
sqlmodel-export myapp.models:SQLModel.metadata --dialect postgresql --output schema.sql
sqlmodel-export myapp.models:Base.metadata --dialect sqlite
```

The target is `module.path:attribute.path` and must resolve to a
`sqlalchemy.MetaData`. Without `--output`, SQL goes to stdout.

The target module must import every model you want exported, because tables are
registered when model classes are defined:

```python
# myapp/models/__init__.py
from sqlmodel import SQLModel
from .user import User
from .order import Order
```

### Python API

```python
from sqlmodel_export import export_ddl, load_metadata

metadata = load_metadata("myapp.models:Base.metadata")
sql = export_ddl(metadata, dialect="postgresql")
```

## Notes

- Output follows SQLAlchemy's `metadata.create_all()` sequence, including
  constraints, indexes, PostgreSQL enums, and DDL event hooks.
- Loading a target imports your application code, so it must import cleanly
  without a database connection.
- This tool covers initial schema creation only, not migrations or diffs.

## Development

```sh
uv sync --locked
uv run --locked --group compatibility pytest tests
```

## License

MIT
