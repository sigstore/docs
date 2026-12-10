---
type: docs
category: Gitsign
title: Gitsign Overview
weight: 10
---

![Gitsign Overview](/sigstore_gitsign-horizontal-color.svg)

Gitsign implements keyless Sigstore to sign Git commits with a valid
[OpenID Connect](https://openid.net/connect/) identity. In practice, that means
you won't need GPG keys and a complicated setup in order to sign your Git
commits. After installing and configuring Gitsign within your project and
signing your commits, you will be redirected to a browser window to authenticate
with a supported OpenID provider, such as GitHub or Google. Signing details will
then be stored in the transparency log [Rekor]({{< relref "logging/overview">}}) for subsequent verification.

Gitsign is part of the Sigstore project, and its source code and reference
documentation live in the [Gitsign repository](https://github.com/sigstore/gitsign).
To ask questions or get involved, see [Support]({{< relref "about/support">}}) for
how to join the Sigstore Slack community.

## Quick Start

Gitsign can be installed with Homebrew, with the Go installer, or with one of the
packages available on the project
[releases page](https://github.com/sigstore/gitsign/releases). Check the
[Installing Gitsign](#installing-gitsign) section below for more details on how to get
Gitsign installed on your system.

Once configured, you can sign commits as usual with `git commit -S` (or
`git config --global commit.gpgsign true` to enable signing for all commits).

```sh
$ git commit -S --message="Signed commit"
Your browser will now be opened to:
https://oauth2.sigstore.dev/auth/auth?access_type=online&client_id=sigstore&...
[main 040b9af] Signed commit
```

This will redirect you through the [Sigstore Keyless]({{< relref "cosign/signing/overview">}})
flow to authenticate and sign the commit.

Commits can then be verified using `gitsign verify`, passing the identity and OIDC issuer you expect the signature to come from:

```sh
$ gitsign verify --certificate-identity=12345678+your-username@users.noreply.github.com --certificate-oidc-issuer=https://github.com/login/oauth HEAD
tlog index: 1234567890
gitsign: Signature made using certificate ID 0x0123456789abcdef0123456789abcdef01234567 | CN=sigstore-intermediate,O=sigstore.dev
gitsign: Good signature from [12345678+your-username@users.noreply.github.com](https://github.com/login/oauth)
Validated Git signature: true
Validated Rekor entry: true
Validated Certificate claims: true
```

## Installing Gitsign

You can install Gitsign on your system with Homebrew, the Go installer, or
one of the available downloadable packages. Releases are published in
[the Gitsign repository](https://github.com/sigstore/gitsign) under the
[Releases page](https://github.com/sigstore/gitsign/releases).

### Installing Gitsign with Homebrew

If you are using [Homebrew](https://docs.brew.sh/) as a package manager for
macOS or Linux, you can use it to install Gitsign:

```console
brew install gitsign
```

### Installing Gitsign with Go

If you have [Go](https://go.dev/doc/install) installed, you can install Gitsign with:

```console
go install github.com/sigstore/gitsign@latest
```

The resulting binary will be placed at `$(go env GOPATH)/bin/gitsign` (by default `~/go/bin/gitsign`), or in `$GOBIN` if that is set.

### Installing Gitsign with the `.deb` Package (Debian / Ubuntu Linux)

Gitsign is packaged in Debian starting with Debian 13 ('trixie') and in Ubuntu releases including Ubuntu 26.04 LTS, so you can install it with `apt install gitsign`. Distribution packages can lag well behind the latest Gitsign release.

To install the latest release instead, check the [releases page](https://github.com/sigstore/gitsign/releases) and download the appropriate `.deb` file:

```console
wget https://github.com/sigstore/gitsign/releases/download/v<ver>/gitsign_<ver>_linux_amd64.deb
sudo dpkg -i gitsign_<ver>_linux_amd64.deb
```

### Installing Gitsign with the `.rpm` Package (Fedora Linux)

Check the [releases page](https://github.com/sigstore/gitsign/releases) for the
latest release, and download the appropriate `.rpm` file.

```console
wget https://github.com/sigstore/gitsign/releases/download/v<ver>/gitsign_<ver>_linux_amd64.rpm
sudo rpm -ivh gitsign_<ver>_linux_amd64.rpm
```

## Checking your Installation

Once you finish installing Gitsign, you can test that it is functional and
ensure that it can be found on your `$PATH` by running a `gitsign` command.

```shell
$ gitsign --version
gitsign version v0.18.0
```

### Troubleshooting

If you get an error such as `command not found`, it may be the case that your
`$PATH` does not include the relevant bin directories where Gitsign should be
installed.

If you installed Gitsign with Go, make sure you have your Go bin directory added
to your `$PATH`.

## Configuring Git to use Gitsign

After installing Gitsign on your system and making sure it is functional, you'll
need to tell Git that you want to use Gitsign to sign your commits from now on,
whether locally on a project-based configuration or globally, which will be
valid for commits made from your current system to any project.

Setting `commit.gpgsign` and `tag.gpgsign` signs every commit and tag automatically, which means each `git commit` and `git tag` needs an internet connection. If you'd rather sign only some commits, leave those two settings out and pass `-S` (commits) or `-s` (tags) when you want a signature.

### Single Repository (Local Config)

```sh
cd /path/to/my/repository
git config --local gpg.x509.program gitsign  # Use Gitsign for signing
git config --local gpg.format x509  # Gitsign expects x509 args
git config --local commit.gpgsign true  # Sign all commits
git config --local tag.gpgsign true  # Sign all tags
```

### All Repositories (Global Config)

```sh
git config --global gpg.x509.program gitsign  # Use Gitsign for signing
git config --global gpg.format x509  # Gitsign expects x509 args
git config --global commit.gpgsign true  # Sign all commits
git config --global tag.gpgsign true  # Sign all tags
```

## Configuration

### File config

Gitsign can be configured with a standard
[git-config](https://git-scm.com/docs/git-config) file. For example, to set the
Fulcio option for a single repo:

```sh
git config --local gitsign.fulcio https://fulcio.example.com
```

The most commonly used config options are:

| Option              | Default                          | Description |
| ------------------- | -------------------------------- | ----------- |
| fulcio              | https://fulcio.sigstore.dev      | Address of Fulcio server |
| rekor               | https://rekor.sigstore.dev       | Address of Rekor server |
| rekorMode           | online                           | Rekor storage mode, `online` or `offline`. See [Transparency Log and Timestamp Options](#transparency-log-and-timestamp-options). |
| issuer              | https://oauth2.sigstore.dev/auth | OIDC provider to be used to issue ID token |
| clientID            | sigstore                         | OIDC client ID for application |
| redirectURL         |                                  | OIDC Redirect URL |
| connectorID         |                                  | Optional Connector ID to pre-select the auth flow to use. For the public Sigstore instance, valid values are:<br>- `https://github.com/login/oauth`<br>- `https://accounts.google.com`<br>- `https://login.microsoftonline.com` |
| tokenProvider       |                                  | Optional OIDC token provider to use to fetch tokens. If not set, any available providers are used. Valid values are `interactive`, `device` (for headless or remote SSH workflows), `spiffe`, `google-workload-identity`, `google-impersonation`, `github-actions`, `filesystem`, and `buildkite-agent`. |
| credentialCacheMode |                                  | Optional credential caching mode. `system` caches signing credentials in the system keyring (macOS Keychain, Windows Credential Manager, Linux Secret Service) for the lifetime of the certificate. `socket` uses the [gitsign-credential-cache](https://github.com/sigstore/gitsign/blob/main/cmd/gitsign-credential-cache/README.md) daemon configured by `credentialCache`. |
| credentialCache     |                                  | Optional path to the gitsign-credential-cache socket. |
| matchCommitter      | false                            | If true, verify that the committer matches the certificate's identity. |
| timestampServerURL  |                                  | Address of a timestamp authority. If set, a trusted timestamp is included in the signature. |
| timestampCertChain  |                                  | Path to a PEM-encoded certificate chain for verifying RFC 3161 timestamps. |
| logPath             |                                  | Path to log status output. Helpful for debugging when no TTY is available in the environment. |

For the full list, including browser and Rekor version options, see the
[configuration reference](https://github.com/sigstore/gitsign#file-config) in the
Gitsign repository.

### Environment Variables

Each config option can also be set with an environment variable, which is useful in CI environments where you may not want to change the repository's Git config. Commonly used variables include:

| Environment Variable            | Sigstore<br>Prefix | Default                          | Description |
| ------------------------------- | ------------------ | -------------------------------- | ----------- |
| GITSIGN_FULCIO_URL              | ✅                 | https://fulcio.sigstore.dev      | Address of Fulcio server |
| GITSIGN_REKOR_URL               | ✅                 | https://rekor.sigstore.dev       | Address of Rekor server |
| GITSIGN_OIDC_ISSUER             | ✅                 | https://oauth2.sigstore.dev/auth | OIDC provider to be used to issue ID token |
| GITSIGN_OIDC_CLIENT_ID          | ✅                 | sigstore                         | OIDC client ID for application |
| GITSIGN_OIDC_REDIRECT_URL       | ✅                 |                                  | OIDC Redirect URL |
| GITSIGN_CONNECTOR_ID            | ✅                 |                                  | Optional Connector ID to pre-select the auth flow to use (see `connectorID` above). |
| GITSIGN_TOKEN_PROVIDER          | ✅                 |                                  | Optional OIDC token provider to use to fetch tokens (see `tokenProvider` above). |
| GITSIGN_CREDENTIAL_CACHE_MODE   | ❌                 |                                  | Optional credential caching mode: `system` or `socket` (see `credentialCacheMode` above). |
| GITSIGN_CREDENTIAL_CACHE        | ❌                 |                                  | Optional path to the gitsign-credential-cache socket. |
| GITSIGN_REKOR_MODE              | ❌                 | online                           | Rekor storage mode, `online` or `offline`. In `online` mode, the commit SHA is stored in Rekor and verification looks it up. In `offline` mode, the Rekor details needed for verification are stored in the commit itself. |
| GITSIGN_REKOR_VERSION           | ✅                 | 1                                | Experimental. Rekor API version to upload to: `1` or `2` (Rekor v2). |
| GITSIGN_TIMESTAMP_SERVER_URL    | ✅                 |                                  | Address of a timestamp authority. If set, a trusted timestamp is included in the signature. |
| GITSIGN_TIMESTAMP_CERT_CHAIN    | ✅                 |                                  | Path to a PEM-encoded certificate chain for verifying RFC 3161 timestamps. |
| GITSIGN_LOG                     | ❌                 |                                  | Path to log status output. Helpful for debugging when no TTY is available in the environment. |

For environment variables that support `Sigstore Prefix`, the values may be
provided with either a `GITSIGN_` or `SIGSTORE_` prefix - e.g.
`GITSIGN_CONNECTOR_ID` or `SIGSTORE_CONNECTOR_ID`. If both environment variables
are set, `GITSIGN_` prefix takes priority.

For the full list, see the
[environment variable reference](https://github.com/sigstore/gitsign#environment-variables)
in the Gitsign repository.

### Transparency Log and Timestamp Options

Gitsign records every signature in a Rekor transparency log. A few settings
control how:

- **Rekor mode** (`gitsign.rekorMode` or `GITSIGN_REKOR_MODE`): `online`
  (the default) stores the commit SHA in Rekor, and verification looks the entry
  up over the network. `offline` stores the Rekor details needed for
  verification in the commit signature itself, so verification doesn't need to
  query Rekor.
- **Rekor version** (`gitsign.rekorVersion` or `GITSIGN_REKOR_VERSION`):
  experimental. `1` (the default) uses the Rekor v1 API. `2` uploads to
  Rekor v2 ([rekor-tiles](https://github.com/sigstore/rekor-tiles)).
- **Signing library** (`gitsign.enableSigstoreGo` or
  `GITSIGN_ENABLE_SIGSTORE_GO`): Gitsign signs and verifies with the
  [sigstore-go](https://github.com/sigstore/sigstore-go) library by default.
  Commit signatures are still stored in the same CMS/PKCS7 format either way.
  Set this to `false` only to fall back to the older code path. Rekor v2
  requires the default.
- **Timestamps** (`gitsign.timestampServerURL` and
  `gitsign.timestampCertChain`, or `GITSIGN_TIMESTAMP_SERVER_URL` and
  `GITSIGN_TIMESTAMP_CERT_CHAIN`): to include a trusted RFC 3161 timestamp in
  each signature, set `timestampServerURL` to a timestamp authority's URL. To
  verify those timestamps against certificates that aren't in your system
  certificate pool, set `timestampCertChain` to a PEM file with the timestamp
  authority's certificate chain.

  ```sh
  git config --local gitsign.timestampServerURL http://timestamp.digicert.com
  ```

## Signing a Commit

After installing Gitsign and configuring Git to use it as a signer application
for your project (or globally), you can sign commits as usual with
`git commit -S` (or `git config --global commit.gpgsign true` to enable signing
for all commits).

```sh
$ git commit -S --message="Signed commit"
Your browser will now be opened to:
https://oauth2.sigstore.dev/auth/auth?access_type=online&client_id=sigstore&...
[main 040b9af] Signed commit
```

## Verifying a Commit

Commits can be verified using `gitsign verify`. Pass the identity and OIDC issuer you expect the signature to come from. The identity is the email your OIDC provider reports, and the issuer is the provider's URL. For example, signing in with GitHub gives the issuer `https://github.com/login/oauth`:

```sh
$ gitsign verify --certificate-identity=12345678+your-username@users.noreply.github.com --certificate-oidc-issuer=https://github.com/login/oauth HEAD
tlog index: 1234567890
gitsign: Signature made using certificate ID 0x0123456789abcdef0123456789abcdef01234567 | CN=sigstore-intermediate,O=sigstore.dev
gitsign: Good signature from [12345678+your-username@users.noreply.github.com](https://github.com/login/oauth)
Validated Git signature: true
Validated Rekor entry: true
Validated Certificate claims: true
```

`HEAD` may be replaced with any
[Git revision](https://git-scm.com/docs/gitrevisions), such as a branch or tag.

Starting with Gitsign v0.18.0, if you leave out `--certificate-identity` (and
`--certificate-identity-regexp`), `gitsign verify` checks the certificate against
the committer email recorded in the commit. You still pass the expected OIDC issuer.

This default only works when the committer email matches the identity in the
signing certificate, which is the email your OIDC provider reports. They often
differ. For example, signing in with GitHub can put your GitHub `noreply`
address in the certificate while your Git config uses a different email, and
verification then fails with an error like:

```text
expected SAN value "you@example.com", got "12345678+your-username@users.noreply.github.com"
```

Passing `--certificate-identity` explicitly avoids this, and is the safer habit
when you know who should have signed. To see which identity a commit was signed
with, see [Inspecting Gitsign Signatures]({{< relref "tools/gitsign/inspecting">}}).

`gitsign verify` is preferred over
[`git verify-commit`](https://git-scm.com/docs/git-verify-commit) and
[`git verify-tag`](https://git-scm.com/docs/git-verify-tag). The Git commands do
not pass any expected identity information to Gitsign, so they only verify the
signature's cryptographic integrity and that the data exists in Rekor, but not
**who** signed it. They still work, but print a warning:

```sh
$ git verify-commit HEAD
tlog index: 1234567890
gitsign: Signature made using certificate ID 0x0123456789abcdef0123456789abcdef01234567 | CN=sigstore-intermediate,O=sigstore.dev
gitsign: Good signature from [12345678+your-username@users.noreply.github.com](https://github.com/login/oauth)
Validated Git signature: true
Validated Rekor entry: true
Validated Certificate claims: false
WARNING: git verify-commit does not verify cert claims. Prefer using `gitsign verify` instead.
```

To look at the signature and certificate yourself, see [Inspecting Gitsign Signatures]({{< relref "tools/gitsign/inspecting">}}).

## Signing Tags

You can sign tags with `git tag -s` (or `git config --global tag.gpgsign true`
to enable signing for all annotated tags). Signed tags are always annotated
tags, so they need a message.

```sh
$ git tag -s v0.0.1 --message="v0.0.1"
Your browser will now be opened to:
https://oauth2.sigstore.dev/auth/auth?access_type=online&client_id=sigstore&...
```

This will redirect you through the Sigstore Keyless flow to authenticate and
sign the tag.

Tags can then be verified using `gitsign verify-tag`, which takes the same identity flags as `gitsign verify`:

```sh
gitsign verify-tag --certificate-identity=12345678+your-username@users.noreply.github.com --certificate-oidc-issuer=https://github.com/login/oauth v0.0.1
```

## Experimental Commands

Gitsign also includes two experimental commands. Their behavior and flags may change:

- `gitsign attest` signs a file (for example, an SBOM or test results) as an
  attestation about the latest commit, or about its tree with `--objtype tree`.
  It stores the file and its signature under `refs/attestations/commits` or
  `refs/attestations/trees`, so the commit itself is unchanged.
- `gitsign show` prints an in-toto style predicate describing a commit's source
  information.

See the [Gitsign CLI reference](https://github.com/sigstore/gitsign/tree/main/docs/cli)
for details.

## Using a Private Sigstore Deployment

Gitsign works with Sigstore deployments other than the public instance. Set the
`fulcio`, `rekor`, and `issuer` options (or their environment variables) to point
at your deployment. See [Configuring Cosign with Custom Components]({{< relref "cosign/system_config/custom_components">}})
for how to set up and distribute the trust material for another instance.

## FAQ

### Is there any way to bypass the browser flow?

A browser window is needed to get an OAuth token, since Gitsign aims to not
store refresh tokens or other cryptographic material on disk, but there are some
things you can do to make this process easier:

1. Set the `connectorID` config option. This preselects the identity provider
   to use. If you're already signed in, in most cases you'll go straight to the
   authentication success screen.
2. Use the built-in [system keyring cache](https://github.com/sigstore/gitsign/blob/main/docs/keyring-cache.md)
   (`git config --global gitsign.credentialCacheMode system`). This stores keys
   and certificates in the operating system keyring for their full lifetime, so
   you only need to authenticate once per certificate lifetime (about 10 minutes
   on the public instance). Use `gitsign credentials list` to see cached
   credentials, and `gitsign credentials clear` to remove the one for your
   current configuration (or `--all` to remove all of them).
3. Use the [credential cache daemon](https://github.com/sigstore/gitsign/blob/main/cmd/gitsign-credential-cache/README.md).
   This keeps keys and certificates in memory, served over a file socket, for
   their full lifetime. It's useful when you want credentials to live in memory
   only, or to forward the cache over SSH.

### Why doesn't GitHub show my commits as verified?

GitHub doesn't currently recognize Gitsign signatures as
[verified](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification):

1. The Sigstore CA root is not part of
   [GitHub's trust root](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification#smime-commit-signature-verification).
2. Because Gitsign's ephemeral keys are only valid for a short time, standard
   X.509 verification would consider the certificate invalid after it expires.
   Verification needs to include validation through Rekor to confirm the
   certificate was valid at the time it was used.

The signature is still valid, and you can check it with `gitsign verify`.

### What data does Gitsign store?

Gitsign stores data in two places:

1. **In the Git commit.** The commit contains a signed digest of the commit
   content (author, committer, message, parents, and so on) along with the code
   signing certificate. See
   [Inspecting Gitsign Signatures]({{< relref "tools/gitsign/inspecting">}}).
2. **In the Rekor transparency log.** To verify signatures from short-lived
   certificates after they expire, Gitsign records commits and their code
   signing certificates in Rekor. By default this is the public Rekor instance.
   Code signing certificates from Fulcio may include your email address or
   repository identifiers, so consider this before signing with the public
   instance.

## Debugging

### Configuration

If Gitsign is running with unexpected settings, run `gitsign --version`. It
prints the configuration values Gitsign has parsed from your Git config and
environment.

### Signing

If there is an error during signing, you may see an error like:

```text
error: gpg failed to sign the data
fatal: failed to write commit object
```

When Git invokes signing tools, both stdout and stderr are captured, which means
Gitsign cannot print messages back to your shell. If a TTY is available, Gitsign
writes information to the TTY directly. If a TTY is not available (for example,
in CI runners), you can use the `GITSIGN_LOG` environment variable to write logs
to a readable location for debugging.

### Verification

If verification fails with
`failed to verify detached signature: x509: certificate signed by unknown authority`,
the trust root used to verify the commit is usually not the same as the one used
to sign it. This can happen if you use more than one Sigstore instance (for
example, the staging instance). Run `gitsign --version` to check which settings
are in effect.
