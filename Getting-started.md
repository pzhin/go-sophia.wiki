#Getting started
## Install
go-sophia hasn't external dependencies. All necessary code is included.

The sophia sources are bundled with the go-sophia, so you should make only one command to install it.

`go get github.com/pzhin/go-sophia`

You can pass extra flags to compile C code via CGO_CFLAGS, CGO_CPPFLAGS, CGO_CXXFLAGS, CGO_FFLAGS and CGO_LDFLAGS environment variables. [See more](https://golang.org/cmd/cgo/)
##Common Workflow
Basic workflow is simple:

 * create sophia environment sophia.NewEnvironment()
 * set options using env.SetInt(), env.SetString(), env.Set(), define sophia.path
 * create schema, sophia.Schema{}, schema.AddKey(), schema.AddValue()
 * define databases with schema, env.NewDatabase()
 * set expected cache size db.name.compaction.cache
 * open environment, env.Open()
 * do transaction processing using db.Document(), db.Set(), db.Get(), db.Delete(), db.Upsert() (not implemented yet), db.Cursor(), env.BeginTx(), tx.Commit(), tx.Rollback(), env.Destroy(), db.Destroy()
 * on finish stop environment, env.Destroy()
```
env, err := sophia.NewEnvironment()
env.Set("sophia.path", "/tmp/sophiadb_example")

schema := &sophia.Schema{}
schema.AddKey("key", sophia.FieldTypeString)
schema.AddValue("value", sophia.FieldTypeString)

db, err := env.NewDatabase("example_db", schema)

env.Set("db.example_db.compaction.cache", 4*1024*1024*1024)
env.Open()
/* do transactions*/
env.Destroy()
```
##Examples
###Define database
```
env, err := sophia.NewEnvironment()

env.Set("sophia.path", "/tmp/sophia")

schema := &sophia.Schema{}
schema.AddKey("key", sophia.FieldTypeString)
schema.AddValue("value", sophia.FieldTypeString)

db, err := env.NewDatabase("test", schema)
env.Open()
defer env.Close()
```
###Set
```
doc := db.Document()
doc.Set("key", "key")
doc.Set("value", "Value")
err := db.Set(doc)
doc.Free()
```
###Get
```
doc := db.Document()
doc.Set("key", "key")
result, err := db.Get(doc)
doc.Free()
/* result usage */
result.Destroy()
```
###Delete
```
doc := db.Document()
doc.Set("key", "key")
err := db.Delete(doc)
doc.Free()
```