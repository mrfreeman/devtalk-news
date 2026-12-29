Storybook released version 11.1.2 on December 28. Its GitHub release notes list a fix for Angular projects using the Webpack integration with Tailwind CSS. Editing a template could update the preview markup while the browser still used a stylesheet that lacked the newly added utility. The component could look wrong until the developer refreshed the page.

The Angular integration now uses stable names for extracted stylesheets in development, so the preview can reload updated CSS at the same URL. Production builds still use filenames with content hashes.

To check the update in a component library, start the development preview and add a Tailwind utility that appears nowhere else in the project. Verify that the style takes effect without reloading the preview, then remove the class and check that the style goes away. A class already used in another component can make this test pass even when the stylesheet is stale.

https://github.com/storybookjs/storybook/releases/tag/v11.1.2
