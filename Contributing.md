**Contributions are very welcome!** I will happily accept your pull request if it:

- has tests
- looks reasonable
- does not break backwards compatibility

## Testing

First create configuration file `test/.mssql.json` with this content:

```json
{
	"user": "...",
	"password": "...",
	"server": "localhost",
	"database": "master",
	"options": {
		"encrypt": false
	}
}
```

To run unit test, use:

```shell
npm test
```

To run specific integration tests, use:

```shell
npm run-script test-tedious
npm run-script test-msnodesqlv8
npm run-script test-cli
```