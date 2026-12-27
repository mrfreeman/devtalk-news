curlconverter 5.0.0 reached npm on December 26. The library turns curl commands into code for clients such as Python Requests and JavaScript fetch. The project's GitHub release notes describe a browser packaging change for the two WebAssembly files its parser needs. The asset URLs resolve relative to the JavaScript modules that load them, and the new URL expressions allow Webpack to pick up the files during a build.

If you embed the library in an API console, test the production build at the same path prefix you use in deployment. Paste a sample curl command and check that both WebAssembly requests return the expected files. This can catch a deployment rule that sends back the app's HTML page when an asset is missing. Once that test passes, check whether you still need any build rules that copied the files manually.

The npm package now declares Node.js 22 as the minimum. If you also use curlconverter in CI to generate examples, check the Node version in that job before updating the dependency.

https://github.com/curlconverter/curlconverter/releases/tag/v5.0.0
