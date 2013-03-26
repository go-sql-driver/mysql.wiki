Many use cases are covered by the [tests of Go-MySQL-Driver](https://github.com/go-sql-driver/mysql/blob/master/driver_test.go "Golang MySQL driver tests"). You might find what you are looking for there.

## Prepared Statements
Assume an empty table with the following layout:
```
+--------------+---------+------+-----+---------+-------+
| Field        | Type    | Null | Key | Default | Extra |
+--------------+---------+------+-----+---------+-------+
| number       | int(11) | NO   | PRI | NULL    |       |
| squareNumber | int(11) | NO   |     | NULL    |       |
+--------------+---------+------+-----+---------+-------+
```
In this example we prepare two statements - one for inserting tuples (rows) and one to query.

```go
package main

import (
	"database/sql"
	"fmt"
	_ "github.com/go-sql-driver/mysql"
)

func main() {
	db, err := sql.Open("mysql", "user:password@/database")
	if err != nil {
		panic(err.Error())
	}
	defer db.Close()

	// Prepare statement for inserting data
	stmtIns, err := db.Prepare("INSERT INTO squareNum VALUES( ?, ? )") // ? = placeholder
	if err != nil {
		panic(err.Error())
	}
	defer stmtIns.Close() // Close the statement when we leave main() / the program terminates

	// Prepare statement for reading data
	stmtOut, err := db.Prepare("SELECT squareNumber FROM squarenum WHERE number = ?")
	if err != nil {
		panic(err.Error())
	}
	defer stmtOut.Close()

	// Insert square numbers for 0-24 in the database
	for i := 0; i < 25; i++ {
		_, err = stmtIns.Exec(i, (i * i)) // Insert tuples (i, i^2)
		if err != nil {
			panic(err.Error())
		}
	}

	var squareNum int // we "scan" the result in here

	// Query the square-number of 13
	err = stmtOut.QueryRow(13).Scan(&squareNum) // WHERE number = 13
	if err != nil {
		panic(err.Error())
	}
	fmt.Printf("The square number of 13 is: %d", squareNum)

	// Query another number.. 1 maybe?
	err = stmtOut.QueryRow(1).Scan(&squareNum) // WHERE number = 1
	if err != nil {
		panic(err.Error())
	}
	fmt.Printf("The square number of 1 is: %d", squareNum)
}
```

## Ignoring NULL values

_Note: This might cause problems in Go 1.0 since the conversion from integer types to []byte is missing. [The Issue is fixed in Go 1.1+](https://code.google.com/p/go/source/detail?r=1ec96e11707fb211ac58b0c27f7ef5b0e374d501)_

Maybe you already encountered this error:
`sql: Scan error on column index 1: unsupported driver -> Scan pair: <nil> -> *string`

Normally you would use [`sql.NullString`](http://golang.org/pkg/database/sql/#NullString) in such a case. But sometimes you don't care if the value is `NULL`, you just want to treat it as an empty string.

You can do this with a small workaround, which takes advantage of the fact, that a [nil-[]byte gets converted to an empty string](http://play.golang.org/p/nivY1yBK3x).

Instead of using `*string` as a `rows.Scan(...)` destination, you simple use `*[]byte` (or [`*sql.RawBytes`](http://golang.org/pkg/database/sql/#RawBytes)), which can take the `nil` value:

```go
[...]
var col1, col2 []byte

for rows.Next() {
	// Scan the value to []byte
	err = rows.Scan(&col1, &col2)

	// Use the string value
	fmt.Println(string(col1), string(col2))
}
```

## [`time.Time`](http://golang.org/pkg/time/#Time) from `DATETIME`value

Due to [Issue #9](https://github.com/go-sql-driver/mysql/issues/9) Go-MySQL-Driver currently doesn't support `Scan(*time.Time)`. Here is a simple workaround:
```go
package main

import (
	"database/sql"
	"fmt"
	_ "github.com/go-sql-driver/mysql"
	"time"
)

func main() {
	// Open database connection
	db, err := sql.Open("mysql", "user:password@/dbname")
	if err != nil {
		panic(err.Error())
	}
	defer db.Close()

	// Execute the query
	rows, err := db.Query("SELECT timestamp FROM table")
	if err != nil {
		panic(err.Error())
	}

	var ts string
	var tt time.Time

	// Fetch rows
	for rows.Next() {
		// Scan the value to string
		err = rows.Scan(&ts)
		if err != nil {
			panic(err.Error())
		}

		// Parse the string to time.Time
		tt, err = time.Parse("2006-01-02 15:04:05", ts) // this assumes UTC as timezone
		if err != nil {
			panic(err.Error())
		}

		// Do something... here we just print the value
		fmt.Println(tt.String())
	}
}
```


## [`RawBytes`](http://golang.org/pkg/database/sql/#RawBytes "sql.RawBytes")

```go
package main

import (
	"database/sql"
	"fmt"
	_ "github.com/go-sql-driver/mysql"
)

func main() {
	// Open database connection
	db, err := sql.Open("mysql", "user:password@/dbname?charset=utf8")
	if err != nil {
		panic(err.Error())
	}
	defer db.Close()

	// Execute the query
	rows, err := db.Query("SELECT * FROM table")
	if err != nil {
		panic(err.Error())
	}

	// Get column names
	columns, err := rows.Columns()
	if err != nil {
		panic(err.Error())
	}

	// Make a slice for the values
	values := make([]sql.RawBytes, len(columns))

	// rows.Scan wants '[]interface{}' as an argument, so we must copy the
	// references into such a slice
	// See http://code.google.com/p/go-wiki/wiki/InterfaceSlice for details
	scanArgs := make([]interface{}, len(values))
	for i := range values {
		scanArgs[i] = &values[i]
	}

	// Fetch rows
	for rows.Next() {
		// get RawBytes from data
		err = rows.Scan(scanArgs...)
		if err != nil {
			panic(err.Error())
		}

		// Now do something with the data.
		// Here we just print each column as a string.
		var value string
		for i, col := range values {
			// Here we can check if the value is nil (NULL value)
			if col == nil {
				value = "NULL"
			} else {
				value = string(col)
			}
			fmt.Println(columns[i], ": ", value)
		}
		fmt.Println("-----------------------------------")
	}
}
```

**Feel free to contribute your own examples!**