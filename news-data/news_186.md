Appium published version 13.15.0 of its XCUITest driver on December 26. The GitHub release notes introduce the disableSpindumps setting with WebDriverAgent 17.7.0. The setting is off by default. When enabled, it prevents XCTest from taking a system-wide diagnostic snapshot if the app under test remains busy after an idle wait. XCTest still performs the idle check.

The npm package targets Appium 4 and ships with a dependency on WebDriverAgent 17.7.0 or a compatible later version. If you reuse a prebuilt WebDriverAgent on your test devices, check that build before relying on the setting. The driver documentation also says a session cannot restore spindumps if they were disabled for the whole simulator.

For a CI suite with occasional slow UI commands, compare the same failing test with the setting enabled and with the default. Record how long the command takes and whether the app still misses the idle deadline. Shorter commands with the same failures would point to time spent collecting diagnostics. Keep the reports available in at least one debugging run if you need to investigate why the app stays busy.

https://github.com/appium/appium-xcuitest-driver/releases/tag/v13.15.0
