# Emulator Configurations Settings

The "Emulator Configurations" screen allows you to define and manage how EmuBridge launches your games with different Android emulators. Each configuration tells EmuBridge which emulator to use for a specific set of ROMs, and any special instructions needed to launch them.

## Creating or Editing an Emulator Configuration

When you add a new configuration or edit an existing one, you'll see the following fields:

*   **Configuration Name:**
    *   A friendly name you give to this configuration (e.g., "My SNES Emulator", "RetroArch - PS1").
    *   This is how the configuration will be listed.
    *   *Required field.*

*   **Source ROM Directory:**
    *   The folder on your Android device where the ROMs for this specific emulator/configuration are stored.
    *   Tap the "SELECT ROM DIRECTORY" button to browse and choose the correct folder using your device's file manager.
    *   EmuBridge will use this to determine which emulator should be used for a given file URI.
    *   *Required field.*

*   **Emulator Application:**
    *   The Android application (emulator) that will be used to launch games for this configuration.
    *   Tap the "SELECT EMULATOR APP" button to choose from a list of installed applications on your device.
    *   *Required field.*
        *   **Package Name:** The unique Android identifier for the selected application (e.g., `com.retroarch`). This is automatically populated when you select an app.
        *   **Activity Name:** The specific component within the emulator app that EmuBridge should launch. For many common emulators, EmuBridge will attempt to select the best activity automatically if a preferred one is known. If not, it will use the app's default launch activity. For advanced use or if the default is not suitable, you might need to enter this manually (e.g., `com.retroarch.browser.mainmenu.MainMenuActivity`).

*   **Intent Flags:**
    *   Advanced settings that control how the Android system launches the emulator application.
    *   Tap the "SELECT INTENT FLAGS" button to choose from a list of standard Android flags (e.g., `FLAG_ACTIVITY_NEW_TASK`, `FLAG_ACTIVITY_CLEAR_TASK`).
    *   In most cases, you can leave this as default unless you have specific launch requirements. EmuBridge will automatically add `FLAG_ACTIVITY_NEW_TASK` if `FLAG_ACTIVITY_CLEAR_TASK` is selected without it, as this is a common Android requirement for proper task behavior.

*   **Custom Parameters (JSON format):**
    *   For advanced users or specific emulators that require extra data (intent extras) to be sent when launching a game.
    *   This field accepts a JSON formatted string of key-value pairs.
    *   **Example:** `{"session":"/storage/emulated/0/path/to/game.sfc", "core_path":"DETECT"}`
    *   Consult your emulator's documentation for supported custom intent extras.
    *   EmuBridge automatically adds a default example entry (e.g., `{"DEFAULT_EXTRA_KEY":"default_value"}`) when creating a new configuration, which can be modified or removed.
    *   If RetroArch is selected, the user should manually add the config file path and core using relevant key/value pairs. e.g. for Dreamcast Flycast core {"CONFIGFILE":"/storage/emulated/0/Android/data/com.retroarch/files/retroarch.cfg" , "LIBRETRO":"flycast_libretro_android.so"}

## Saving a Configuration

Once all required fields are filled to your satisfaction, tap the **"Save"** button. If any mandatory information is missing (like Configuration Name, ROM Directory, or Emulator App), you will be prompted to complete it.

## Why Configure?

Properly setting up emulator configurations is key to a seamless experience with EmuBridge. It ensures that:
*   EmuBridge knows precisely where to find your games for each system or emulator.
*   The correct emulator application (or RetroArch core) is launched for the right set of games.
*   Games are launched smoothly with any specific settings or parameters they might require.

---
