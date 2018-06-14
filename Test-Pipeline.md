Inertia' test pipeline covers as much of a deployment's lifecycle as possible. It includes:

- unit tests for internal functionality
- integration tests for builds, and the repository contains test projects for each build procedure
- integration tests for git SSH functionality, through the `inertia-deploy-test` repository and a provided read-only key
- integration tests for the entire bootstrap process (`inertia [remote] init`)
    - Travis executes each test on a variety of mock VPS services, provided via SSH-enabled Docker containers

Setting this up locally is described in [CONTRIBUTING.md](https://github.com/ubclaunchpad/inertia/blob/master/CONTRIBUTING.md#setting-up-a-testing-environment) and involves executing a bunch of provided scripts in the correct order.

These tests are continuously executed by Travis CI. This [blog post](https://medium.com/ubc-launch-pad-software-engineering-blog/optimizing-travis-ci-pipelines-36973aea3758) goes over Inertia's Travis builds and the work recently undertaken to optimize it.