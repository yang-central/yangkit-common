# Publishing to Maven Central

1. Check that the [Central Portal](https://central.sonatype.com/publishing/namespaces) account can publish under `io.github.yang-central.yangkit`. Generate a [Portal user token](https://central.sonatype.org/publish/generate-portal-token/) and [publish the signing public key](https://central.sonatype.org/publish/requirements/gpg/) to a supported keyserver.
2. Set four GitHub Actions secrets for the repository. Use `CENTRAL_USERNAME` and `CENTRAL_PASSWORD` for the two token fields, `MAVEN_GPG_KEY` for the ASCII-armored, passphrase-protected signing private key and `MAVEN_GPG_PASSPHRASE` for its passphrase. Keep these values out of the repository and logs.
3. Push a branch under `release/` to run a clean build with tests, a disposable signing key and upload disabled. Check the Maven Central workflow before merging into `main`.
4. Publish a stable GitHub Release from the reviewed commit using the exact tag `v1.1.6`. The workflow checks the tag against the POM and uploads a signed bundle. A tag push alone does not upload anything.
5. Check the validated deployment in [Central Portal](https://central.sonatype.com/publishing/deployments) and click **Publish**. Confirm that the [1.1.6 artifact](https://repo.maven.apache.org/maven2/io/github/yang-central/yangkit/yangkit-common/1.1.6/) is available before releasing YangKit 1.8.0.
