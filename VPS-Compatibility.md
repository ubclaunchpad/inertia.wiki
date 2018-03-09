Inertia is designed to work with any platform that supports Docker. For the most part, Inertia will be able to install Docker and set up the Inertia daemon without any extra intervention. This page documents confirmed Inertia behaviour on various VPS platforms, though it is not exhaustive.

VPS Platform | Min. Inertia Version | Notes
------------ | :------------------: | ---
Ubuntu 14.04+ | `v0.1.0` | 
Centos 7+ | `v0.1.0` | 
Debian 8+ | `v0.1.0` | 
Amazon Linux | `v0.1.1` | You may have to manually expose port `8081` for the daemon.

If Inertia does not set up properly using `inertia $REMOTE init`, please open a issue. However, you should usually be able to get around the setup by installing Docker on your VPS manually.