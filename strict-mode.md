Before v1.4, this driver used to support a driver-side "strict" mode where all MySQL warnings a treated as errors.
This mode could lead to data-corruption and broken connections (see e.g. issues [#556](https://github.com/go-sql-driver/mysql/issues/556), [#602](https://github.com/go-sql-driver/mysql/issues/602), [#635](https://github.com/go-sql-driver/mysql/issues/635)).
As of v1.4, this mode has therefore been removed.

A server-side strict mode, which is safe for production use, can be set via the [`sql_mode`](https://dev.mysql.com/doc/refman/5.7/en/sql-mode.html) system variable.

By default MySQL also treats notes as warnings. Use [`sql_notes=false`](http://dev.mysql.com/doc/refman/5.7/en/server-system-variables.html#sysvar_sql_notes) to ignore notes.