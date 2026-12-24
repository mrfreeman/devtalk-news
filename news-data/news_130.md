The Wails project announced version 3.2.0 on December 24. The release post introduces FluidUI, an experimental toolkit that draws interfaces on the GPU. Developers describe the layout and state in Go, and the resulting window can use Wails features such as native menus, dialogs and application events. The release documents a fluid-starter template for trying it with the wails3 CLI.

The release also includes Constructor, a visual editor for FluidUI. It saves layouts as JSON view files alongside the Go code. Existing Go state and actions can be wired to the view, while adding a new state property requires changing the Go code and rebuilding. Constructor shows Go-built elements as placeholders on its canvas. The project warns that both the toolkit API and the editor's file formats can change.

A small settings panel is a useful first test for a team considering FluidUI. Build one panel against the pinned release and exercise keyboard navigation, text input and window scaling on the desktop platforms you ship. If you use Constructor, commit the view file alongside the Go code and run the compiled panel as part of the test. That gives you a baseline for spotting changes in the layout or its bindings when upgrading the toolkit.

https://wails.io/blog/wails-v3-2-released/
