First create configuration file `test/.mssql.json`.

```json
{
	"user": "...",
	"password": "...",
	"server": "localhost",
	"database": "master"
}
```

To run specific integration tests, use those commands:

```shell
npm run-script test-tedious
npm run-script test-msnodesql
npm run-script test-tds
```