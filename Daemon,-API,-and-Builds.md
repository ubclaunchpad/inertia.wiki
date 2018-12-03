The Inertia daemon (`inertiad`) is the component of Inertia that runs on your remote VPS. It manages your deployed projects.

## Daemon

The daemon is a server that exposes a number of endpoints over HTTPS. Both the CLI and the web app communicates with and controls the daemon through these endpoints.

Internally, `inertiad` is backed by BoltDB, an embedded key-value store, which is used to persist data across daemon restarts. Currently, this includes encrypted user credentials and environment values. 

See the [Architecture](https://github.com/ubclaunchpad/inertia/wiki/Architecture) page and the [design overview](https://github.com/ubclaunchpad/inertia#how-it-works) for more details.

## Build Procedures

The daemon uses Docker's Golang client to communicate with the host's Docker socket, which is mounted into the daemon's container at startup. This is used to manage builds.

Docker-compose is currently backed by a containerized version of `docker-compose`, and Dockerfile builds are executed through a custom `docker build` implementation using the Go API. The build code can be found in [package `build`](https://godoc.org/github.com/ubclaunchpad/inertia/daemon/inertiad/build). The legacy build code - used prior to v0.5.0, which included support for Heroku-style builds via `herokuish` - can be found in  [`bobheadxi/go-build`](https://godoc.org/github.com/bobheadxi/go-build).

## Daemon API

### Core

Endpoint | Method | Function
:---------- | :------------------: | ---
`/` | `ANY` | Returns "ok" if daemon is online
`/webhook` | `POST` | Receives payloads from a git host (ie GitHub)
`/status` | `GET` | Returns information about current state of daemon
`/up` | `POST` | Brings project online on remote
`/down` | `POST` | Brings project offline on remote
`/reset` | `POST` | Resets remote deployment configuration
`/env` | `POST` | Set/remove custom environment variables
`/env` | `GET` | Retrieves and lists custom environment variables

### Users

Endpoint | Method | Function
:---------- | :------------------: | ---
`/user/validate` | `GET` | Blank endpoint for validating a token
`/user/login` | `POST` | Logs in user with given credentials
`/user/logout` | `POST` | Logs out user
`/user/list` | `GET` | Lists currently registered users
`/user/add` | `POST` | Adds user with given credentials
`/user/remove` | `POST` | Removes user
`/user/reset` | `POST` | Resets all users
`/user/totp/enable`  | `POST` | Enables TOTP for user
`/user/totp/disable`  | `POST` | Disables TOTP for user
