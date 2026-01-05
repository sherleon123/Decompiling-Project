# Decompiled Android Game Project

This project is a reconstructed Android application derived from a decompiled APK.

## How I Made It Work

The reconstruction process involved deep-diving into the decompiled source to identify and fix runtime dependencies.

### 1. Extraction & Setup
* **Decompilation:** Processed the original APK via `Decompiler.com`.
* **Core Components:** Extracted only the app files:
    * **Activities:** `Activity_Menu`, `Activity_Game`
    * **Layouts:** `activity_menu.xml`, `activity_game.xml`
    * **Assets:** Arrow icons and UI drawables.
* **Reassembly:** Initiated a new project in **Android Studio** and manually mapped the extracted files.

### 2. Debugging & Fixes
The reconstruction faced two primary bugs that prevented the game from starting:

#### **Issue A: Premmision Exception**
Upon clicking "Start Game," the app crashed immediately.
* **Logcat:** `java.lang.SecurityException: Permission denied (missing INTERNET permission?)`
* **Fix:** Added the required permission into `AndroidManifest.xml`:
    ```xml
    <uses-permission android:name="android.permission.INTERNET" />
    ```

#### **Issue B: The Hidden Character (Zero-Width Space)**
Even with internet access, the game failed to fetch server data.
* **Logcat:** `java.io.FileNotFoundException: https://pastebin.com/raw/‌‌‌T67TVJG9`
* **Discovery:** A hidden Unicode character was embedded within the URL string in `strings.xml`. 
* **Fix:** Sanitized the URL string, removing the hidden character to allow successful server communication. ✅

---

## Game Logic

After the button worked and the game started it generates a unique gameplay sequence based on the User ID entered at login.
so i checked the game logic in the activity and found

### Directional Mapping
The logic converts each digit of the ID into a directional index (0–3) using the modulo operator:

```java
if (id.length() == this.steps.length) {
    for (int i = 0; i < steps.length; i++) {
        // Convert char to int, then apply modulo 4
        steps[i] = Integer.parseInt(id.charAt(i) + "") % 4;
    }
}
```

Once the ID is processed, each digit represents a specific direction for the player to follow. The code maps these indices to the following `ImageButton` components:

```java
this.arrows = new ImageButton[]{
    findViewById(R.id.game_BTN_left),   // Index 0 -> Left
    findViewById(R.id.game_BTN_right),  // Index 1 -> Right
    findViewById(R.id.game_BTN_up),     // Index 2 -> Up
    findViewById(R.id.game_BTN_down)    // Index 3 -> Down
};
```
thus allowing me to map all of the digits into groups and make a table of general usage and my specific id
| Original Number  | "New" Number | Action |
| --- | ---| --- |
| "0, 4, 8"  | 0  |  ⬅️ Left   |
| "1, 5, 9"  | 1  |  ➡️ Right   |
| "2, 6"     | 2 |⬆️ Up |
| "3, 7" | 3 | ⬇️ Down |


#### My Route ####

| Original Number  | "New" Number | Action |
| --- | ---| --- |
|3 | 3  |  ⬇️ Down  |
| 2  | 2  |  ⬆️ Up   |
| 6     | 2 |⬆️ Up |
| 6 | 2 | ⬆️ Up |
| 4  | 0  |  ⬅️ Left   |
| 1  | 1  |  ➡️ Right   |
| 0     | 0 |⬅️ Left  |
| 1 | 1 | ➡️ Right  |
| 4| 0 | ⬅️ Left  |

which led to a toast "survived in texas" (my real id was illinois)

