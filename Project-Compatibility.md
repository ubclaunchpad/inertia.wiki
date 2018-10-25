At the moment, Inertia requires that your project be hosted on GitHub, and can deploy the following project types:

Type | Min. Inertia Version | Notes
:----------: | :------------------: | ---
docker-compose | `v0.1.0` | 
Heroku buildpacks | `v0.2.0` | Only supports `web` process. **Will be DEPRECATED in next release** (still compatible as of `v0.4.4`, [commit](https://github.com/ubclaunchpad/inertia/commit/5796f0523d7aaa8f5030bce7953b5e585327d1df))
Dockerfile | `v0.3.0` | No advanced features like `.dockerignore`