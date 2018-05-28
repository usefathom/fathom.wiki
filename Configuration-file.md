All configuration in Fathom is optional. If you supply no configuration values then Fathom will default to using a SQLite database in the current working directory.

Most likely, you want to use MySQL or PostgreSQL if you're planning on running Fathom for longer periods of time though.

To do so, either create a `.env` file in the working directory of your Fathom application or point Fathom to your configuration file by specifying the `--config` flag when starting Fathom.

`
fathom --config=/home/john/fathom.env server
`

The default configuration looks like this:

```
FATHOM_DEBUG=true
FATHOM_DATABASE_DRIVER="sqlite3"
FATHOM_DATABASE_NAME="./fathom.db"
FATHOM_DATABASE_USER=""
FATHOM_DATABASE_PASSWORD=""
FATHOM_DATABASE_HOST=""
FATHOM_SECRET="random-secret-string"
```

| Name        | Description           | 
| ------------- |:-------------:|
| FATHOM_DEBUG | |
| FATHOM_DEBUG | |
| FATHOM_DEBUG | |
| FATHOM_DEBUG | |
| FATHOM_DEBUG | |
| FATHOM_DEBUG | |