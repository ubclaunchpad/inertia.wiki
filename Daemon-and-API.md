The Inertia daemon (`inertiad`) is the component of Inertia that runs on your remote VPS. It manages your deployed projects.

## Daemon Architecture

The daemon is a server that exposes a number of endpoints over HTTPS. Both the CLI and the web app communicates with and controls the daemon through these endpoints.

Internally, `inertiad` is backed by BoltDB, an embedded key-value store, which is used to persist data across daemon restarts. Currently, this includes encrypted user credentials and environment values. 

The daemon uses Docker's Golang client to communicate with the host's Docker socket, which is mounted into the daemon's container at startup.

The following graph gives an overview of the project's package structure:

![inertia architecture](https://user-images.githubusercontent.com/23356519/44950287-8d5d5980-adf8-11e8-9bef-ed8e18a5a5b5.png)

## API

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
`user/validate` | `GET` | Blank endpoint for validating a token
`user/login` | `POST` | Logs in user with given credentials
`user/logout` | `POST` | Logs out user
`user/list` | `GET` | Lists currently registered users
`user/add` | `POST` | Adds user with given credentials
`user/remove` | `POST` | Removes user
`user/reset` | `POST` | Resets all users

## Build Procedures

Docker-compose and Heroku are currently backed by containerized versions of `docker-compose` and `herokuish` respectively, and Dockerfile builds are executed through a custom `docker build` implementation using the Go API.