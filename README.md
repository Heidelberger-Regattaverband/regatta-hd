# Heidelberger Regatta Software

## Deploying the software

### Prerequisites

- JDK 25, with `JAVA_HOME` pointing to the JDK.
- Maven 3.10.3 (the version used by CI).
- Write access to [Heidelberger-Regattaverband/download](https://github.com/Heidelberger-Regattaverband/download).
- A valid GitHub personal access token for that repository.

Run all Maven commands from the root of this repository. Check the active Java
and Maven versions with `mvn --version`.

### Configure GitHub authentication

Create a fine-grained personal access token with access to
`Heidelberger-Regattaverband/download` and **Contents: Read and write** permission.
Obtain organization approval or SSO authorization if required. The token owner
must also have write access to the repository.

Add the following server to `~/.m2/settings.xml`. If the file already exists,
merge this entry into its `<servers>` section rather than replacing the file.

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0">
  <servers>
    <server>
      <id>github-upload</id>
      <password>${env.GITHUB_UPLOAD_TOKEN}</password>
    </server>
  </servers>
</settings>
```

Leave `<username>` unset: the site plugin treats a password-only server entry
as an OAuth token. Do not use your GitHub account password.

Set `GITHUB_UPLOAD_TOKEN` in the shell used for deployment. For Bash or Zsh,
the following reads the token without displaying it or putting it in shell history:

```sh
read -rs GITHUB_UPLOAD_TOKEN
export GITHUB_UPLOAD_TOKEN
```

Paste the token after the `read` command and press Enter. Never commit tokens
or credential-bearing settings files to the repository.

### Build and publish

To check the build without publishing anything:

```sh
mvn clean verify -DskipTests
```

To deploy:

```sh
mvn clean deploy -DskipTests
```

`-DskipTests` skips test execution, including database tests that require a
configured database and credentials. Omit it when the test environment is available.

Deployment performs the following steps:

1. Builds all modules and generates the WebStart distribution in
   `releng/webstart/target/jnlp`, including `regatta-hd.jnlp` and its libraries.
2. Signs the WebStart JARs using the keystore configured in
   `releng/webstart/pom.xml` (`releng/webstart/keystore.jks`, alias `selfsigned`).
3. Publishes the distribution to the `gh-pages` branch of
   `Heidelberger-Regattaverband/download` using the GitHub site plugin.

**The deploy command updates the remote download repository.** Maven artifact
deployment is disabled; this command publishes the WebStart distribution, not
artifacts to Maven Central. The current signing configuration uses a self-signed
certificate; review it before publishing.

Once GitHub Pages has updated, check the
[download page](https://heidelberger-regattaverband.github.io/download/) and
[JNLP file](https://heidelberger-regattaverband.github.io/download/regatta-hd.jnlp).
The download page contains end-user setup instructions for OpenWebStart.

After deployment, remove the token from the shell environment:

```sh
unset GITHUB_UPLOAD_TOKEN
```

### Troubleshooting authentication

If `site-maven-plugin` fails with `Error creating blob: cannot retry due to server
authentication, in streaming mode`, check the `github-upload` server entry and
confirm that `GITHUB_UPLOAD_TOKEN` is set in the deployment shell.

GitHub **401 / Bad credentials** means the token is invalid, expired, or revoked;
replace it with a valid token. For permission failures, check repository access,
**Contents: Read and write**, organization approval, and SSO authorization.
Retry `mvn clean deploy -DskipTests` after correcting the credentials.
