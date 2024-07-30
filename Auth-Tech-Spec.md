# Authentication Spec

⚠️ This spec is in progress.

## Context

Phoenix has evolved from a notebook tool to an application backed by a database and deployed as an OCI container. Since building persistence into Phoenix, the most common ask from end users has been the ability to deploy Phoenix with authorization. While it's currently possible to secure an instance of Phoenix by deploying it behind a reverse-proxy and implementing custom authentication, this requires significant effort and expertise on the part of the user. Not only are spans, traces, and datasets potentially private, but certain planned features such as prompt playground require the storage of API keys. Building auth will allow users to easily and securely store sensitive data in deployed instances of Phoenix and will unlock development on a new set of features.

Our goal is to enable users to deploy authenticated instances of Phoenix in a straightforward and secure way.

## Design Goals

### Easy to Deploy, Easy to Use

One of our guiding principles is that Phoenix should be easy to use and should provide a great first-touch experience, including during setup and deployment.  Deploying Phoenix is about as simple as possible, involving a single OCI container and an optional instance of Postgres. It should require minimal additional effort on the part of the user to deploy Phoenix with authorization.

### Secure and Performant

We must also provide a secure solution that meets moderns standard for authentication, while balancing concerns for performance of the system as a whole.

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

## User Flows

To make sure Phoenix is easy to deploy, users should not be required to configure third-party authorization services that introduce additional steps to the setup and deployment process. For this reason, Phoenix will offer a local authentication flow. Similarly, we should not require users to configure an SMTP server to perform basic operations such as resetting forgotten passwords.

### Local Auth Deployment and First Touch

To deploy Phoenix with local authentication, the user configures one additional environment variable:

- `PHOENIX_SECRET`: A secret used to sign and validate tokens and API keys. We will provide a strong recommendation in our documentation to randomly generate the secret in a secure way (e.g., `openssl rand -base64 32`) and will require secrets to be of a certain length to discourage weak secrets.

When Phoenix spins up for the first time, the user will be shown a sign up form field with instructions to enter their username, email address, and password, and will be told that they will be the first admin user. Passwords less than some minimum number of characters in length will be rejected. After entering their credentials, they will be redirected to the home page.

### User Administration

Admin users will have access to a user administration page accessible via the left sidebar that will show all users in a table. This page will allow admins to:

- create new users
- view profiles for existing users, including username, email address, and role (admin vs. non-admin)
- modify profiles for existing users, including username, email address, role, and password
- delete existing users

Admins will be able to change their own role and the roles of other users, converting non-admins to admins and vice-versa. We will guarantee that there is always at least one admin by preventing actions that would remove the last admin.

### User Profiles

Admins and non-admins alike will be able to view and change their own profile information associated with their own account, including their username, email address, and password via a profile page. When the user signs in via an OAuth2 integration.

### Configuring SMTP Relay Services

Users will configure SMTP relay services via the following environment variables:

- `PHOENIX_SMTP_ENABLED`: boolean flag, whether to enable SMTP
- `PHOENIX_SMTP_HOST`: host of SMTP server
- `PHOENIX_SMTP_USER`: email address to authenticate
- `PHOENIX_SMTP_PASSWORD`: email address to authenticate
- `PHOENIX_SMTP_FROM_ADDRESS`: address used when sending out emails (defaults to `PHOENIX_SMTP_USER`)
- `PHOENIX_SMTP_FROM_NAME`: name used when sending emails (defaults to "Arize-Phoenix")

For example,

```
PHOENIX_SMTP_ENABLED=true
PHOENIX_SMTP_HOST=smtp.example.com
PHOENIX_SMTP_USER=user@example.com
PHOENIX_SMTP_PASSWORD=supersecretpassword
PHOENIX_SMTP_FROM_ADDRESS=no-reply@example.com
PHOENIX_SMTP_FROM_NAME=Phoenix App
```

SMTP relays will just be for resetting passwords at first, but we may find additional use for them down the line.

### Password Recovery

#### Via SMTP Relay

When an SMTP relay is configured, users will be able to click on a reset password link on the login page, which will prompt the user to enter their username or email address. If the input is a valid username or email address, a password recovery email will be sent to the user containing:

- a button that links to reset page
- an anchor link with explicit instructions to copy paste
- a mention of how long the user has to reset their password

The link will have a short lifespan (e.g., 15 minutes) and will be usable only once.

#### With Admin Help

When no SMTP relay is configured, users will be able to recover their passwords with the help of an admin by:

- requesting that an admin change their password to a temporary password
- logging in with the temporary password
- changing their password in the UI

Alternatively, instead of allowing admins to change user passwords directly, we can add a button by each user in the user administration table to allow admins to generate one-time password recovery links to send to users.

#### Manual Password Reset

