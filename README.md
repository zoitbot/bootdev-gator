
# gator

Lightweight CLI for aggregating and browsing RSS/blog feeds backed by Postgres.

**Overview**
- `gator` is a small Go CLI that reads feeds, stores items in Postgres, and provides commands to browse and manage feeds.

**Prerequisites**
- Install Go and make sure `GOPATH`/`GOBIN` are set if you use `go install` default paths.
- Install PostgreSQL and create a database for `gator` to use.

## Installation

Install the CLI from source:

```
go install github.com/zoitbot/bootdev-gator@latest
```

After `go install` the `gator` binary will be placed in your `GOBIN` or `$(go env GOPATH)/bin` and can be run directly.

## Configuration

`gator` looks for a JSON config file named `.gatorconfig.json` in the user's home directory. The file must contain a `db_url` key with the Postgres DSN.

Example file (~/.gatorconfig.json):

```
{
	"db_url": "postgres://username:password@localhost:5432/gatordb?sslmode=disable"
}
```

- Replace `username`, `password`, `localhost`, `5432`, and `gatordb` with your values.
- The `db_url` value must be a valid Postgres connection string / DSN.

## Usage

```
gator <command> [args...]
```

Common commands:

- `gator register <username>`: Register a username
- `gator users`: List registered users
- `gator login <username>`: Login as a registered username
- `gator reset`: Clean up database
- `gator feeds`: List registered feeds
- `gator addfeed <name> <rss-url>`: Add a feed and follow it.
- `gator follow <url>`: Follow a registered feed
- `gator unfollow <url>`: Unfollow a feed
- `gator following`: List followed feeds
- `gator browse [limit]`: List followed feeds posts. By default 2.
- `gator agg <time-between-fetchs>`: Long running process. Fetch registered feeds one by one saving posts in a loop.
