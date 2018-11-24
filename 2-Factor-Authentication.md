This document details Inertia's 2-factor authentication capabilities.

## TOTP Walkthrough

Example:

1. A user called `bruno` using deployment `local` enables TOTP (note that this requires re-authentication with the username and password). 

![screen shot 2018-11-23 at 7 44 05 pm](https://user-images.githubusercontent.com/9647946/48964293-f87e7e00-ef58-11e8-8d9f-a1b5fece91c9.png)

2. The user logs in user TOTP.

![image](https://user-images.githubusercontent.com/9647946/48964307-8b1f1d00-ef59-11e8-941d-b87182830ce1.png)

3. The user disables TOTP (note that this only requires a valid auth token).

![image](https://user-images.githubusercontent.com/9647946/48964318-b86bcb00-ef59-11e8-9b92-56ded84983ed.png)
