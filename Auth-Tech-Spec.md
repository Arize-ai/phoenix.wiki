## User Stories

Persona | Use Case
------- | --------
Amy is a first-time user of Phoenix who is dogfooding notebooks in Colab. She does not have a specific use-case in mind, but expects the tools she uses to be straightforward and simple. | Amy is still being introduced to Phoenix as a product and has not yet learned that Phoenix is both a notebook tool and an application that can be self-hosted. She does not need any authentication while running in the notebook.
Alex is a student and individual user of Phoenix working on a personal project. He has heard about Arize-Phoenix and its capabilities for experimentation and iteration. His project is in the early stages of development and runs entirely locally. | Alex is running Phoenix locally via the command line with python -m phoenix.server.main serve. He wants traces to be persisted to disk so that he can curate a dataset and iterate on his project over the course of several independent sessions. He neither wants nor expects Phoenix to come with any authentication. He appreciates how straightforward it is to use as a tool for local development.
Betty works on a small team at a startup that has just deployed their first LLM application to production. They are early in their observability journey, but realize that they don’t have a way to incrementally improve the performance of their application, and so are investigating tooling for instrumentation, datasets, and experiments. They care mainly about ease of use and a good onboarding experiment. | Betty requires authentication since her traces contain private customer data, but her team doesn’t want to pay for a third-party OAuth2 provider such as Auth0. Her team uses Grafana, and she wants a similar first-touch experience that requires no additional integration or setup. Her team likes Phoenix from a product perspective, but they think it’s a hassle to set up a reverse proxy with their own auth. She doesn’t even want to bother with an SMTP relay for resetting passwords and is willing to manually edit a database if someone on her team forgets their password. She is used to working with API keys when dealing with LLM inference services and expects to be able to configure her instrumentation code similarly.
Brian was a participant at a hackathon sponsored by Arize and LlamaIndex. He heard the pitch for LlamaTrace, gave it a try, and is now a user and evangelist for both Phoenix and LlamaIndex in his company. He is using hosted Phoenix for a project at work. | Brian wants to demonstrate the value of using LlamaIndex with Phoenix to his team by building an assistant for his company’s proprietary data. He has followed the LlamaTrace documentation for configuring his instrumentation, and expects everything to just work. He does not even realize that the authentication in his case is handled by a LlamaTrace service that is separate from Phoenix itself.
Cathy is a long-time user of Phoenix whose team has deployed a self-hosted Phoenix behind a reverse proxy with their own authentication. She is excited to hear that Phoenix now natively supports authentication. Her company already uses Auth0 throughout the organization. | Cathy doesn’t want just anyone with access to the domain where Phoenix is hosted to be able to create an account and sign in. Rather, she wants to use Auth0 to administrate who has access to Phoenix, so she has control over who can see traces and so that credentials for departing team members can easily be revoked.
Carl works at a consulting firm helping enterprise companies adopt generative AI. His team is currently working with a client who is developing their first assistant. | Carl wants to deploy an instance of Phoenix to educate his client on observability and evaluation. He administrates his team of engineers in a third-party OAuth2 provider (e.g., Google Identity), but he also wants his clients to be able to create accounts and sign in with no additional help when provided with the link to the host instance of Phoenix.
Diana is deeply familiar with Phoenix. She subscribes to release notes and has incorporated Phoenix deeply within her startup's infrastructure, going so far as to leverage undocumented REST and GraphQL APIs to build out bespoke workflows for datasets, experiments, and human annotations. The thing she values about Phoenix is its hackability. | Diana wants to be able to interact with Phoenix GraphQL and REST APIs in a secure manner. She not only wants API keys to be scoped to particular users, but she wants those keys to expire after a set amount of time. For things like annotations in particular, she wants to be able to attribute the source of the annotation to a particular user on her team.

## Local Auth

### Password Salting

Salted passwords will be used to protect against brute-force attacks using hash tables or rainbow tables. Per-user salts will be generated and stored in plaintext in the users table. A new salt should be generated each time a password is created or changed.

