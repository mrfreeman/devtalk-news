Version 20.25.0 of the browser game engine melonJS was released on December 27. According to the project's GitHub release notes, a Trail can now use an image, a preloaded asset key or a region from a texture atlas. The renderer maps the image along the strip formed by the trail's points. The texture can stretch over the strip, tile along it or fit a whole number of repeats.

The same release fixes a 2D trail that could disappear when a game was paused with the camera away from the world origin. It also makes the trail report bounds that cover its rendered shape.

For a vehicle in a browser game, use a repeating tread texture to check how the trail looks as the vehicle turns and the trail changes length. Stretching one copy suits a mark that should run continuously from the start to the end of the trail. Test the same scene on your GPU renderer and the Canvas fallback, then pan away from the origin and pause to check that the trail stays visible.

https://github.com/melonjs/melonJS/releases/tag/20.25.0
