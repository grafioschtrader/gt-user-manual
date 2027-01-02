---
title: "taskjobs-users"
date: 2026-11-30T12:00:00+01:00
headless: true
---
## Users and messages {#USERS}
### 15 - Clean up incomplete user registrations {#JOB15}
A verification token is created during user registration. In a further step, this must be confirmed by the future user by e-mail. If this verification is not successful, the user and the verification token are deleted.

### 16 - Delete expired access tokens {#JOB16}
This task tidies up the access of [AI assistants]({{% relref "/intro/settings/aiassistant" %}}). It deletes personal access tokens 30 days after they expired. Until then the user still sees an expired token in the dialog and can tell why an assistant stopped working. It also removes revoked and ended authorizations of applications that signed in via OAuth, together with their access. The system creates the task once a day, by default at 23:40 (UTC).

### 29 - Delete role messages that all recipients have deleted {#JOB29}
A message addressed to a user role is not removed when a single member deletes it; instead it is hidden for that member while it remains visible to the other members of the role. This task permanently removes such a role message topic once every member of the addressed role has deleted it. Messages exchanged directly between two users are removed immediately and are therefore not affected by this task. The task runs once a day, by default in the late evening (UTC).
