> **Frozen snapshot, not a maintained package, not the official split repository.**
>
> This repository holds the `symfony/security-bundle` directory of
> [welcoMattic/symfony@`oidc-login-tuning`](https://github.com/welcoMattic/symfony/tree/oidc-login-tuning),
> the head of the 7-PR stack that adds a native OpenID Connect Authorization Code Flow
> authenticator (`oidc_login`) to Symfony. Umbrella PR:
> [symfony/symfony#64954](https://github.com/symfony/symfony/pull/64954).
>
> It exists for one reason: letting a demo application install the branch with Composer while
> the PRs are still under review. Symfony forbids requiring `symfony/symfony` from an
> application, and the official split repositories only carry merged code.
>
> ```json
> {
>     "repositories": [
>         {"type": "vcs", "url": "https://github.com/welcoMattic/security-bundle"}
>     ],
>     "require": {
>         "symfony/security-bundle": "dev-demo-apiplatformcon-2026 as 8.2.x-dev"
>     }
> }
> ```
>
> The branch `demo-apiplatformcon-2026` is deliberately frozen: rebasing the PR stack must not
> break the demo given at API Platform Con 2026. Once the PRs are merged, use the official
> [`symfony/security-bundle`](https://github.com/symfony/security-bundle) package instead.

---

SecurityBundle
==============

SecurityBundle provides a tight integration of the Security component into the
Symfony full-stack framework.

Sponsor
-------

This package is looking for a [backer][1].

Help Symfony by [sponsoring][3] its development!

Resources
---------

 * [Contributing](https://symfony.com/doc/current/contributing/index.html)
 * [Report issues](https://github.com/symfony/symfony/issues) and
   [send Pull Requests](https://github.com/symfony/symfony/pulls)
   in the [main Symfony repository](https://github.com/symfony/symfony)

[1]: https://symfony.com/backers
[3]: https://symfony.com/sponsor