As a last resort, admins should be able to reset their own forgotten passwords by manually editing the database. This is mainly a documentation task. Utility functions for generating salts and computing password hashes will be documented. We will provide explicit instructions for an admin to:

- find their row in the `users` table and copy their salt
- compute the hashed password with their salt and the new password of their choice
- update their hashed password in the `users` table

### Handling Security Breaches

We will provide a guide to follow when admins suspect their database has been compromised. In this case, an admin should:

- reset the secret to a new, randomly generated value
- generate unique temporary passwords and salts for each user, compute hashed passwords, and update the users table
- securely send the temporary passwords to each user with instructions to log in and reset their password immediately

We will provide an example script to automate this process.

## Managing API Keys

## Using API Keys

## Technical Considerations

### Password Salting and Verification

We will use so-called password "salting" to securely verify user credentials. Salting passwords involves appending a random string of characters (called a "salt") to each password before hashing it. During verification, the system appends the salt to the input password, hashes the combination, and compares the result to the stored hash to see if they match. There are different strategies for choosing a salt. Some applications require the admin to set a single salt via an environment variable. This has the advantage that all passwords can be invalidated in the case of an attack by changing a single value. Another strategy is for the application to randomly generate salts on a per-user basis. This has a few advantages:

- it provides stronger protection against brute-force attacks
- it ensures that every stored hash is unique even if multiple users have the same password, so a bad actor with database access cannot deduce that two users have the same password
- it means one fewer environment variable for the user to set and eliminates the footgun of a user choosing an insecure salt

Since one implementation is not more complex than the other, we advocate for the latter since it is generally considered more secure and means less overhead for the user (except marginally in the case of a breach).

- [Password Salting Diagram](https://link.excalidraw.com/readonly/JUi5RRt0gux78yhWwgBb)
- [Adding Salt to Hashing: A Better Way to Store Passwords](https://www.youtube.com/watch?v=aXHmUHPXwb4&t=7s)

Password hashes will be computed using a cryptographic hash function. The ideal hash function is slow enough to be resilient against brute-force attacks, but not so slow that it makes logging in noticably laggy. An algorithm such as *SHA256* is generally considered too fast and susceptible to brute-force attacks by itself. The default algorithm used by Django is *PBKDF2* with *SHA256*, which runs *SHA256* several hundred thousand times and is available in the Python standard library. A more recent alternative is *scrypt*, a crypographic hash function that is tunable in terms of its computation time and memory usage and is also available in the Python standard library.

The following algorithms are supported by Django:

| Cryptographic Hash Function | Adjustable Time | Adjustable Memory | In Python Standard Library |
|-----------------------------|-----------------|-------------------|----------------------------|
| PBKDF2 with SHA256          | ✅              | ❌                | ✅                         |
| bcrypt (used by Auth0)      | ✅              | ❌                | ❌                         |
| scrypt                      | ✅              | ✅                | ✅                         |
| argon2                      | ✅              | ✅                | ❌                         |

For more information, see:

- [Hashing Passwords: One-Way Road to Security](https://auth0.com/blog/hashing-passwords-one-way-road-to-security/)
- [Adding Salt to Hashing: A Better Way to Store Passwords](https://auth0.com/blog/adding-salt-to-hashing-a-better-way-to-store-passwords/)
- [Hashing in Action: Understanding bcrypt](https://auth0.com/blog/hashing-in-action-understanding-bcrypt/)
- [Password management in Django](https://docs.djangoproject.com/en/5.0/topics/auth/passwords)

### API Keys

API keys will be issued as randomly generated opaque strings associated with a particular user. At creation time, the user will supply a unique name, an optional description, and an optional “valid for” from a dropdown (e.g., “valid for 1 month). If no “valid for” is supplied, the API key will never expire. The API key will be generated and the user will have the opportunity to store the key before it disappears. Similarly to passwords, only the salt and hashed value will be stored in the table, not the API key itself. The last four characters of each key will also be stored and shown in the UI to help users disambiguate between their keys. Users will have affordances to create new keys and view and delete existing keys.

Both the GraphQL and REST APIs will have middleware to validate API keys passed as request headers.

## Password Recovery URL

The password recovery URL sent via a configured SMTP relay will have as a query parameter a JWT containing the user ID and a short lifespan (e.g., 15 minutes). Its payload might look like:

```json
{
    "sub": 19,
    "iat": 1516239022,
    "exp": 1516242622
}
```

where "sub", "iat", and "exp" are so-called "registered claims" standing for "subject", "issued at", and "expires at", respectively. By signing and validating this JWT with the user’s password hash, which changes once the user’s password is reset, we can ensure that the token can only be used once without needing to store information about the token itself (see [here](https://www.jbspeakr.cc/howto-single-use-jwt/) for details).

## OAuth2 Integration
