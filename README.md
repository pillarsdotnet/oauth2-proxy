# `oauth2-proxy`, packaged

An OpenID Connect gateway, built from upstream's source and published to this
instance's Debian registry.

## Why this exists

No Ubuntu or Debian archive carries `oauth2-proxy`, and the estate needs one
thing from it: a gate in front of web interfaces that have no authentication
of their own. The printer's own configuration pages and the CUPS
administration interface are both reachable on the local network without a
password, which is fine on the local network and not fine on a public address.
`nginx`'s `auth_request` asks this service whether a request carries a valid
session, and the service sends the visitor to Google if it does not.

## Why from source rather than the release binary

A release binary carries whatever Go toolchain and module set upstream
happened to build with, and those accumulate advisories at their own pace. The
`helm` package in this instance stopped repacking for exactly that reason -
`helm` 4.3.1 as released carried five advisories that no amount of repacking
cleared. `debian/rules` here clones the tag that `debian/changelog` names,
checks the commit against `debian/upstream-commit`, and builds with a pinned
`GOTOOLCHAIN`.

A tag can be moved; a commit cannot. That is what `debian/upstream-commit` is
for, and the build fails rather than continuing if the two disagree.

## What the package does not do

**It does not enable or start the service.** Starting it binds a port and
publishes an authentication endpoint, which belongs to whatever configures the
host rather than to `apt` - the same reasoning the `airsane` package uses.
With the shipped configuration it would refuse to start anyway, because there
are no credentials in it.

## Where the secrets go

`/etc/default/oauth2-proxy`, mode 0600 and root-owned, as `OAUTH2_PROXY_*`
environment variables. `systemd` reads an `EnvironmentFile` as root before the
unit drops privileges, so the secrets never need to be readable by the service
account - and the unit can therefore use `DynamicUser`, since the service
keeps no state of its own. Sessions live in the visitor's cookie.

That split is the reason `/etc/oauth2-proxy/oauth2-proxy.cfg` is mode 0644: it
holds no secrets, so it can be diffed and reviewed like any other
configuration file.

## Bumping it

One commit touching `debian/changelog` and `debian/upstream-commit`. Get the
commit a tag resolves to with:

```sh
gh api repos/oauth2-proxy/oauth2-proxy/git/ref/tags/v7.15.6 --jq .object.sha
```

If that returns a tag object rather than a commit, dereference it:
`gh api repos/oauth2-proxy/oauth2-proxy/git/tags/<sha> --jq .object.sha`.

Raise `GOTOOLCHAIN` in `debian/rules` when a standard library advisory lands,
and say so in the changelog.
