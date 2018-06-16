The Inertia daemon (`inertiad`) is the component of Inertia that runs on your remote VPS. It manages your deployed projects.

## Daemon Architecture

The daemon is a server that exposes a number of endpoints over HTTPS. Both the CLI and the web app communicates with and controls the daemon through these endpoints.

Internally, `inertiad` is backed by BoltDB, an embedded key-value store, which is used to persist data across daemon restarts. Currently, this includes encrypted user credentials and environment values. 

The daemon uses Docker's Golang client to communicate with the host's Docker socket, which is mounted into the daemon's container at startup.

## Build Procedures

Docker-compose and Heroku are currently backed by containerized versions of `docker-compose` and `herokuish` respectively, and Dockerfile builds are executed through a custom `docker build` implementation using the Go API.