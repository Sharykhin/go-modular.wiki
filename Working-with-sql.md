To work with native sql you have to import database package from core
```go
import "go-modular/core/database"
```

This package has DB variable (*sql.DB), which contains connection to database and provide all necessary methods.

### Inserting

Method DB.Exec executes query and if error was occured, return it, or nil

```go
if err :=database.DB.Exec("INSERT INTO TableName(column1, column2) VALUES(value1,value2)"); err != nil {
   return err
}
```

### Deleting
```go
if err :=database.DB.Exec("DELETE FROM TableName WHERE column1=value1"); err != nil {
   return err
}
```