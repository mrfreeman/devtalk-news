GitHub released workload federation for GitHub Apps in public preview on December 18. A trusted GitHub Actions workflow can now authenticate as a private GitHub App with its OpenID Connect token, then request a short-lived installation access token without storing the app's private key in Actions secrets.

This removes a long-lived credential from a common automation path. Teams often use a GitHub App when the built-in GITHUB_TOKEN cannot reach another repository or needs organization-level permissions. Previously, the workflow had to sign a JSON web token with the app's private key. That key needed storage, access controls and rotation, and a leak could outlive the workflow run that exposed it.

The new flow is policy-driven. An organization owner or GitHub App manager defines which workflow identity the app trusts. GitHub evaluates claims in the workflow's OIDC token, including the repository, workflow file, branch and triggering event. A run must satisfy every condition in at least one policy before it can authenticate as the app.

Developers then update the workflow to use actions/create-github-app-token version 3.5.0 or later, pass the app client ID instead of a private key and grant id-token: write. That permission only allows the job to request an OIDC token. It does not itself grant repository write access.

The important practical caveat is that the installation token remains governed by the GitHub App installation. By default, the token created by the action can receive all permissions available to that installation. The workflow permissions block limits GITHUB_TOKEN, not the app installation token. Teams should add permission-specific inputs to the token action when a job needs only a subset, and separate apps when workflows require materially different access.

The preview also has a narrow scope. It supports private GitHub Apps owned by an organization and installable only on that account. The trusted workflow must run in the same organization. GitHub Actions is currently the only supported issuer, so external CI systems and cross-organization app automation still need another authentication path.

Policy scale is another constraint. One app can have at most 10 workload federation policies. Each policy trusts one workflow file in one repository on one branch. A reusable workflow cannot cover every caller because the policy matches the top-level workflow that started the run. Multiple release branches or caller workflows therefore consume separate policies.

Trigger selection deserves the same care as branch selection. GitHub warns that trusting a branch alone does not exclude events such as pull_request_target, issue_comment or workflow_run. Some of those events can be initiated by people without write access. A policy should allow only the events the workflow actually uses, and the trusted branch should be protected from unreviewed changes and force pushes.

The workflow itself becomes part of the credential boundary. Anyone who can modify the trusted file or cause it to execute untrusted code may be able to act with the app's permissions. Pinning action dependencies, preventing script injection, avoiding execution of untrusted pull request code and requiring protected deployment environments are still necessary.

GitHub's documentation says the preview currently accepts OIDC authentication only on a defined set of app-level REST endpoints. The main use case is creating an installation access token, after which that token can call endpoints allowed by the installation. Other app-level endpoints that require app authentication may still need a private-key-signed token.

A sensible migration starts with one low-risk workflow. Create a policy for its exact repository, file, branch and event, add id-token: write, move the client ID to a configuration variable and omit the private-key input. Request only the permissions the job needs, test denied branches and events, and verify that the token cannot reach unrelated repositories.

After every workflow that depends on the old key has moved and been tested, remove the private key from Actions secrets. If no other system uses it, delete the local copy as well. GitHub stores only the public portion of an app key, so an unavailable private portion cannot be used to authenticate.

This preview does not eliminate trust from CI. It changes trust from possession of a reusable secret to a short-lived identity checked against explicit workflow claims. For teams already using GitHub Apps in Actions, that is a meaningful reduction in credential exposure, provided the policies, workflow code and app permissions are treated as one security boundary.

https://github.blog/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/
