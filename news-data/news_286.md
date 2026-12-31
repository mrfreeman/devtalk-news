Lottie React Native 7.5.4, released on December 30, fixes how the Android renderer loads animations passed as JSON objects, according to the project's GitHub release notes. The renderer previously gave each JSON composition a cache key even when the app set cacheComposition to false. That could keep the parsed animation and its decoded images in memory after the view was removed.

The updated loader waits until React Native has applied the view properties before loading the source. It then supplies a cache key only when caching is enabled. Caching remains enabled by default, so apps that rely on it for frequently reused animations can keep their existing settings.

For a feed that shows a different one-off animation in each row, test the upgrade on Android by scrolling through several distinct animations with caching disabled, then navigating away. Compare retained bitmaps and compositions in Android Studio against the previous build. For an animation that appears repeatedly, measure the time until first render with caching enabled and disabled before choosing a setting.

https://github.com/lottie-react-native/lottie-react-native/releases/tag/v7.5.4
