# Keycloak Select Username

Lets a user with several usernames choose at login which one a client sees.

## Installing

Pick the [release](https://github.com/entropia/keycloak-select-username/releases)
for your Keycloak version and add the jar before running `kc.sh build`:

```dockerfile
ADD --chown=keycloak:keycloak --chmod=644 https://github.com/entropia/keycloak-select-username/releases/download/<tag>/keycloak-select-username.jar /opt/keycloak/providers/
RUN /opt/keycloak/bin/kc.sh build
```

Without `--chmod=644` Keycloak can't read the file and the build fails.

## Setting up

1. Store the usernames in a multivalued user attribute, for example `usernames`.
   **Only administrators may be able to edit it**: whoever can edit the
   attribute can log in to clients under any name.
2. Copy the browser flow, add **Select Username** as a required step after the
   password, and enter the attribute's name in the step's settings.
3. Bind that flow to the client, and add the **Select Username** mappers to it.

## Releasing

Set the Keycloak version in `pom.xml`. Once that is on `main`, push a tag
`v<Keycloak version>-r<n>`.
