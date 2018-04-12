# Reset Password
Resetting user password is a three step process:
1. [Initiate a password reset](https://github.com/vineet-ld/masterdrive-api/wiki/Initiate-a-Password-Reset)
2. [Get a reset token](https://github.com/vineet-ld/masterdrive-api/wiki/Get-Reset-Token)
3. [Update the password](https://github.com/vineet-ld/masterdrive-api/wiki/Update-Password)


Password can also be changed by [PUT /user], but that call requires authentication. *Reset Password* updates the user password without authentication. Hence, it requires a three-step process. These set of calls are suitable for implementing the *Forgot Password* feature.

[PUT /user]: https://github.com/vineet-ld/masterdrive-api/wiki/Change-User-Details