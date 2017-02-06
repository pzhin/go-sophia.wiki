#Getting started
## Install
go-sophia hasn't external dependencies. All necessary code is included.

The sophia sources are bundled with the go-sophia, so you should make only `go get github.com/pzhin/go-sophia` to install it.
##Common Workflow
Basic workflow is simple:

 * create sophia environment sophia.NewEnvironment()
 * set options using env.SetInt(), env.SetString(), env.Set(), define sophia.path
 * create schema, sophia.Schema{}, schema.AddKey(), schema.AddValue()
 * define databases with schema, env.NewDatabase()
 * set expected cache size db.name.compaction.cache
 * open environment, env.Open()
 * do transaction processing using sp_document(), sp_set(), sp_get(), sp_delete(), sp_upsert(), sp_cursor(), sp_begin(), sp_commit(), sp_destroy()
 * on finish stop environment, env.Destroy()
```
env, err := sophia.NewEnvironment()
env.Set("sophia.path", "/tmp/sophiadb_example")

schema := &sophia.Schema{}
schema.AddKey("key", sophia.FieldTypeString)
schema.AddValue("value", sophia.FieldTypeString)

db, err := env.NewDatabase("example_db", schema)

env.Set("db.test.compaction.cache", 4*1024*1024*1024)
env.Open()
/* do transactions */
env.Destroy()
```