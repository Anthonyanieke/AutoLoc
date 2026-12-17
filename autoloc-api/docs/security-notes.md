# Security notes

## Route rules
- /actuator/health and /actuator/prometheus and /api/public/** are open to everyone.
- /api/admin/** requires the ADMIN role.
- /api/** requires the USER or ADMIN role.
- Everything else requires authentication.

The admin rule comes before /api/** because Spring checks rules in order and uses the first match. If /api/** came first, a USER would also reach the admin routes.

## 401 vs 403
401 Unauthorized: the user is not authenticated (no or wrong login).

403 Forbidden: the user is logged in but does not have the right role.

## Password encoding
Passwords are encoded with BCrypt so they are never stored in plain text. BCrypt is a one-way hash, so a leaked database does not reveal the passwords.

## In-memory users
In-memory users are fine for a classroom exercise but not for production: they are hard-coded, cannot be changed without redeploying, and are lost when the app stops.

To load users and roles from MySQL, we would create User and Role entities, a repository, and a UserDetailsService that reads them from the database.