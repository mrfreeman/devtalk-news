Pipenv 2027.0.7 appeared on PyPI on January 2. The Pipenv changelog says the release fixes an error in projects using pylock.toml. An install could fail when a dependency was already locked for the development group, even if the package being added needed the same version from the same package index.

The release also changes what happens when you install, update or upgrade a named package from the main group. If the operation moves a shared pin, Pipenv updates the affected development, custom and optional groups that still point to the old version. It keeps other compatible pins and pins for other platforms. The practical effect is that a production dependency update can legitimately change part of the development lock as well.

For example, suppose a test tool and a production client both depend on the same HTTP library. After updating the client, check the library's pin in the lock file and run two fresh installs in CI, one for production and one with development dependencies. The production job checks what will ship. The development job checks that the test tool still works with the version the application needs.

https://pipenv.pypa.io/en/stable/changelog.html
