# Identity and access management

## Objective and scope

Build a lab for a fictional organisation and check whether access follows a person's role as they join, move teams or leave. The scope covers user and group access, one application, multifactor authentication, privileged roles and access reviews. Use synthetic accounts and record which controls the chosen licence supports.

## Tools

Microsoft Entra ID is the primary platform. An isolated Windows Server Active Directory or Keycloak lab can cover directory and role-management work where appropriate.

## Deliverables and documentation

- `architecture.md` for the environment, identity boundaries and supported controls.
- `access-matrix.md` for the roles, resources and expected permissions.
- `verification.md` for observed access decisions, account lifecycle checks and sanitised audit evidence.

## Status

Initial scope documented. Lab configuration and access verification are pending.