[Diagram illustrating password salting](https://link.excalidraw.com/readonly/JUi5RRt0gux78yhWwgBb)

### Local Auth Flow With Salted Passwords

Password hashes will be computed using a cryptographic hash function. The ideal hash function is slow and adjustable in terms of its computation time and memory usage. We should aim for the hash to be computable within one second on the weakest hardware on which Phoenix might run (e.g., the cheapest EC2 instance).

Cryptographic Hash Function | Slow (protects against brute-force attacks) | Adjustable Time | Adjustable Memory | Ships in Python stdlib
SHA256
PBKDF2 with SHA256
bcrypt (used by Auth0)
scrypt
argon2


For more information on salted passwords, see:

- https://auth0.com/blog/hashing-passwords-one-way-road-to-security/ 
- https://auth0.com/blog/adding-salt-to-hashing-a-better-way-to-store-passwords/ 
- https://auth0.com/blog/hashing-in-action-understanding-bcrypt/ 
- https://docs.djangoproject.com/en/5.0/topics/auth/passwords

## User Flows

### Updating Profile Information

Users need to be able to change profile information associated with their account, including their username, email address, and password. This will require a GraphQL resolver that accepts a user’s ID and current password (to verify once again the identity of the user) as well as the field(s) to be updated (username, email address, new password). The resolver will first check the correctness of the current password. If the password is being reset, it will generates a new salt for the user, compute the hashed password, and stores both in the users table. The reason for generating a new salt in this case is to frustrate in-progress brute-force attacks, which makes resetting your password a useful defense if you believe you are under attack. Importantly, a user should only be able to invoke this resolver on their own account.

### User Administration

Admin users will have access to a user administration page that will show all users in a table. This page will allow admins to:

- create new users
- modify existing users, including their usernames, email addresses, role, and passwords (note that admins won’t be able to view passwords, only change them)
- delete existing users

When no SMTP server is configured, users can recover their passwords with the help of an admin by:

- requesting that an admin change their password to a temporary password
- logging in with the temporary password
- changing their password in the UI

Admins should be able to change their own role and the roles of other users, changing regular users to admins and vice-versa. We should guarantee that there is always at least one admin by preventing any action that would remove the last admin.

### Resetting Passwords Manually

As a last resort, admins must be able to reset their own forgotten passwords by manually editing the database. This is mainly a documentation task. Utility functions for generating salts and computing password hashes must be documented. We must provide explicit instructions and scripts for the administrator to:

- find their row in the users table and copy their salt
- compute the hashed password with their salt and the password of their choice
- update their hashed password in the users table

### Handling Security Breaches

We should provide a guide for users to follow when they suspect their database has been compromised. In this case, an admin should:

- reset the client secret to a new, randomly generated value
- generate unique temporary passwords and salts for each user, compute hashed passwords, and update the users table
- securely send the temporary passwords to each user with instructions to log in and reset their password immediately

We should provide an example script to automate this process.

### Email Password Reset

If an SMTP server is configured, we will allow users to request a password reset link be sent to their registered email. This email will contain:

- a button linking users to a password reset page
- an anchor link to the same page with explicit instructions to copy/ paste into the browser address bar
- the amount of time for which the link is valid (e.g., “You must reset your password within 15 minutes.”)

The URL of the password reset page will contain a JWT password reset token, whose payload might look like:

```json
{
  "phoenix_email": "user@domain.com",
  "iat": 1516239022,
  "exp": 1516242622
}
```

where “iat” and “exp” are registered claims standing for “issued at” and “expired at”, respectively. Importantly, this JWT will have been signed with the user’s password hash, which changes once the user’s password is reset. This ensures that the token can only be [used once without introducing statefulness](https://www.jbspeakr.cc/howto-single-use-jwt/).

### API Keys

API keys will be issued as randomly generated opaque strings associated with a particular user. At creation time, the user will supply a unique name, an optional description, and an optional “valid for” from a dropdown (e.g., “valid for 1 month). If no “valid for” is supplied, the API key will never expire. The API key will be generated and the user will have the opportunity to store the key before it disappears. Similarly to passwords, only the salt and hashed value will be stored in the table, not the API key itself. The last four characters of each key will also be stored and shown in the UI to help users disambiguate between their keys. Users will have affordances to create new keys and view and delete existing keys.

Both the GraphQL and REST APIs will have middleware to validate API keys passed as request headers.
